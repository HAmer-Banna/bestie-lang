# bestie.api.os — Operating System API

This document defines the **Bestie Standard OS API (`bestie.api.os`)**.

`bestie.api.os` is how a program talks to the operating system it is running on: processes, environment, signals, clocks, limits, and entropy.

It is **not** a framework, **not** a runtime, and **not** a replacement for the core language.

---

## 1. Scope and Non-Goals

### 1.1 What `bestie.api.os` Provides

* Process creation, waiting, and termination, with pipes as ordinary streams
* Termination of the calling process
* Environment variables and working directory
* Signals, waited for like any other input
* OS clocks — wall time and monotonic time
* Resource limits and thread scheduling
* Runtime platform introspection
* Cryptographically secure entropy

### 1.2 What `bestie.api.os` Does *Not* Provide

* File system operations (see `bestie.api.fs`)
* Networking (see `bestie.api.network`)
* Interprocess communication beyond a child's stdio — pipes, local sockets, shared memory, semaphores (see `bestie.api.ipc`)
* Console I/O (see `bestie.api.io`)
* A shell, or any command-string parsing
* Compile-time platform facts — those are core `target.*` constants (§10)
* Pseudo-random numbers (see `bestie.lib.random`)

---

## 2. Design Principles

1. **Every OS call can fail, and says so.** There are no silent no-ops.
2. **Classes for owned OS resources, value types for descriptions**
3. **Functions for stateless queries**
4. **No global mutable abstractions** — no ambient environment object, no global clock
5. **Reuse the layers below** — process pipes are `bestie.api.io` streams, times are `bestie.lib.datetime` values
6. **Intent is not guarantee.** Where the OS may refuse, the API says so rather than pretending.

---

## 3. Namespacing

```text
bestie.api.os
```

No re-exports.

---

## 4. Class Kinds and Ownership Rationale

| Type | Kind | Why |
| ---- | ---- | --- |
| `Process` | `class` | Owns a child process handle and its pipe streams. Identity is essential — waiting on "a" process rather than *this* one would be a correctness bug. |
| `ChildInput` · `ChildOutput` | `class` | The parent's end of one pipe to a child. |
| `ProcessOutput` | `class` | Everything that a finished child wrote. |
| `SignalQueue` | `class` | Owns the registration of some signals, which must end. |
| `SpawnOptions` | `class` | Owns an optional environment map and handle list, and is mutated while being configured. |
| `HandleToken` | `value class` | The numeric value of a handle passed to a child. A description, not an owner — adopting it is what creates an owner (`bestie.api.ipc` §10). |
| `Stdio` | `enum` | A closed set of three dispositions for a child stream. |
| `ExitStatus` | `enum` | A process ends by exiting with a code **or** by being killed by a signal. Two variants, never both. |
| `Signal` | `enum` | The signals with a name, and `Other` for the rest. |
| `Priority` | `enum` | A closed set of scheduling intents. |
| `ResourceKind` | `enum` | A closed set of limit categories. |
| `ResourceLimit` | `value class` | A soft/hard pair. No identity, copied inline. |
| `PlatformInfo` | `data class` | A snapshot of runtime facts, read once and never mutated. Structural equality is meaningful. |

`Process` with its streams and `SignalQueue` are the only owned resources here. Everything else is a plain description or a stateless function.

---

## 5. Processes

### 5.1 `Stdio` and `SpawnOptions`

```bestie
enum Stdio {
    Inherit,     // child shares this process's stream
    Pipe,        // child gets a pipe the parent can read or write
    Null         // child's stream is discarded
}

class SpawnOptions {
    var stdin:  Stdio = Stdio.Inherit
    var stdout: Stdio = Stdio.Inherit
    var stderr: Stdio = Stdio.Inherit
    val own workingDir: str ? = absent              // absent means inherit
    val own env: Map<own str, own str> ? = absent   // absent means inherit the parent's environment
    val own pass: List<HandleToken> ? = absent      // extra handles this child inherits
}

value class HandleToken {
    raw: uint64                     // the handle's value; identical in parent and child
    fun toStr(): own str
}

fun parseHandleToken(text: str): HandleToken ! OsError
```

An absent `env` **inherits**; a present one **replaces** entirely. There is no merge mode, because "merge" needs a collision rule that differs per use.

**Every handle `bestie.api` creates is non-inheritable.** A child receives its three stdio streams and exactly the handles listed in `pass` — to that child only, so a concurrent `spawn` on another thread cannot pick them up. A `HandleToken` comes from the `token()` method of a `bestie.api.ipc` type; the child learns its value through its arguments or environment (`HandleToken.toStr()` / `parseHandleToken`) and adopts it with `bestie.api.ipc` (§10 there). A token that names no handle open in this process is `OsError.InvalidArgument` at `spawn`.

### 5.2 `Process`

```bestie
class Process {
    var own stdin:  ChildInput ?     // present only when Stdio.Pipe was requested
    var own stdout: ChildOutput ?
    var own stderr: ChildOutput ?

    fun pid(): int
    fun kill(sig: Signal): void ! OsError
    fun tryWait(): ExitStatus ? ! OsError       // absent when still running

    fun wait(own this): ExitStatus ! OsError    // waits for the end of the child
    fun detach(own this): void                  // lets the child run on its own

    private deinit() { }
}

class ChildInput  impl Writer { ... }           // each with close(own this): void
class ChildOutput impl Reader { ... }

fun spawn(path: str, args: slice<str>, opts: ptr<SpawnOptions>): own Process ! OsError
```

**A child is waited for or detached, exactly once**, as a thread is joined or detached (`core/concurrency.md` §2). A `Process` has no `free()`, so a child that nobody thinks of any more is a compile-time error, not a zombie. `wait` parks a fiber.

* `tryWait()` returns `ExitStatus ? ! OsError`: exited with this status, still running, or the query failed. Three outcomes, three-outcome type (`core/types.md` §8.4). It does not end the `Process`; a `wait()` after it returns at once.
* `kill` sends the signal and returns. Call `wait` afterwards to see the child end.
* `wait` and `detach` close the streams that are still in the `Process`. For `wait`, a child that reads its input sees the end of it. Read the output first, because a child whose output is closed cannot write any more.

**Pipes are `bestie.api.io` streams.** A child's output is a `Reader`, so everything that already reads a stream reads a subprocess — `BufferedReader`, `TextReader`, `copy` — with no process-specific code. To use a stream on its own, move it out: `move proc.stdout`.

**Reading two streams one after the other can hang.** A pipe holds only some kilobytes. If you read `stdout` to its end while the child fills `stderr`, both of you wait for ever. Read them in two fibers or threads, or let `capture` do it:

```bestie
class ProcessOutput {
    val status: ExitStatus
    val own stdout: List<byte>
    val own stderr: List<byte>
}

fun capture(path: str, args: slice<str>, limit: int): own ProcessOutput ! OsError
```

`capture` starts the child without input, reads both streams at the same time, and waits. More than `limit` bytes of output ends the child and is `OsError.OutputTooLarge`.

Rules:

* No shell expansion. `path` is an executable, not a command line, and `args` are passed to the child as written — there is no string a shell could reinterpret. Windows has only one string for all arguments; it is quoted so that the usual C runtime splits it into the same arguments again.
* No implicit `PATH` resolution. Pass an absolute path, or resolve it yourself.

### 5.3 `ExitStatus`

```bestie
enum ExitStatus {
    Exited(int32),      // the process returned this code
    Signaled(Signal)    // the process was terminated by this signal

    fun success(): bool = this is ExitStatus.Exited(0)
}
```

A process that was killed did not "exit with 137". Collapsing both outcomes into one integer — the shell convention of `128 + signal` — makes a genuine exit code of `137` indistinguishable from a `SIGKILL`. The enum keeps them distinct, and `switch` forces the caller to consider both.

### 5.4 Example — capturing a child's output

```bestie
import bestie.api.io.TextReader
import bestie.api.io.Encoding

fun gitRevision(): own str ! (OsError | ReadError) {
    val own opts = SpawnOptions.new(
        stdin:  Stdio.Null,
        stdout: Stdio.Pipe,
        stderr: Stdio.Null
    )
    defer opts.freeDeep()

    val args : array<str>[] = {"rev-parse", "HEAD"}

    val own proc = try spawn("/usr/bin/git", args[..], opts.address())
    errdefer proc.detach()              // if reading fails, let it end by itself

    val own out = move proc.stdout ?: return OsError.NoPipe
    val own text = TextReader.new(move out, Encoding.Utf8)
    defer text.close()

    val own rev = try text.readAll()
    errdefer rev.free()

    val status = try proc.wait()
    if (not status.success()) { return OsError.ChildFailed }
    return move rev
}
```

### 5.5 Terminating This Process

```bestie
fun exit(code: int32): never
```

`exit` terminates the calling process immediately. Its return type is `never` (`core/exceptions.md` §4.4), so a call satisfies any expected type and the compiler knows control does not continue past it:

```bestie
val own cfg = loadConfig(path) catch |e| {
    println("config: ${renderError(e)}")
    exit(2)
}
```

Rules:

* `exit` does **not** run `defer` statements, does not call `deinit()`, and does not flush buffered writers. It is process termination, not scope exit — anything that must be flushed or released must be handled first.
* Code `0` conventionally means success. This API assigns no meaning to any other value.
* Returning normally from `main` exits with `0`. `exit` exists for paths that must report a different code, which `main`'s `void` return cannot express.

---

## 6. Environment and Working Directory

```bestie
fun getEnv(key: str): own str ?
fun setEnv(key: str, value: str): void ! OsError
fun removeEnv(key: str): void ! OsError
fun envVars(): own Map<own str, own str> ! OsError

fun currentDir(): own str ! OsError               // view it as a path with Path.new
fun setCurrentDir(dir: Path): void ! OsError
```

There is no ambient environment object. `envVars()` returns a **snapshot** — a copy taken at the call, not a live view, because the environment can change underneath a live view and a snapshot is what callers actually reason about.

The process environment is **process-global mutable state**, which Bestie otherwise avoids. `setEnv` is therefore not thread-safe with respect to a concurrent `getEnv` on most platforms; set what you need before spawning threads.

---

## 7. Signals

### 7.1 `Signal`

```bestie
enum Signal {
    Term, Int, Hup, Quit, Usr1, Usr2, Pipe, Alarm, Child, Kill, Stop,
    Segv, Bus, Ill, Fpe, Abrt,       // how a program crashes
    Other(int32)                     // any other, with the number the system uses
}
```

* `Kill` and `Stop` may be **sent** but never received — the OS does not deliver them to the program. Asking for one is `OsError.Unsupported`.
* The five crash signals occur in the `ExitStatus` of a child. In the program itself they mean that it is broken, so asking for one is `OsError.Unsupported` as well.
* On Windows, `Int` is Ctrl-C and `Term` is the request to close the console or to shut down. The other signals are `OsError.Unsupported` there.

The hosted runtime sets `Pipe` to **ignored** before `main`. A write to a pipe or socket whose reader is gone therefore fails with `WriteError.Closed` from that write, instead of terminating the process.

**A signal never ends a call.** Reading, waiting, and all other calls of `bestie.api` go on when a signal arrives (`io.md` §9).

### 7.2 Waiting for a Signal

```bestie
class SignalQueue {
    fun wait(): Signal ! OsError         // parks the fiber, or blocks the thread
    fun close(own this): void            // the signals do what they did before
}

fun signals(val which: Signal...): own SignalQueue ! OsError
```

**This is the way to receive signals.** While the queue exists, the named signals do not stop the program. They are kept, and `wait()` gives them to ordinary code, which may allocate, lock, and do I/O like any other code. A server that stops cleanly is then short:

```bestie
fun run(address: SocketAddress): void ! (OsError | NetError) {
    val own stop = try signals(Signal.Term, Signal.Int)
    defer stop.close()

    val own listener = try listen(address)
    defer listener.close()

    val own server = Fiber.new([l = listener.address()]() => {
        serve(l) catch |e| { logEnd(e) }        // NetError.Cancelled when we stop it
    })
    defer server.join()
    defer server.cancel()                       // runs first: ends the wait in accept()

    try stop.wait()                             // until Ctrl-C or a request to stop
}
```

* A signal that arrives several times before it is waited for is delivered once, as the systems do it.
* A second queue for the same signal is `OsError.InvalidArgument`: only one part of a program can decide what a signal means.
* The clients of this server run in fibers that were detached, and they end when `main` returns. A server that wants to complete them counts them and waits for the count to reach zero, for a limited time.
* For a signal that is handled again and again, such as `Hup` for "read the configuration again", call `wait()` in a loop in a fiber of its own.

### 7.3 Handlers

```bestie
fun onSignal(sig: Signal, handler: fn(Signal) -> void): void ! OsError
fun resetSignal(sig: Signal): void ! OsError
```

A handler runs at once, in the middle of whatever the program is doing. It is for the few cases where a queue is too late, such as a program without any place that waits. **It runs in a severely restricted context**, because it may interrupt the program at any instruction, including partway through an allocation or while a lock is held:

* The handler is a `fn(Signal) -> void` — a plain function pointer (`core/fp.md` §6.3). A capturing lambda does not convert to it, because there is nowhere its captures could safely live during an asynchronous delivery; a handler reaches state through module-level bindings, as below
* Do not allocate, do not free, do not take a `Lock`, and do not perform I/O
* Do not `panic` — a panic inside a handler terminates the process from an undefined program point

So a handler records, and ordinary code acts:

```bestie
import bestie.lib.concurrency.Atomic
import bestie.lib.concurrency.Ordering

val stopAsked = Atomic<bool>.new(false)

fun simulate(): void ! OsError {
    try onSignal(Signal.Int, s => stopAsked.store(true, Ordering.Release))
    while (not stopAsked.load(Ordering.Acquire)) {
        computeStep()                    // never waits, so it looks at the flag
    }
}
```

A signal has a queue or a handler, not both.

---

## 8. Clocks

```bestie
fun now(): Instant
fun monotonic(): Duration
fun timeZoneName(): own str ! OsError      // such as "Europe/Berlin"
```

* `now()` returns an `Instant` from `bestie.lib.datetime` — this package defines no time type of its own. It is wall-clock time and may jump backwards when the system clock is adjusted.
* `monotonic()` returns a `Duration` since an **unspecified fixed point** that does not change while the process runs. It never goes backwards. Its absolute value is meaningless; only differences are.

Measuring an interval always uses `monotonic()`:

```bestie
val start = monotonic()
doWork()
val elapsed = monotonic() - start
```

Both are infallible — a platform without these clocks cannot host Bestie.

`timeZoneName()` is the zone that the user of this machine has set. Nothing uses it by itself. A program that wants to show local time asks for it and passes it on:

```bestie
val own name = try timeZoneName()
defer name.free()
val own zone = try TimeZone.of(name)        // lib/datetime.md §4.1
```

---

## 9. Resource Limits and Thread Scheduling

### 9.1 Limits

```bestie
enum ResourceKind {
    OpenFiles, StackSize, AddressSpace, CpuTime, CoreDumpSize
}

value class ResourceLimit {
    soft: uint64          // the enforced limit
    hard: uint64          // the ceiling the soft limit may be raised to
}

fun getLimit(kind: ResourceKind): ResourceLimit ! OsError
fun setLimit(kind: ResourceKind, limit: ResourceLimit): void ! OsError
```

Raising a soft limit above the hard limit, or raising the hard limit without privilege, is `OsError.PermissionDenied`.

### 9.2 Thread Scheduling

Core `thread` (`core/concurrency.md` §2) provides spawn, `join`, `isAlive`, `id`, and `interrupt` — the portable surface that means the same thing everywhere. **Scheduling policy is platform-specific and lives here**, because this is the layer allowed to change as operating systems do.

```bestie
enum Priority {
    Idle, Low, Normal, High, Realtime
}

fun setPriority(t: ptr<thread>, level: Priority): void ! OsError
fun getPriority(t: ptr<thread>): Priority ! OsError
fun setAffinity(t: ptr<thread>, cpus: ptr<const Set<int>>): void ! OsError
fun setName(t: ptr<thread>, name: str): void ! OsError
```

Rules:

* Every call is fallible — an OS may refuse a priority, ignore affinity, or cap a name's length. Failures are `! OsError`, never silent no-ops.
* `Priority` is an **intent**, not a guarantee. The mapping to OS values is platform-defined and documented per target.
* `Realtime` typically requires elevated privileges and fails with `OsError.PermissionDenied` otherwise.
* Affinity and naming are unavailable on some targets; those return `OsError.Unsupported` rather than pretending to succeed.

None of this changes core `thread` semantics — ownership, the spawn-boundary rules, and panic behavior are unaffected.

---

## 10. Platform Introspection

```bestie
data class PlatformInfo {
    own osVersion: str        // e.g. "6.8.0-generic", "14.4"
    own hostname:  str
    totalMemory: uint64
}

fun platform(): own PlatformInfo ! OsError

fun cpuCount(): int        // CPUs this process may use, at least 1
fun pageSize(): int        // the unit in which memory is mapped
```

`cpuCount` respects the affinity of the process and the CPU limit of a container, so it is the right number for the size of a `WorkerPool`.

**This is only for facts unknown until run time.** OS family, architecture, word size, and endianness are **compile-time constants** — `target.os`, `target.arch`, `target.bits`, `target.endian` (`core/constants.md` §1) — and branching on them belongs in `when`, where the losing branch is erased from the binary:

```bestie
when (target.os == "linux") {
    useEpoll()
} else {
    usePoll()
}
```

Querying at run time what the compiler already knows would cost a branch, keep dead code in the binary, and invite the two facts to disagree. A runtime query is for what genuinely varies between machines running the same binary: how many CPUs this one has, how much memory, what it is called.

---

## 11. Entropy and Secure Randomness

The operating system is the **only** source of true entropy. Pseudo-random generation lives in [`bestie.lib.random`](../lib/random.md); this section provides the raw, cryptographically secure material PRNGs may be seeded from and that security-sensitive code must use directly.

```bestie
fun entropy64(): uint64 ! EntropyError
fun secureBytes(dst: slice<var byte>): void ! EntropyError
```

Rules:

* Output is **cryptographically secure** — suitable for keys, tokens, and nonces
* Each call draws fresh entropy; there is no internal cached state
* `secureBytes` fills a caller-owned view in place — no allocation, and the buffer's lifetime is the caller's
* Blocking vs non-blocking behavior is platform-defined but never silently degraded

```bestie
errors EntropyError {
    Unavailable,    // no OS entropy source accessible
    WouldBlock      // non-blocking source not yet seeded
}
```

Entropy access is fallible because the source may genuinely be unavailable — early boot, a sandbox, an exhausted handle.

| Package | Guarantee |
| ------- | --------- |
| `bestie.api.os` | True entropy, fallible, OS-backed, **secure** |
| `bestie.lib.random` | Deterministic PRNG, reproducible, fast, **not secure** |

---

## 12. Error Model

```bestie
errors OsError {
    NotFound,           // executable, variable, or path does not exist
    PermissionDenied,
    Unsupported,        // the platform does not offer this operation
    Interrupted,        // interrupt() was called on the waiting thread
    Cancelled,          // the waiting fiber was cancelled
    ResourceExhausted,  // out of processes, descriptors, or memory
    InvalidArgument,
    NoPipe,             // a pipe stream was requested that was not configured
    ChildFailed,        // a spawned process exited non-zero or was signaled
    OutputTooLarge,     // capture: more than the limit
    Timeout
}
```

Rules:

* No exceptions, no implicit retries.
* An operation a platform does not support returns `Unsupported`. It never succeeds silently and never approximates.
* Errors from lower layers keep their own sets: pipe reads fail with `ReadError`, entropy with `EntropyError`. They compose per `core/exceptions.md` §3.1.

---

## 13. Relationship to Other Layers

| Concern | Package |
| ------- | ------- |
| Process pipe streams | `bestie.api.io` |
| Pipes, local sockets, shared memory, semaphores | `bestie.api.ipc` |
| Paths | `bestie.api.fs` |
| `Instant` and `Duration` | `bestie.lib.datetime` |
| Fibers that wait for signals and children, atomics for handlers | `bestie.lib.concurrency` |
| Compile-time platform facts | core `target.*` (`core/constants.md`) |
| Seeded PRNGs | `bestie.lib.random` |

---

## 14. Stability and Evolution

`bestie.api.os` is the layer **most expected to change**, because operating systems do. Platform-specific additions live under `bestie.api.os.linux`, `bestie.api.os.windows`, and so on, and may not alter the semantics defined here.

---

## 15. Summary

`bestie.api.os` gives a program deterministic access to the system underneath it:

* **Every call is fallible and says so.** Nothing silently no-ops when a platform cannot comply.
* **Process pipes are streams.** A subprocess's output is a `Reader`, so every stream tool reads it with no process-specific code.
* **`ExitStatus` keeps exit and signal distinct**, instead of the `128 + signal` convention that makes a genuine code of `137` ambiguous.
* **Signals are waited for** in ordinary code, so stopping a server cleanly needs no global flag. A handler exists for programs that never wait.
* **A child is waited for or detached.** Forgetting it does not compile.
* **Runtime introspection is only for what varies at run time.** OS, architecture, and endianness are compile-time `target.*` constants resolved by `when`, not runtime queries.
* **Time comes from `bestie.lib.datetime`**, and intervals are always measured with `monotonic()`.
