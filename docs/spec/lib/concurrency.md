# Bestie Lib — Concurrency

This document defines **`bestie.lib.concurrency`**.

Concurrency helpers sit in **lib**, not api: they do not talk to files, sockets, HTTP, or the OS process table. They are coordination tools built on the core `thread` primitive (and, for atomics, on CPU instructions).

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
5. **Same ownership rules as `thread`** — every spawn point here is compiler-known; illegal sharing is a compile-time error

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
| `taskGroup` | Runs several fibers and returns only when all have ended |
| `WorkerPool` | Splits a computation across cores (fork/join) |
| `Stream<T, E>` | Values that arrive over time, and may fail |
| `StreamBuffer<T, E>` | A stream filled by its own fibers: `buffer`, `merge`, `produce` |
| `Broadcast<T>` | Gives each value to every subscriber |

### What this package does **not** contain

* Actors, and supervisors that restart failed tasks
* Futures, promises, `async` / `await` — a `Task` is the result of one task in a `taskGroup`, and is used only inside that group
* A push-based `Publisher`/`Subscriber` protocol, and timing operators such as `debounce` (§10.6)
* A standalone “backpressure” type — bounded `Channel` capacity *is* backpressure
* Deadlock-freedom proofs — locks can deadlock; that is the programmer’s problem
* Parallel collections, and a global pool that starts by itself

---

## 3. Fibers (`Fiber`)

`Fiber` is a **cooperative lightweight thread**. It is the concurrent (not parallel) execution helper.

* Low-overhead, high-concurrency
* Cooperatively scheduled — yields control explicitly
* Runs on the OS `thread` that created it, and stays there (§3.5)
* Does **not** run in parallel with other `Fiber` instances on the same scheduler
* Deterministic lifecycle within one scheduler

A program that never calls `Fiber.new` does not include the scheduler.

**Construction** — same shape as `thread.new`. There is no `.start { }` block form.

```bestie
import bestie.lib.concurrency.Fiber

val own f = Fiber.new(() => compute())
f.join()                                        // wait for it
Fiber.new([move req]() => serve(move req)).detach()  // or let it run on its own
```

**Available methods** — the same words as on a `thread`:

| Method              | Description                                                       |
| ------------------- | ----------------------------------------------------------------- |
| `join(own this)`    | Waits until the fiber finishes, and ends the handle               |
| `detach(own this)`  | Lets the fiber run on its own, and ends the handle                |
| `isAlive(): bool`   | Checks if the fiber is still running                              |
| `id(): int`         | Returns the fiber's identifier                                    |
| `cancel()`          | Asks the fiber to stop, and ends the wait it is in (§3.6)         |

**A fiber is joined or detached, exactly once**, as a thread is (`core/concurrency.md` §2). `Fiber.new` gives an `own Fiber` that has no `free()`, so a forgotten fiber is a leak error at compile time. Join a fiber that uses anything of yours by address; detach one that owns everything it uses, as a server does with each request.

Three functions of this package act on the **current** fiber. They need no `Fiber` value, so they are plain functions (`core/oop.md` §13.2):

```bestie
fun sleep(d: Duration): void ! CancelError    // waits for at least d; other fibers run meanwhile
fun yieldNow(): void                          // lets the other fibers run, then continues
fun cancelled(): bool                         // has someone called cancel() on this fiber?
```

**Yield points** — a `Fiber` lets others run when it **waits**, and nowhere else:

* `join()` on another fiber, and `await()` on a `Task` (§8)
* `send` and `receive` on a `Channel` that is not ready (§4)
* `acquire()` on a `Lock` that is taken (§6)
* `sleep(d)` and `yieldNow()`
* Blocking I/O calls, when the call site cooperates (see below)

**The I/O parking contract.** A fiber can only be parked on a blocking call if the code performing that call tells the scheduler. This package therefore publishes a hook:

```bestie
fun parkUntilReady(handle: int, interest: Readiness): void ! CancelError
```

`bestie.api.io`, `bestie.api.network`, `bestie.api.ipc`, and `bestie.api.os` call it in place of blocking the OS thread when the thread has fibers, and block normally when it has none. When it fails, they return the `Cancelled` variant of their own error set. That is the whole dependency: lib publishes the hook, api honors it, and neither imports the other's types.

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
* `[move x]` transfers an owner into the fiber, and the body may move it on (`core/fp.md` §7.7); `[x]` copies a copyable value
* `ref` cannot cross the spawn boundary
* Deeply immutable values may be shared by address
* Body returns `void`
* A panic inside a fiber **terminates the entire program** (same as `thread`)

`Fiber.new` is **compiler-known**: the frontend applies the same spawn-site capture checks as `thread.new`. It is still a library type — it is not a keyword.

### 3.3 Parallel vs concurrent

| Primitive | Layer | Model | Scheduling | Parallelism |
| --------- | ----- | ----- | ---------- | ----------- |
| `thread`  | core | OS thread | Preemptive | Yes — explicit, guaranteed |
| `Fiber`   | lib | Fiber | Cooperative | No — concurrent only |

Use `thread` when work must run **at the same time** on multiple cores.
Use `Fiber` when you need high-concurrency **I/O or coordination** without the cost of OS threads.

### 3.4 `threadlocal`

Fibers share the `threadlocal` copy of the OS thread they run on. See `core/concurrency.md` §7.

### 3.5 The Scheduler — Where and When Fibers Run

**Each OS thread runs its own fibers.** There is no pool behind them and no thread that you did not start:

* A fiber belongs to the thread that called `Fiber.new`, and it stays there until it ends. Two fibers of one thread never run at the same time, so data that only they use needs no atomics.
* The first `Fiber.new` on a thread creates its scheduler. A thread without fibers has none.
* `Fiber.new` does not run the body. It puts the fiber at the end of the queue, and the current code goes on.
* **The thread's own code counts as one more fiber.** When it waits, at any yield point, the others get their turn, in the order in which they became ready. When every fiber waits, the thread sleeps until something is ready.
* Code that computes for a long time without waiting holds up every other fiber of its thread. Call `yieldNow()` in the loop, or give the work to a `thread` or a `WorkerPool`.

```bestie
fun main() {
    val own f = Fiber.new(() => println("two"))
    println("one")
    f.join()                       // main waits here, so f runs
    println("three")
}
```

**When the body of a thread ends** and it still has detached fibers, the thread runs them to their end first, and `t.join()` waits for that. Nothing is cut off in the middle. `main` is the exception, as it is for detached threads: when it returns, the process ends (`core/lang.md` §11.2). Join what must finish, or use a `taskGroup` (§8).

**Between threads.** A `Fiber` handle cannot be sent to another thread; that is a compile-time error. Threads talk through a `Channel`, a `Lock`, or a `CancellationToken`, and any of them may wake a fiber on another thread.

### 3.6 Cancelling

`f.cancel()` asks a fiber to stop. Nothing is stopped by force: the fiber sees the request at its next wait, and leaves in the ordinary way, so its `defer`s run.

```bestie
errors CancelError { Cancelled }
```

* **A wait in a cancelled fiber fails at once.** `receive`, `send`, `sleep`, and every I/O call that parks (§3) end with the `Cancelled` variant of their error set: `ChannelError.Cancelled`, `CancelError.Cancelled`, `ReadError.Cancelled`. This holds for the wait the fiber is in and for each later one, so a fiber cannot get stuck after it was cancelled.
* `try` therefore does the right thing without any extra code: the error leaves the function, and `defer` and `errdefer` clean up on the way.
* **`join` and `acquire` are not ended.** Leaving a `join` early would leave a fiber that still uses your data, and a lock is held for a short time only. Cancel the fiber that you wait for, or use a `taskGroup`, which passes the request on.
* Code that computes and never waits asks `cancelled()` from time to time.
* Cancelling twice, or cancelling a fiber that has ended, does nothing.
* A `thread` that is not running a fiber has nothing to cancel: there, `cancelled()` is `false` and these waits never fail this way.

---

## 4. Channels (`Channel<T>`)

`Channel<T>` is bounded, explicit message passing between `thread`s and/or `Fiber`s.

```bestie
val own ch = Channel<int>.new(16)          // capacity 16
val own sync = Channel<own str>.new(0)         // rendezvous: send waits for receive
```

| Method | Description |
| ------ | ----------- |
| `Channel<T>.new(capacity: int)` | Create; `capacity == 0` is rendezvous |
| `send(value: T): void ! ChannelError` | Waits while full; error if closed |
| `receive(): T ! ChannelError` | Waits while empty; error if closed and drained |
| `trySend(value: T, timeout: Duration = Duration.ZERO): SendResult<T>` | Waits at most `timeout`, and gives the value back when it was not sent |
| `tryReceive(timeout: Duration = Duration.ZERO): T ? ! ChannelError` | Waits at most `timeout`; absent when nothing came |
| `close(): void` | Further sends fail; remaining values may still be received |

Rules:

* `T` may be a value type, `own` (moved through the channel), or an error union (`int ! WorkError`)
* Sending `own` transfers ownership to the receiver
* `ref` must not be sent — compile-time error (same as crossing a thread boundary)
* Capacity is the backpressure mechanism: a full channel blocks the sender
* No unbounded default; capacity is always explicit
* `Channel<void>` carries signals with no data: `ch.send(void)`. It keeps a count instead of a buffer of elements (`core/types.md` §8.5)
* Closing is idempotent; double-close of an already-closed channel is a no-op
* Closing wakes everyone who is waiting: a waiting `send` fails with `Closed`, and so does a waiting `receive` once the channel is empty

* A `send` or a `receive` that waits parks the current fiber, or blocks the thread when it has no fibers (§3.5)

```bestie
errors ChannelError {
    Closed,
    Cancelled          // the waiting fiber was cancelled (§3.6)
}

enum SendResult<T> {
    Sent,
    Full(T),           // no room within the timeout, or the fiber was cancelled while it waited
    Closed(T)
}
```

**What happens to an `own` value that could not be sent.** `send` takes the value, whatever the outcome: when it fails, the value is freed, as `freeDeep()` does, and nothing leaks. A sender that wants to keep the value uses `trySend`, which hands it back:

```bestie
switch (jobs.trySend(move job, timeout: Duration.new(50 as Millis))) {
    case SendResult.Sent             => {}
    case SendResult.Full(val own j)  => overflow.add(move j)       // still ours
    case SendResult.Closed(val own j) => j.freeDeep()
}
```

**Values that nobody received** belong to the channel. `ch.freeDeep()` frees them with it; `ch.free()` is for a `T` that owns nothing.

**Waiting for several channels at once** is `merge` (§10.4): one loop reads the values in the order in which they arrive. There is no `select`.

`tryReceive` does not exist when `T` is an error union, because `T ! E ?` is not a type (`core/types.md` §8.4).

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
| `compareExchange(expected: T, desired: T, success: Ordering, failure: Ordering): T ?` | Stores `desired` if the value is `expected`. **Absent when it stored**; otherwise the value that was there instead |

```bestie
enum Ordering {
    Relaxed, Acquire, Release, AcqRel, SeqCst
}
```

**The retry loop.** When another thread was first, the loop needs the value that thread wrote. `compareExchange` gives it, so there is no second load:

```bestie
var seen = high.load(Ordering.Relaxed)             // keep the highest value ever reported
while (sample > seen) {
    seen = high.compareExchange(seen, sample, Ordering.Relaxed, Ordering.Relaxed) ?: break
}
```

It never fails without a reason: a present result always differs from `expected`.

Passing an ordering the operation cannot accept — `Acquire` on a store, `Release` on a load — is a compile-time error, not a silent upgrade.

**A barrier without an atomic operation** is `fence(o: Ordering): void`. It orders ordinary memory accesses between CPUs, for lock-free code that uses one barrier for several `Relaxed` operations. Prefer the ordering on the operation itself, which is easier to check. A device needs `deviceFence` instead (`api/memory.md` §6.1).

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
val own lock = Lock.new()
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

**Fibers and locks.** When the lock is taken, `acquire()` parks the current fiber, and the other fibers of the thread go on running. The holder may be one of them, so blocking the whole thread would be a deadlock. Only a thread without fibers is blocked. A fiber may wait while it holds a lock, but everyone who wants the lock waits with it, so keep the time short. The fiber or thread that acquired a lock is the one that releases it, and acquiring it a second time without releasing it is a deadlock.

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

* Explicit propagation — pass the token as a parameter, by address
* Cooperative only — the body must poll `cancelled()`. A token does not end a wait; `Fiber.cancel()` does (§3.6)
* No forced termination
* No async exceptions

```bestie
fun worker(token: ptr<CancellationToken>): void {
    while (not token.val.cancelled()) {
        doWork()
    }
}
```

---

## 8. Task Groups (`taskGroup`)

`taskGroup` runs several pieces of **waiting** work at once — requests, queries, file reads — and **does not return while any of them is still running**. No task is leaked, and no error is lost.

```bestie
import bestie.lib.concurrency.taskGroup

fun loadPage(id: int): Page ! FetchError {
    return try taskGroup<FetchError>([id](g) => {
        val user  = g.val.spawn([id]() => fetchUser(id))
        val posts = g.val.spawn([id]() => fetchPosts(id))      // both are in flight
        return Page.new(user: try user.await(), posts: try posts.await())
    })
}
```

`E` is the error set the tasks may fail with. It is written at the call, because `g`'s type needs it before the body is read. Tasks that cannot fail use `taskGroup<never>`. The other type parameters are inferred.

```bestie
fun <E, T, F impl fn(ptr<TaskGroup<E>>) -> T ! E> taskGroup(body: F): T ! E

class TaskGroup<E> {                       // created only by taskGroup
    fun <R, F impl fn() -> R ! E> spawn(own f: F): Task<R, E>
    fun cancel(): void
    fun cancelled(): bool
}

value class Task<R, E> {
    fun await(): R ! E
}
```

| Method | Meaning |
| ------ | ------- |
| `taskGroup<E>(body)` | Runs `body` with a new group, waits for every task, then returns the body's result or the first error |
| `g.val.spawn(f)` | Starts `f` on a new fiber, on the caller's scheduler |
| `t.await()` | Parks the caller until that task ends, then gives its result |
| `g.val.cancel()` | Asks every task in the group to stop, as `Fiber.cancel()` does for each |
| `g.val.cancelled()` | For a long-running task to check |

**Errors.**

* The **first** failure, in a task or in the body, cancels the rest of the group. `taskGroup` waits for them to end and returns that error.
* After a failure, every `await()` in the group returns that first error, so the body's `try` leaves at once.
* A failure always reaches the caller of `taskGroup`, even when nobody awaited the task. A task whose failure is acceptable handles it inside its own body.

**Cancellation follows `Fiber.cancel()`** (§3.6). A task that waits, for a channel, a socket, or a timer, stops waiting at once with `Cancelled`, so one stuck task cannot hold the group. Only a task that computes without looking at `cancelled()` delays the return, because `taskGroup` does not return while it runs. An error that a task returns after the group was cancelled is dropped: the first one is the reason. Cancelling the fiber that is inside `taskGroup` cancels the group, so nested groups stop from the outside in.

**Sharing with tasks.**

* A task may capture the address of anything declared outside the `taskGroup` call: it is still alive when the last task ends. Do not give a task the address of a local declared inside the body.
* `[move x]` gives an owner to the task. A slice cannot be captured, because `spawn` returns before the task ends.
* When `R` is an owner, the first `await()` moves it out and a second one panics. A result nobody awaited is freed with the group.

**Cost.** Each `spawn` allocates one fiber and room for its result. The group has no limit of its own, so for ten thousand items start a fixed number of tasks that take items from a `Channel`.

A task group is **concurrent, not parallel** (§3.3): its tasks take turns on one thread. It makes waiting faster, not computing. To compute on several cores, use a `WorkerPool`.

---

## 9. Fork/Join (`WorkerPool`)

A `WorkerPool` splits one **computation** across cores. It owns a fixed set of OS threads. When a computation forks, an idle worker takes the waiting half; if none is idle, the current thread runs it.

```bestie
import bestie.lib.concurrency.WorkerPool

fun sum(pool: ptr<WorkerPool>, xs: slice<float64>): float64 {
    if (xs.length <= 4096) {
        var total = 0.0
        for (x in xs) { total += x }
        return total
    }

    val (left, right) = xs.splitAt(xs.length / 2)
    val (a, b) = pool.val.join(
        [pool, left]()  => sum(pool, left),
        [pool, right]() => sum(pool, right)
    )
    return a + b
}

val own pool = WorkerPool.new(workers: 7)
defer pool.free()                          // stops and joins the worker threads

val total = sum(pool.address(), prices[..])
```

```bestie
class WorkerPool {
    public init(workers: int)

    fun <A, B, F impl fn() -> A, G impl fn() -> B> join(f: F, g: G): (A, B)

    fun <T, F impl fn(int, slice<var T>) -> void> parallelFor(
        xs: slice<var T>, grain: int, body: F
    ): void
}
```

**`new(workers)`** starts that many threads. The thread that calls `join` works too, so one worker fewer than the number of cores (`cpuCount`, `api/os.md` §10) keeps every core busy. With `workers: 0` everything runs on the caller, in order, which is useful for debugging. A negative count panics.

**`join(f, g)`** runs both callables, possibly at the same time, and returns both results after both have ended. Tasks that can fail return their errors as values: `val (a, b) = pool.val.join(…)`, then `try a` and `try b`. One failure does not stop the other task.

**`parallelFor(xs, grain, body)`** cuts `xs` into chunks of at most `grain` elements and calls `body` once for each chunk, with the index where the chunk starts:

```bestie
// input: slice<Pixel>, output: slice<var Pixel>
pool.parallelFor(xs: output, grain: 4096, body: [input](start, chunk) => {
    for (i in 0..chunk.length) {
        chunk[i] = shade(input[start + i])
    }
})
```

The loop over a chunk is ordinary code in `body`, so it is optimized like any other loop. The chunks depend only on `xs.length` and `grain`, never on the number of workers. A `grain` below 1 panics.

### 9.1 Cost

* **No allocation per fork.** `join` does not return before both tasks end, so the waiting task lives in the caller's stack frame. Each worker has a fixed-size queue; when it is full, `join` runs both callables itself.
* `f` is a direct call. `g` is a direct call when nobody took it, and one indirect call when a worker did.
* A fork still costs more than a function call. Stop splitting when a piece is small — the `4096` above — and measure to choose the number.
* The pool is always a value the program created and passed. There is no global pool.

### 9.2 Rules

`join` and `parallelFor` are compiler-known, like `Fiber.new`, and check what the callables capture:

| Capture | `join` | `parallelFor` body |
| ------- | ------ | ------------------ |
| `[x]` — a copy | ✅ | ✅ |
| `[s]` — a `slice<T>` | ✅ | ✅ |
| `[s]` — a `slice<var T>` | ✅ In one of the two tasks | ❌ Several threads run the same body; write to `chunk` |
| `[p = x.address()]` | ✅ Races are the programmer's, as with `thread` | ✅ Same |
| `[var x]` | ✅ | ❌ Several threads would change one copy |
| `[move x]` | ❌ | ❌ |
| A `fn[]` | ❌ It may lead to state that is not safe to share | ❌ |

* `[move x]` is not needed: a task ends before the call returns, so it can use the address of what the caller owns.
* Because exclusive slices cannot be shared (`core/types.md` §6), two tasks that write the same elements through slices are a **compile-time error**, not a race.
* Everything written before the call is visible to both tasks, and everything they wrote is visible after it returns.
* Tasks may call `join` again. A waiting thread runs other tasks, so nested calls cannot use up the pool.
* For the same reason, do not hold a `Lock` across a `join`: the waiting thread may pick up a task that wants the same lock. `threadlocal` values may also change across the call, and `join` here means the two tasks, not a thread.
* Tasks are for **computing**. One that blocks on I/O holds a core idle, and `join` never parks a fiber: it keeps the host thread, and every fiber on it, busy until both tasks end.
* A panic in a task terminates the program, as in any thread.

### 9.3 Choosing

| The work | Use |
| -------- | --- |
| Runs for a long time on its own | `thread` |
| Waits for several things and needs them all | `taskGroup` |
| Computes on data that can be split | `WorkerPool` |
| Handles values one by one as they arrive | `Stream` (§10) |

---

## 10. Streams (`Stream<T, E>`)

A `Stream<T, E>` gives values that **arrive over time**: messages from a channel, rows from a cursor, lines from a socket. Asking for the next value may **wait**, and may **fail** with an error from `E`.

```bestie
import bestie.lib.concurrency

fun watch(orders: ptr<Channel<Order>>) {
    for (o in orders.val.asStream().filter(o => o.total > 1000).take(100)) {
        notify(o)                          // the loop waits for each order
    }
}
```

`Sequence<T>` (`functional.md`) has the same operators for values that are **computed**. The two types stay separate so that a reader can tell whether a loop may wait or fail:

| | `Sequence<T>` | `Stream<T, E>` |
| - | ------------- | -------------- |
| Next value | Computed now | Arrives later; the caller waits |
| Can fail | No | Yes, with `E` |
| Read again | Starts from the beginning | Continues; values already read are gone |

### 10.1 The Protocol

```bestie
protocol Stream<T, E> {
    fun iterator(): StreamIterator<T, E>
}

protocol StreamIterator<T, E> {
    fun next(): T ? ! E                    // a value, the end, or a failure
}
```

This is the shape `for` already accepts (`core/lang.md` §13), so a stream needs no loop of its own:

* A stream that can fail is read with **`try for`**, which passes the error to the caller.
* A stream that cannot fail is a `Stream<T, never>` and is read with a plain `for`, because `T ! never` is `T` (`core/exceptions.md` §4.4).
* After the end or a failure, the stream is finished: `next()` returns `absent`.

A stream is **pulled**. Nothing happens until the loop asks for a value, so a slow reader makes the source wait. Waiting parks the current fiber, or blocks the thread when there is none (§3).

### 10.2 Creating One

| Source | Produces |
| ------ | -------- |
| `ch.asStream()` | The values of a `Channel<T>` until it is closed and empty, or the reading fiber is cancelled — `Stream<T, never>` |
| `xs.asStream()` | The elements of any `Iterable<T>` — `Stream<T, never>` |
| `stream(f)` | The results of calling `f: fn() -> T ? ! E`, until it returns `absent` or fails |
| A type with `impl Stream<T, E>` | Whatever its iterator reads |

`stream(f)` adapts anything that already has such a function:

```bestie
val own cur = try conn.val.execute(sql)
defer cur.close()

val rows = stream([c = cur.address()]() => c.val.next())      // a stream of rows, failing with DbError

try for (row in rows.take(50)) {
    print(row)
}
```

A stream does not own its source. Whoever opened the cursor closes it.

### 10.3 Operators

| Group | Operators |
| ----- | --------- |
| Transform | `map`, `tryMap(f)` (`f` returns `R ! E`, and a failure ends the stream), `mapNotAbsent`, `scan` |
| Select | `filter`, `take(n)`, `takeWhile`, `drop(n)`, `dropWhile` |
| Errors | `mapError(f)` — changes the error set |
| End the chain | `toList(): own List<T> ! E`, `fold(initial, op): R ! E`, `first(): T ? ! E`, `count(): int ! E` |

**Cost.** None of these starts a fiber or allocates, except `toList()`. As with `Sequence<T>`, each operator is a small `value class` that holds its source and its callable, so a chain compiles to one loop around the source.

An operator that skips an `own` element frees it with `freeDeep()`.

A stream over a slice is a view (`core/types.md` §6). To store a stream or return one whose type cannot be written, `s.boxed()` returns `own BoxedStream<T, E>`, for one allocation and one indirect call per value.

### 10.4 Reading Ahead — `StreamBuffer<T, E>`

Some work must go on while the reader is busy, or come from two sources at once. That needs fibers, so it is a separate, owned object with a stated capacity:

| Function | Starts |
| -------- | ------ |
| `s.buffer(capacity)` | One fiber that reads `s` ahead |
| `merge(a, b, capacity)` | One fiber for each source; values come in order of arrival |
| `produce<T, E>(capacity, body)` | One fiber running `body`, which sends values to the channel it receives |

```bestie
val own quotes = merge(feedA(), feedB(), capacity: 64)
defer quotes.close()                       // stops both fibers and waits for them

try for (q in quotes.asStream()) {
    if (q.price > limit) { break }
}
```

* All three return an `own StreamBuffer<T, E>`: a bounded channel together with the fibers that fill it. `asStream()` reads it.
* **Closing is required and checked.** `close(own this)` cancels the fibers, joins them, and discharges the object, so forgetting it is the ordinary leak error, and no fiber outlives its reader. Values left in the buffer are freed.
* When the buffer is full, its fibers wait. There is no unbounded form.
* If a source fails, the values that arrived before the failure are read first, and then the error. In a `merge`, a failure also stops the other source.
* The fibers keep their source, so the source cannot be a view.

```bestie
val own ticks = produce<Reading, SensorError>(capacity: 16, [sensor](out) => {
    while (true) {
        val r = try sensor.val.read()
        out.val.send(r) catch |e| { return }       // closed: the reader has gone
    }
})
defer ticks.close()
```

### 10.5 Many Readers — `Broadcast<T>`

A channel gives each value to **one** receiver. A `Broadcast<T>` gives each value to **every** subscriber:

```bestie
val own prices = Broadcast<Quote>.new(capacity: 256, overflow: Overflow.DropOldest)

prices.publish(q)                          // from any fiber or thread

val own sub = prices.subscribe()
defer sub.close()                          // ends the subscription
for (q in sub.asStream()) { show(q) }      // Stream<Quote, never>
```

* `sub.close()` ends the subscription and discharges it, as `close(own this)` on a `StreamBuffer` does.
* Each `Subscription<T>` has its own buffer of `capacity` values and receives what is published after it was created.
* `overflow` says what happens when a subscriber falls behind: `Suspend` (the publisher waits), `DropOldest`, or `DropNewest`. `sub.dropped()` counts the values it lost.
* `T` must be copyable, since every subscriber receives each value.
* `prices.close()` says that nothing more will be published, and ends every subscriber's stream once its buffer is empty. As on a `Channel`, it does not end the object itself. Close the subscriptions before the `Broadcast` is freed.

### 10.6 Rules

* A stream has one reader at a time. To share the work between fibers, let them receive from one channel.
* Cancelling the fiber that reads a stream ends the wait it is in (§3.6): a stream that can fail gives the `Cancelled` error of its source, and a `Stream<T, never>` ends.
* Timing operators such as `debounce` and `sample`, and retry policies, are not included. They are choices about a program's behaviour, and they can be written with what is here: see `effective-bestie/examples/stream-operators.md`.

---

## 11. Relationship to Other Layers

| Layer | Responsibility |
| ----- | -------------- |
| Core `thread` / `threadlocal` | Parallelism and TLS |
| `bestie.lib.concurrency` | Fibers, channels, atomics, locks, cancel tokens, task groups, worker pools, streams |
| `bestie.api.io` / `network` / `ipc` / `http` | Blocking I/O; park a `Fiber` or block a `thread` |
| Packages and applications | Actors, frameworks |

---

## 12. Summary

`bestie.lib.concurrency` provides:

* `Fiber` for cooperative concurrency
* `Channel<T>` for explicit message passing and backpressure
* `Atomic<T>` for lock-free primitives
* `Lock` for unavoidable shared mutation
* `CancellationToken` for cooperative shutdown
* `taskGroup` for concurrent work that ends before the call returns
* `WorkerPool` for splitting a computation across cores
* `Stream<T, E>` for values that arrive over time, with `Broadcast<T>` for many readers

It intentionally avoids overlapping concurrency models.

**Core `thread` remains the primary parallel primitive.
This library exists so Bestie does not put a fiber runtime in the language.**
