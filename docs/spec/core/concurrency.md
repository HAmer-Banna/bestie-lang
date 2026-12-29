# Bestie Core Concurrency Model

This document defines the **core concurrency primitive** of Bestie.

Core concurrency in Bestie is:

* Low-level
* Deterministic
* Explicit
* Safe-by-default for `own` accounting, with first-class explicit low-level control via `ptr`

**Parallelism is a core feature**, available directly through `thread` — the language's 1:1 OS-thread primitive.

Cooperative fibers, channels, atomics, and locks live in **`bestie.lib.concurrency`**. They are helpers, not language structure. A program that never imports that library has no fiber scheduler and no extra concurrency runtime.

> Unlike Go/Java runtime models, Bestie does not implicitly create an extra `main` worker thread.
> Program entry starts on the process entry OS thread, and `main` executes there with `thread` semantics.

---

## 1. Design Principles

1. Minimal — one execution primitive in core
2. Explicit — no implicit scheduling or sharing
3. Compile-time validated ownership and sharing
4. Deterministic lifecycle
5. Low-overhead

**No implicit sharing, hidden scheduling, or runtime magic.**

---

## 2. OS Threads (`thread`)

`thread` maps 1:1 to an OS-level thread. It is the **parallel execution primitive**.

* Heavyweight, long-lived
* Mapped 1:1 to OS threads
* Owns its stack
* Fully deterministic lifecycle
* Runs in parallel on separate cores — **parallelism is explicit and guaranteed**

**Construction:**

```bestie
fun <F impl fn() -> void> new(own body: F): own thread     // the body is a generic callable (fp.md §6.5)

val own t = thread.new(() => work())
t.join()                                                    // wait for it
thread.new(() => work()).detach()                           // or let it run on its own
```

The body is moved into the new thread whole — the lambda's captures travel with it, and nothing is shared that the capture list does not name. A capture list is therefore the thread's entire inbound interface.

**Available methods:**

| Method                 | Description                                               |
| ---------------------- | --------------------------------------------------------- |
| `join(own this)`       | Waits until the thread finishes, and ends the handle      |
| `detach(own this)`     | Lets the thread run on its own, and ends the handle       |
| `isAlive(): bool`      | Checks if the thread is still running                     |
| `id(): int`            | Returns thread identifier                                 |
| `interrupt()`          | Asks the thread to stop. A wait in `bestie.api` that it is in ends with `Interrupted`; the body decides what follows |

**A thread is joined or detached, exactly once.** `thread.new` returns an `own thread`, and `join` and `detach` are the two consuming methods that discharge it (`oop.md` §9.1.1). A `thread` has no `free()`, because freeing the handle would not say what becomes of the thread. A forgotten thread is therefore a leak error at compile time, and joining twice is a double-free error:

```bestie
val own t = thread.new([p = buf.address()]() => fill(p))
defer t.join()             // joined on every path, before buf goes out of scope
try prepare()
```

* Join a thread that uses anything of yours by address. The wait is what keeps the address valid.
* Detach a thread only when it owns everything it uses. It can no longer be interrupted or waited for, and it ends with the process if `main` returns first.

This is the whole core surface: **spawn, observe, join or detach, signal**. Scheduling policy — priority, affinity, stack size, naming — is platform-specific and lives in `bestie.api.os`, which is the layer allowed to track what each OS actually offers. `interrupt()` stays because it is the primitive `bestie.lib.concurrency`'s `CancellationToken` is built on.

---

## 3. Class Rules

`thread` is:

* A closed class
* Not inheritable
* Not a value class
* Created **only with `thread.new(...)`**

```bestie
thread.new()      // ❌ forbidden
thread.init()     // ❌ forbidden
thread.new(...)    // ✅ gives an own thread
```

No inheritance, reflection, or dynamic creation is allowed for the core thread type.

---

## 4. Ownership & Sharing

A thread body sees only its parameters, module-level bindings, and its captures (`fp.md` §7.3). Each kind of capture has one meaning across the spawn:

| Capture | Crosses as |
| ------- | ---------- |
| `[x]`, `[var x]` | A copy owned by the new thread — never shared |
| `[move x]` | A transfer — the spawning code can no longer use `x` |
| `[p = x.address()]` | A `ptr<T>` — shared, with races and lifetime programmer-owned (§5) |

### 4.1 Forbidden

```bestie
val own u = User.new()
thread.new(() => use(u.address())).detach()    // ❌ compile error: u is not captured
thread.new([u]() => use(u.address())).detach() // ❌ compile error: User is a class — not copyable

val part = xs[0..100]
thread.new([part]() => use(part)).detach() // ❌ compile error: a slice cannot be kept by a thread
```

The last case follows from the view rules (`types.md` §6): `thread.new` keeps its body, and the thread may outlive `xs`. A call that **waits** for its tasks before it returns has no such problem, so `WorkerPool.join` accepts tasks that capture slices (`lib/concurrency.md` §9).

### 4.2 Explicit Ownership Transfer

Ownership is moved into a thread with a move capture. The source binding becomes invalid immediately, and the thread body owns it. The body may move it on or free it, and what it still holds when it ends is freed (`fp.md` §7.7).

```bestie
val own u = User.new()
thread.new([move u]() => use(u.address())).detach()   // ✅ the thread owns u, and u is freed when it ends

use(u.address())    // ❌ compile error: moved value
```

### 4.3 Immutable Sharing

Thread safety comes from the **type**, not the binding. `val` makes a binding immutable — it does not make the value deeply immutable or safe to share.

Safe to copy into a thread — every copy is independent:

* Primitive types (`int`, `float64`, `bool`, `char`, etc.)
* `data class`, `value class`, `enum` — value semantics by definition. One that owns something is moved instead of copied (`memory.md` §4.3, §4.4), and one that holds a view follows the view rules
* `const` values

```bestie
val cfg = Config.new(...)                        // Config is a data class with no own fields ✅
thread.new([cfg]() => read(cfg)).detach()        // ✅ copied
```

Race-free to share **by address** — no thread can write through any path:

* `immutable class` — deep immutability enforced by the compiler
* Immutable collections — the `immutable` variation: `List<int>.immutable`

```bestie
val own ls = List<int>.new()
ls.add(1)
val own frozen = ls.freeze()                            // List<int>.immutable
val own t = thread.new([xs = frozen.address()]() => process(xs))   // ✅ shared read-only
t.join()                                                // frozen must outlive the thread
frozen.free()
```

`freeze()` is the bridge: it consumes the list (`oop.md` §9.1.1), so afterwards there is no mutable path left to that storage. Sharing the address of a **mutable** collection is allowed — a `ptr<T>` may cross threads — but its races are the programmer's, exactly as in C (§5). To give a thread a mutable collection outright, move it: `[move ls]`.

---

## 5. Compile-Time Guarantees

* Implicit ownership sharing across threads is a **compile-time error**
* `own` cannot be implicitly shared; transfer with a `[move x]` capture
* A thread body sees nothing its capture list does not name (`fp.md` §7.3)
* `ptr<T>` may cross thread boundaries; races and lifetime are programmer-owned
* A `ref` field is not a thread-safe handle — sharing the object it names is done with `ptr<T>`
* A `slice<T>` or `fn[]` cannot be kept by a thread. A slice may enter a task only through a call that waits for it, and a `slice<var T>` then belongs to one task at a time

> If `own` sharing rules compile, ownership accounting is safe by construction.
> `ptr`-based sharing remains explicit programmer responsibility.

The same ownership rules apply to compiler-known spawn points in `bestie.lib.concurrency`: `Fiber.new`, `TaskGroup.spawn`, `WorkerPool.join`, and `WorkerPool.parallelFor`. See that package.

---

## 6. Panic Behavior in Threads

A panic represents a violated invariant — the program is in an invalid state. There is no partial recovery.

**A panic in any thread terminates the entire program.**

There is no mechanism to catch or isolate a thread panic at the core level.

```bestie
val own t = thread.new(() => {
    panic("something is wrong")   // entire program terminates
})
t.join()
```

### Thread Bodies Return `void`

Core thread bodies return `void`. There is no return value from a thread at the core level.

```bestie
thread.new(() => doWork()).detach()   // void body — a generic callable F impl fn() -> void
```

### Communicating Results and Errors

To get results or typed errors (`!`) back from a worker thread, use **channels** from `bestie.lib.concurrency`:

```bestie
import bestie.lib.concurrency.Channel

val own ch = Channel<int ! WorkError>.new(1)
defer ch.free()
val own t = thread.new([c = ch.address()]() => {     // shared: the parent receives on the same channel
    c.val.send(compute()) catch |e| { }          // sends the value or the error; fails only if closed
})
t.join()                                         // capacity 1: the send never waits

val outcome = try ch.receive()                   // int ! WorkError — `try` handled ChannelError
val n = try outcome                              // int — `try` propagates the WorkError
```

Send the **whole result**, not `try compute()`. A thread body returns `void`, so it has nowhere to propagate an error to, and a worker that stopped without sending would leave the receiver waiting.

For work that is split across cores and then combined, `WorkerPool.join` returns the results directly (`lib/concurrency.md` §9).

This keeps the core minimal and the result-passing pattern explicit.

---

## 7. Thread-Local Storage

`threadlocal` is a **storage modifier** — not a class, not a wrapper, not a container. It lives with the concurrency model because it is meaningful only in the presence of `thread`.

A `threadlocal` declaration gives each OS thread its **own independent copy** of the variable. Access is direct, with no `.get()`, `.set()`, or any other wrapper indirection.

```bestie
threadlocal var callDepth: int = 0
threadlocal var lastError: int32 = 0
```

### 7.1 Usage

Access and mutation are identical to any other variable:

```bestie
threadlocal var counter: int = 0

fun tick() {
    counter += 1
}
```

There is no ceremony. `counter` is a variable. The compiler routes reads and writes to the calling thread's copy.

### 7.2 Semantics

* Each `thread` gets its **own independent copy**, initialized from the declared initializer
* Fibers from `bestie.lib.concurrency` share the copy of the OS thread they run on
* Initialization is **per-thread at first access** (lazy, but compile-time lowered to a TLS slot — no heap allocation)
* The initializer must be a **constant expression**, as for a module-level `val` (`lang.md` §4.2)
* Copies are independent — writes in one thread are invisible to others

### 7.3 Scope

`threadlocal` is allowed at:

* **Module level** (top-level declaration). It is the one place a `var` of Bestie's own may appear there, because no two threads share it (`lang.md` §4.3)
* **Function level** (static local — initialized once per thread, not once per call)

`threadlocal` inside a regular expression or block (non-static context) is a **compile-time error**.

### 7.4 Rules

* `threadlocal var` — mutable per-thread binding. This is the form to use
* `threadlocal val` is a compile-time error: its value would be the same constant in every thread, which is what `const` is for
* The type may not own anything, because nothing runs at the end of a thread to free it
* No sharing across threads — compiler enforces this for `own` values
* `ptr` into a `threadlocal` from another thread is legal but programmer-responsibility (same as all `ptr` use)
* No runtime overhead beyond the platform TLS mechanism (hardware register + offset on x86_64/arm64)
* No `@threadlocal` annotation, no `ThreadLocal<T>` class — `threadlocal` is a first-class storage modifier

---

## 8. Memory Model

Whether two threads may touch the same memory, and what each is guaranteed to see, is a **language** question: no library can define it, because the answer constrains what the optimizer and the CPU are allowed to reorder. Core defines it here. `bestie.lib.concurrency` supplies the `Atomic<T>` and `Lock` types that make use of it.

### 8.1 Data Race

A **data race** occurs when two threads access the same memory location, at least one access is a write, the accesses are not ordered by a happens-before edge (§8.2), and neither is an atomic operation.

**A data race is undefined behavior.** It is the one place in Bestie where the compiler will not save you, and it is reachable only through `ptr<T>` — the constructs that carry ownership (`own`, `ref` fields, moves) cannot produce one, because `own` cannot be implicitly shared (§4) and the compiler rejects the attempt.

This is the same deal as the rest of the `ptr` axis (`memory.md` §15): the boundary is explicit in source, and past it the invariant is yours.

### 8.2 Happens-Before

Core guarantees the following edges. Everything written before the edge is visible to everything sequenced after it, with no explicit fence:

| Edge | Guarantee |
| ---- | --------- |
| **Program order** | Within one thread, effects appear in source order |
| **Spawn** | Everything the parent did before `thread.new(...)` happens-before the thread body begins |
| **Join** | Everything the thread body did happens-before `t.join()` returns |
| **Move** | A `move` across a spawn boundary carries the moved object's full prior state; the receiver observes it completely initialized |
| **Transitivity** | If A happens-before B and B happens-before C, then A happens-before C |

These edges are what make the ownership rules sound: transferring an `own` value into a thread needs no synchronization because the spawn edge already orders it.

Fibers run on a host `thread` and add no edges of their own — two fibers on the same scheduler are ordered by that thread's program order (`lib/concurrency.md` §3).

### 8.3 Atomic Ordering

An atomic operation carries an **ordering** that says which non-atomic accesses around it are constrained. Core fixes the vocabulary and the meanings; `bestie.lib.concurrency` provides `Atomic<T>`, whose operations take one of these:

| Ordering | Meaning |
| -------- | ------- |
| `Relaxed` | Atomic with respect to this location only. No ordering of other accesses. Safe for counters whose value is read later under some other edge |
| `Acquire` | On a load: no subsequent access in this thread may be reordered before it. Pairs with a `Release` store to give a happens-before edge |
| `Release` | On a store: no prior access in this thread may be reordered after it. Pairs with an `Acquire` load |
| `AcqRel` | On a read-modify-write: `Acquire` on the read, `Release` on the write |
| `SeqCst` | As above, plus a single total order over all `SeqCst` operations that every thread agrees on |

**A `Release` store observed by an `Acquire` load of the same location creates a happens-before edge** between the storing and loading threads. This is the primitive every lock, channel, and lock-free structure is built from.

Bestie has **no default ordering**. `Atomic<T>` operations name theirs, because a silently-`SeqCst` default is a hidden cost on architectures where it means a fence, and a silently-`Relaxed` default is a hidden bug. This is the same rule as everywhere else in the language: the cost is written down.

Atomic operations are never data races, whatever their ordering.

### 8.4 What Core Guarantees About Layout

* An access to a value of a primitive type, a `ptr<T>`, or any type at most one machine word wide and naturally aligned is a **single memory access**. The compiler will not split it into narrower accesses, and will not fabricate a write to a location the program did not write.
* Distinct fields of an object are distinct memory locations. Writing one field never writes another, so two threads touching two different fields of the same object do not race — field packing (`memory-layout.md` §4) never makes a write to one field write another as well. The compiler may join accesses to neighbouring fields only when the program makes all of them.
* Adjacent `bool` fields are byte-sized, not bit-packed, precisely so that this holds (`memory-layout.md` §4.3).
* Values wider than a machine word have no atomicity guarantee. Sharing one across threads requires a `Lock`, or ownership transfer.

### 8.5 What Core Does Not Guarantee

* That a `ptr<T>` shared across threads is race-free — that is programmer-owned (§5, `memory.md` §14)
* Any ordering between accesses to *different* locations, absent an edge from §8.2 or a `Release`/`Acquire` pair
* Progress. A spin loop with no atomic operation and no yield may be optimized as the compiler sees fit; use `Atomic<T>` or a `Lock`
* Anything about memory the program did not allocate — MMIO has its own rules (`api/memory.md` §5), and volatile semantics are **not** implied by any ordering above

---

## 9. What Core Does Not Include

Core provides `thread` and `threadlocal`. Everything else is **`bestie.lib.concurrency`**, built on top:

* Fibers (`Fiber`)
* Channels
* Mutexes, atomics
* Cooperative cancellation tokens
* Task groups (`taskGroup`) — concurrent work that ends before the call returns
* A work-stealing thread pool for fork/join (`WorkerPool`)
* Values that arrive over time (`Stream`, `Broadcast`)

These are **library helpers** — not language features and not OS APIs.

Actors and supervision belong in packages or application code, not in core and not in this library.

---

## 10. Summary

| Need | Use |
| ---- | --- |
| Parallel execution on multiple cores | `thread` (core) |
| Splitting one computation across cores | `WorkerPool` (`bestie.lib.concurrency`) |
| High-concurrency cooperative I/O | `Fiber` (`bestie.lib.concurrency`) |
| Several waits that must all finish, or fail together | `taskGroup` (`bestie.lib.concurrency`) |
| Values that arrive over time | `Stream` (`bestie.lib.concurrency`) |
| Message passing between threads | `Channel` (`bestie.lib.concurrency`) |
| Shared mutable state | Locks / atomics (`bestie.lib.concurrency`) |

> `thread` is the only core execution primitive.
> Parallelism is in core. Fibers and coordination are in lib.
