# Concurrency

Bestie has several tools for doing more than one thing at a time, and each is for one kind of work. Nothing starts in the background unless you start it. This page helps you choose; the rules are in `core/concurrency.md` and `lib/concurrency.md`.

## Waiting or Computing?

This question decides almost everything:

* **Waiting** for a network, a disk, a database, or a timer needs no extra CPU. Many fibers share one thread, and take turns while the others wait.
* **Computing** needs more CPU cores, so it needs more threads.

| The work | Use |
| -------- | --- |
| Several requests or queries, and I need all the results | `taskGroup` |
| One client or one connection, for as long as it lasts | `Fiber` |
| A large computation that can be split | `WorkerPool` |
| One long job beside everything else | `thread` |
| Values that keep arriving | `Stream`, with `for` |

A `taskGroup` does not make a computation faster, because its tasks run on one thread. A `WorkerPool` does not help with waiting, because a waiting worker keeps a core idle.

**Begin without any of them.** A loop that is fast enough is easier to read, to test, and to stop.

## Wait for Several Things: `taskGroup`

```bestie
fun loadPage(id: int): Page ! FetchError {
    return try taskGroup<FetchError>([id](g) => {
        val user  = g.val.spawn([id]() => fetchUser(id))
        val posts = g.val.spawn([id]() => fetchPosts(id))
        return Page.new(user: try user.await(), posts: try posts.await())
    })
}
```

Prefer it to starting fibers by hand. It returns only when every task has ended, so no task is forgotten. When one fails, the others are cancelled, and the caller gets the first error.

**For many items, start a few tasks that share the work.** One task for each of ten thousand items means ten thousand connections at once:

```bestie
fun refreshAll(ids: ptr<Channel<int>>): void ! FetchError {
    try taskGroup<FetchError>([ids](g) => {
        for (i in 0..8) {
            g.val.spawn([ids]() => refreshUntilEmpty(ids))
        }
    })
}

fun refreshUntilEmpty(ids: ptr<Channel<int>>): void ! FetchError {
    for (id in ids.val.asStream()) { try refresh(id) }
}
```

## One Fiber for Each Client

```bestie
while (true) {
    val own sock = try listener.val.accept()
    Fiber.new([move sock]() => {
        serveClient(move sock) catch |e| { logFailure(e) }
    }).detach()
}
```

* **`detach` a fiber that owns everything it uses**, like this one. **`join` a fiber that uses something of yours**, so that it cannot outlive it. Doing neither is a compile-time error.
* **Handle the error inside.** One bad client must not end the loop.
* **Do not compute for long in a fiber.** Fibers take turns only when they wait, so a second of computing stops every other client of that thread for a second. Give such work to a `thread` and wait for its answer on a `Channel`. In a long loop that must stay where it is, call `yieldNow()` now and then.

**To use every core**, let one thread accept, and hand the connections to several threads that each run their own fibers:

```bestie
fun worker(socks: ptr<Channel<own TcpSocket>>) {
    while (true) {
        val own sock = socks.val.receive() catch |e| { return }     // closed: no more clients
        Fiber.new([move sock]() => {
            serveClient(move sock) catch |e| { logFailure(e) }
        }).detach()
    }
}
```

## Split a Computation: `WorkerPool`

```bestie
val own pool = WorkerPool.new(workers: cpuCount() - 1)      // this thread works too
defer pool.free()

pool.parallelFor(xs: output, grain: 4096, body: [input](start, chunk) => {
    for (i in 0..chunk.length) { chunk[i] = shade(input[start + i]) }
})
```

* Create one pool when the program starts, and pass it by address.
* Each worker writes only to its own `chunk`. To combine results, use `join`, which returns both halves (`lib/concurrency.md` §9).
* Pieces should hold thousands of elements. Handing over a small piece costs more than computing it.

## Share as Little as Possible

Most concurrency bugs are two threads that change one thing. Go down this list, and stop at the first line that works:

1. **Give it away.** `[move x]` makes the other side the only owner, and the compiler checks it.
2. **Copy it**, when it is small: `[x]`.
3. **Share what never changes.** An `immutable class` or a frozen collection can be read by any number of threads without a lock:

```bestie
val own prices = loadPrices()
val own table = prices.freeze()                       // nobody can change it any more
defer table.freeDeep()

val own t = thread.new([p = table.address()]() => report(p))
defer t.join()                                        // runs first: then `table` may go
```

4. **Send messages.** One thread owns the data, and the others ask it through a `Channel`.
5. **Use an `Atomic<T>`** for a single counter or flag.
6. **Use a `Lock`** when several values must change together.

The compiler stops you from sharing an owner by accident. It does **not** check what you do through a `ptr<T>` that two threads hold. That is why the list starts elsewhere.

### When You Need a Lock

Put the lock and what it protects into one class, and let nobody reach the data without it:

```bestie
class Stats {
    private val own lock: Lock = Lock.new()
    private var count: int = 0
    private var total: int = 0

    fun add(amount: int) {
        this.lock.acquire()
        defer this.lock.release()
        this.count += 1
        this.total += amount
    }

    fun average(): float64 {
        this.lock.acquire()
        defer this.lock.release()
        return if (this.count == 0) 0.0 else (this.total as float64) / (this.count as float64)
    }
}
```

* Write the `defer` in the line after `acquire()`.
* Do not wait for a network or a disk while you hold it. Everyone else then waits as well.
* If you need two locks, always take them in the same order. Two threads that take them in opposite orders wait forever.

### Fibers of One Thread

They never run at the same time, so a plain counter is safe between them. **But anything can change while you wait:**

```bestie
if (not cache.val.containsKey(id)) {
    val own user = try fetchUser(id)        // waits: another fiber may add the same key now
    cache.val.put(id, move user)
}
```

Look again after a wait, if it matters what you saw before it.

## Choose a Size for Every Queue

A `Channel` always has a capacity, and the number is a decision. When the reader is slow, a full channel makes the sender wait, and that is what you want: the pressure reaches the source, instead of filling the memory.

* `0`: the sender waits until somebody takes the value.
* A small number, such as 16 or 64: evens out short bursts. This is right for most programs.
* A large number: hides a reader that is too slow, until it is full as well.

If the sender must never wait, use `trySend` and decide what happens to the value: drop it, count it, or answer "busy".

## Stopping

`f.cancel()` does not kill a fiber. Its current wait fails with `Cancelled`, and so does every later one. With `try` everywhere, the fiber then leaves and its `defer`s clean up, without any code of yours.

**The one way to break this is a loop that swallows every error:**

```bestie
while (true) {
    val m = ch.val.receive() catch |e| { continue }        // ❌ after cancel(), this loop never ends
    handle(m)
}
```

Leave the loop with `return` or `break` when the channel fails. Retry only the errors you know.

Code that only computes never waits, so let it ask `cancelled()` from time to time.

**When `main` returns, the program ends**, with every detached fiber and thread. Join what must be finished. `api/os.md` §7.2 shows a server that stops cleanly.

## In Short

* Waiting: fibers, and best a `taskGroup`. Computing: a `WorkerPool`.
* Move, copy, or freeze before you think about a lock.
* Every queue has a size, and every fiber has somebody who waits for it or a reason why not.
* `try` is what makes cancelling work.
