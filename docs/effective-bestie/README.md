# Effective Bestie

How to use Bestie **well**. The specification under [`docs/spec`](../spec) says what the language does; these pages say which of the possible ways to choose, and why.

They are advice, not rules. Where a page and the specification disagree, the specification is right and the page is a bug.

## Guides

| Page | Question it answers |
| ---- | ------------------- |
| [Passing and owning](passing-and-owning.md) | Copy, point, or give away? Who frees this object? **Start here** |
| [Functions and classes](functions-and-classes.md) | Should this be a function, a method, a protocol, or a class? Which kind of class? |
| [Errors and cleanup](errors-and-cleanup.md) | Absent, an error, or a panic? When `defer`, and when `errdefer`? |
| [Text](text.md) | When `str`, and when `own str`? How do I build text without wasting memory? |
| [Concurrency](concurrency.md) | Fiber, thread, task group, channel, or lock? How do I share data, and how do I stop? |
| [Fast by default](fast-by-default.md) | What costs time and memory in Bestie, and which tool do I reach for first? |

## Examples

Larger designs, worked out in full. **None of them is part of Bestie**: they are packages that anyone could write with public features only, and they use the made-up owner `example/`. Read them to see how the pieces fit, copy what is useful, or build your own.

| Page | What it shows |
| ---- | ------------- |
| [Web framework](examples/web.md) | Annotation-driven routing with everything but the lookup done at compile time; middleware; one fiber per connection |
| [Dependency injection](examples/dependency-injection.md) | Wiring by hand, and a generated container with no run-time lookup |
| [Cross-cutting behaviour](examples/cross-cutting.md) | Logging, timing, and access checks without aspects or proxies |
| [Row mapping](examples/row-mapping.md) | The useful part of an ORM: typed rows, visible SQL |
| [Job scheduler](examples/schedule.md) | Cron expressions checked at compile time; testing code that depends on the clock |
| [Stream operators](examples/stream-operators.md) | Extending a library type: a ticker, batches, sampling, and retry for `Stream` |
