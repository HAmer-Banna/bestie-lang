# Example: Stream Operators

> **An example, not part of Bestie.** It shows how to build this with public features; see the [index](../README.md).

`Stream<T, E>` in `bestie.lib.concurrency` (`lib/concurrency.md` §10) has a small set of operators. Libraries such as Reactor and RxJava have dozens more, for timing and for retry. Each one makes a choice that suits some programs only, so Bestie leaves them out. This page writes four of them.

## 1. A New Source: `Ticker`

A stream is any type whose iterator has `next()`. This one waits, then counts:

```bestie
value class Ticker impl Stream<int, never> {
    period: Duration

    fun iterator(): StreamIterator<int, never> = TickerIterator.new(period: this.period, count: 0)
}

value class TickerIterator impl StreamIterator<int, never> {
    period: Duration
    var count: int

    fun next(): int ? {                    // T ? ! never is T ?
        sleep(this.period) catch |e| { return }      // cancelled: the stream ends
        this.count += 1
        return this.count
    }
}

for (n in Ticker.new(period: Duration.new(1 as Seconds)).take(5)) { println(n.toStr()) }
```

Every built-in operator works on it at once, because they are extension functions on the protocol.

## 2. A New Operator: `changes`

`changes()` drops a value that is equal to the one before it. An operator is a `value class` that holds its source, and an extension function that creates it:

```bestie
value class Changes<S impl Stream<T, E>, T impl Equable, E> impl Stream<T, E> {
    source: S

    fun iterator(): StreamIterator<T, E> =
        ChangesIterator.new(source: this.source.iterator(), last: absent)
}

value class ChangesIterator<I impl StreamIterator<T, E>, T impl Equable, E> impl StreamIterator<T, E> {
    var source: I
    var last: T ?

    fun next(): T ? ! E {
        while (true) {
            val v = try this.source.next() ?: return       // the end
            if (val previous = this.last) {
                if (previous == v) { continue }
            }
            this.last = v
            return v
        }
    }
}

fun <S impl Stream<T, E>, T impl Equable, E> S.changes(): Changes<S, T, E> = Changes.new(source: this)
```

It allocates nothing and starts no fiber, so `readings.changes().map(f)` still compiles to one loop.

## 3. Time and Values Together: Sampling

A screen does not need every price, only the latest one ten times a second. Two things happen here independently, prices and time, so `merge` them and handle both in one loop:

```bestie
enum Event<T> {
    Value(T),
    Tick
}

fun showPrices(prices: ptr<Broadcast<Quote>>) {
    val own sub = prices.val.subscribe()
    defer sub.close()

    val ticker = Ticker.new(period: Duration.new(100 as Millis))
    val own events = merge(
        sub.asStream().map(q => Event<Quote>.Value(q)),
        ticker.map(n => Event<Quote>.Tick),
        capacity: 16
    )
    defer events.close()                   // runs first: the fibers stop before `sub` closes

    var latest: Quote ? = absent
    for (e in events.asStream()) {
        switch (e) {
            case Event.Value(val q) => latest = q
            case Event.Tick => {
                if (val q = latest) { ui.show(q) }
                latest = absent
            }
        }
    }
}
```

The ticker never ends, so neither does this loop: it runs until its fiber is cancelled, or until you add a `break`.

`debounce` (wait for a quiet period) and `window` (group values by time) are the same loop with a different reaction to `Tick`.

## 4. Retry

A stream that failed is finished, so a retry must **open a new one**. Take a function that opens it:

```bestie
fun <S impl Stream<T, E>, T, E, F impl fn(T) -> void> forEach(source: S, each: F): void ! E {
    try for (x in source) { each(x) }
}

fun <S impl Stream<T, E>, T, E, O impl fn() -> S, F impl fn(T) -> void> forEachWithRetry(
    open: O, attempts: int, pause: Duration, each: F
): void ! E {
    var left = attempts
    while (true) {
        forEach(open(), each) catch |e| {
            left -= 1
            if (left <= 0) { return e }
            sleep(pause) catch |c| { return e }      // cancelled: give up with the last error
            continue
        }
        return
    }
}
```

The policy is ten lines that you can read and change: count attempts, wait longer each time, or give up at once on some errors. Note that a new stream may repeat values the first one already gave.
