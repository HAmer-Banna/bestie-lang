# Bestie Standard Library — Concurrency

This document defines **`bestie.lib.concurrency`**.

Concurrency helpers sit in **std-lib**, not std-api: they do not talk to files, sockets, HTTP, or the OS process table. They are coordination tools built on the core `thread` primitive (and, for atomics, on CPU instructions).

Import:

```bestie
import bestie.lib.concurrency
```

---

## 1. Design Principles

1. **No duplication of core semantics** — `thread` remains the only parallel execution primitive
2. **No alternative concurrency models** — no async/await, no futures, no virtual threads
3. **Explicit over implicit** — no hidden scheduler on programs that do not import this package
4. **Zero magic** — a fiber scheduler exists only in binaries that use `Fiber`
5. **Same ownership rules as `thread`** — `Fiber.new` is compiler-known; illegal sharing is a compile-time error

If a problem can be solved with `thread` plus channels or locks, **do not invent a new abstraction**.

---

## 2. What This Package Contains

| Tool | Role |
| ---- | ---- |
| `Fiber` | Cooperative lightweight execution on a host `thread` |
| `Channel<T>` | Bounded message passing (CSP send/receive) |
| `Atomic<T>` | Explicit atomic operations on primitives |
| `Isolated<T>` | Places a value on its own cache line, to prevent false sharing |
| `Lock` | Last-resort exclusive lock for shared mutation |
| `CancellationToken` | Cooperative cancellation flag, passed explicitly |

### What this package does **not** contain

* Structured concurrency / supervised task groups
* Actors
* Futures, promises, `async` / `await`
* Reactive streams — `bestie/stream` (`std-framework/stream.md`)
* A standalone “backpressure” type — bounded `Channel` capacity *is* backpressure
* Deadlock-freedom proofs — locks can deadlock; that is the programmer’s problem
* Parallel collections or work-stealing pools (may be added later if justified)

---

## 3. Fibers (`Fiber`)

`Fiber` is a **cooperative lightweight thread**. It is the concurrent (not parallel) execution helper.

* Low-overhead, high-concurrency
* Cooperatively scheduled — yields control explicitly
* Runs on an OS `thread` managed by this package’s scheduler
* Does **not** run in parallel with other `Fiber` instances on the same scheduler
* Deterministic lifecycle within one scheduler

A program that never calls `Fiber.new` does not include the scheduler.

**Construction** — same shape as `thread.new`. There is no `.start { }` block form.

```bestie
import bestie.lib.concurrency.Fiber

val f = Fiber.new(() => compute())
```

**Available methods:**

| Method                | Description                                    |
| --------------------- | ---------------------------------------------- |
| `await()`             | Waits until the fiber completes                |
| `isCompleted(): bool` | Checks if execution finished                   |
| `cancel()`            | Cancels execution (explicit handling required) |
| `id(): int`           | Returns internal fiber identifier              |
| `Fiber.sleep(d: Duration)` | Parks the current fiber for at least `d`; other fibers run meanwhile |

**Yield points** — a `Fiber` yields at:

* `await()` calls on other fibers
* Explicit `Fiber.yield()` and `Fiber.sleep(d)`
* Blocking I/O calls, when the call site cooperates (see below)

**The I/O parking contract.** A fiber can only be parked on a blocking call if the code performing that call tells the scheduler. This package therefore publishes a hook:

```bestie
fun parkUntilReady(handle: int, interest: Readiness): void
```

`bestie.api.io`, `bestie.api.fs`, `bestie.api.network`, and `bestie.api.ipc` call it in place of blocking the OS thread when a scheduler is present, and block normally when one is not. That is the whole dependency: std-lib publishes the hook, std-api honors it, and neither imports the other's types.

A blocking call that does **not** honor the contract — FFI, a third-party binding, a syscall made directly — blocks the entire host thread and every fiber on it. This is not detectable at compile time. Use a dedicated `thread` for such work.

There is no preemptive scheduling of fibers. Execution is deterministic within a scheduler.

### 3.1 Class Rules

`Fiber` is a closed class, not inheritable, not a value class, created **only** via `Fiber.new`.

```bestie
Fiber.new()       // ❌ forbidden
Fiber.new(...)     // ✅
```

### 3.2 Ownership, panic, and bodies

The same rules as core `thread`:

* The body is a generic callable (`core/fp.md` §6.5); it sees only what its capture list names
* `[move x]` transfers an owner into the fiber; `[x]` copies a copyable value
* `ref` cannot cross the spawn boundary
* Deeply immutable values may be shared by address
* Body returns `void`
* A panic inside a fiber **terminates the entire program** (same as `thread`)

`Fiber.new` is **compiler-known**: the frontend applies the same spawn-site capture checks as `thread.new`. It is still a library type — it is not a keyword.

### 3.3 Parallel vs concurrent

| Primitive | Layer | Model | Scheduling | Parallelism |
| --------- | ----- | ----- | ---------- | ----------- |
| `thread`  | core | OS thread | Preemptive | Yes — explicit, guaranteed |
| `Fiber`   | std-lib | Fiber | Cooperative | No — concurrent only |

Use `thread` when work must run **at the same time** on multiple cores.
Use `Fiber` when you need high-concurrency **I/O or coordination** without the cost of OS threads.

### 3.4 `threadlocal`

Fibers share the `threadlocal` copy of the OS thread they run on. See `core/concurrency.md` §7.

---

## 4. Channels (`Channel<T>`)

`Channel<T>` is bounded, explicit message passing between `thread`s and/or `Fiber`s.

```bestie
val ch = Channel<int>.new(16)          // capacity 16
val sync = Channel<str>.new(0)         // rendezvous: send waits for receive
```

| Method | Description |
| ------ | ----------- |
| `Channel<T>.new(capacity: int)` | Create; `capacity == 0` is rendezvous |
| `send(value: T): void ! ChannelError` | Blocks if full; error if closed |
| `receive(): T ! ChannelError` | Blocks if empty; error if closed and drained |
| `close(): void` | Further sends fail; remaining values may still be received |

Rules:

* `T` may be a value type, `own` (moved through the channel), or an error union (`int ! WorkError`)
* Sending `own` transfers ownership to the receiver
* `ref` must not be sent — compile-time error (same as crossing a thread boundary)
* Capacity is the backpressure mechanism: a full channel blocks the sender
* No unbounded default; capacity is always explicit
* `Channel<void>` carries signals with no data: `ch.send(void)`. It keeps a count instead of a buffer of elements (`core/types.md` §8.5)
* Closing is idempotent; double-close of an already-closed channel is a no-op

```bestie
errors ChannelError {
    Closed
}
```

---

## 5. Atomic Operations

Atomics exist for **low-level performance-critical** code: lock-free structures, runtime internals. They are not the default tool for application logic.

```bestie
Atomic<T>
```

Rules:

* `T` must be a primitive value type at most one machine word wide
* `Atomic<T>` has the size of `T` and an alignment equal to its size (stricter than `T`'s alone on some 32-bit targets), so it can overlay memory laid out as a plain `T`: `p.cast<Atomic<T>>()` gives atomic access to a word that C code or another process owns (`core/memory.md` §8.8)
* Operations are explicit
* **Every operation names its ordering** — there is no default
* No hidden fences

### 5.1 Ordering

The ordering vocabulary and its guarantees are defined in **`core/concurrency.md` §8.3** — what an ordering means constrains the optimizer and the CPU, so it is language semantics, not a library choice. This package supplies the type that uses it.

```bestie
import bestie.lib.concurrency.Atomic
import bestie.lib.concurrency.Ordering

val counter = Atomic<int>.new(0)

counter.add(1, Ordering.Relaxed)          // just count
val n = counter.load(Ordering.Acquire)    // pairs with a release store
counter.store(n, Ordering.Release)
```

| Method | Notes |
| ------ | ----- |
| `load(o: Ordering): T` | `o` is `Relaxed`, `Acquire`, or `SeqCst` |
| `store(v: T, o: Ordering): void` | `o` is `Relaxed`, `Release`, or `SeqCst` |
| `add(v: T, o: Ordering): T` · `sub` | Read-modify-write; returns the previous value |
| `exchange(v: T, o: Ordering): T` | Unconditional swap; returns the previous value |
| `compareExchange(expected: T, desired: T, success: Ordering, failure: Ordering): T ?` | Present with the previous value on success, absent on failure |

```bestie
enum Ordering {
    Relaxed, Acquire, Release, AcqRel, SeqCst
}
```

Passing an ordering the operation cannot accept — `Acquire` on a store, `Release` on a load — is a compile-time error, not a silent upgrade.

**There is no `increment()` convenience.** It would have to pick an ordering on the caller's behalf, and that is exactly the hidden cost Bestie refuses. Write `counter.add(1, Ordering.Relaxed)` and mean it.

Atomics are library types, not keywords. They compile to CPU atomic instructions; they do not require `bestie.api.os`.

### 5.2 Cache-Line Isolation — `Isolated<T>`

The compiler packs fields for minimum size and never adds cache-line padding on its own (`core/memory-layout.md` §12). When two values are known to be written by different threads, isolate them by type:

```bestie
import bestie.lib.concurrency.Isolated

class Queue {
    head: Isolated<Atomic<uint>>
    tail: Isolated<Atomic<uint>>
}
```

`Isolated<T>` is a `value class` whose size and alignment are the target's cache-line size. Access the wrapped value through `.val`. The padding cost is visible in the field's type, not added by default.

---

## 6. Locks

Locks exist **only when mutation must be shared** and ownership transfer is impractical. They are a last resort.

```bestie
val lock = Lock.new()
lock.acquire()
updateSharedState()
lock.release()
```

Properties:

* Explicit acquire/release
* No implicit locking
* No reentrancy by default
* Does not bypass `own`/`ref` rules
* Does **not** promise deadlock freedom

Prefer `defer lock.release()` after `acquire()`.

---

## 7. Cancellation

`thread.interrupt()` and `Fiber.cancel()` are the primitive cancel signals. `CancellationToken` is the **composable** form for passing a cancel flag through library calls.

```bestie
class CancellationToken {
    fun cancelled(): bool
    fun cancel(): void
}
```

Rules:

* Explicit propagation — pass the token as a parameter
* Cooperative only — the body must poll `cancelled()`
* No forced termination
* No async exceptions

```bestie
fun worker(token: CancellationToken): void {
    while (not token.cancelled()) {
        doWork()
    }
}
```

---

## 8. Relationship to Other Layers

| Layer | Responsibility |
| ----- | -------------- |
| Core `thread` / `threadlocal` | Parallelism and TLS |
| `bestie.lib.concurrency` | Fibers, channels, atomics, locks, cancel tokens |
| `bestie.api.io` / `network` / `ipc` / `http` | Blocking I/O; park a `Fiber` or block a `thread` |
| `bestie.framework.*` | Actors, streaming, task groups — if they exist |

---

## 9. Summary

`bestie.lib.concurrency` provides:

* `Fiber` for cooperative concurrency
* `Channel<T>` for explicit message passing and backpressure
* `Atomic<T>` for lock-free primitives
* `Lock` for unavoidable shared mutation
* `CancellationToken` for cooperative shutdown

It intentionally avoids overlapping concurrency models.

**Core `thread` remains the primary parallel primitive.
This library exists so Bestie does not put a fiber runtime in the language.**
