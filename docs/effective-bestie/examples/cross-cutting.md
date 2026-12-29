# Example: Cross-Cutting Behaviour

> **An example, not part of Bestie.** It shows how to build this with public features; see the [index](../README.md).

Logging, timing, and access checks touch many functions. Aspect-oriented frameworks add them by changing those functions behind the reader's back. Bestie does not allow that: a processor may add declarations but never change one (`core/metaprogramming.md` §3.3), so a function does what its source says.

Three ordinary techniques cover the same needs.

## 1. Wrap a Call

For a few places, use a function that takes the work as a callable:

```bestie
fun <R, F impl fn() -> R> timed(name: str, metrics: ptr<Metrics>, f: F): R {
    val start = monotonic()
    defer metrics.val.record(name, monotonic() - start)
    return f()
}

val total = timed("orders.total", metrics.address(), [id]() => orderTotal(id))
```

The callable is inlined, so this costs the two clock reads and the `record` call. `R` may be `void`, so it also wraps work that returns nothing (`core/types.md` §8.5).

## 2. Wrap an Object

When every method of a type needs the behaviour, write a second implementation of its abstract class that calls the first:

```bestie
class TimedUserRepository ext UserRepository {
    val ref inner:   UserRepository
    val ref metrics: Metrics

    override fun find(id: int): own User ? {
        val start = monotonic()
        defer metrics.record("users.find", monotonic() - start)
        return inner.find(id)
    }
}

val own sql   = SqlUserRepository.new(db: db.address())
val own users = TimedUserRepository.new(inner: sql.address(), metrics: metrics.address())
val own app   = UserService.new(users: users.address(), mailer: mailer.address())
```

Each object is freed by a `defer` in `main`, as in [Dependency injection](dependency-injection.md) §1. `UserService` does not change, and `main` shows that the repository is timed. This works because `UserRepository` is an abstract class; behaviour in free functions could not be wrapped this way ([Functions and classes](../functions-and-classes.md)).

For an abstract class with many methods, a processor can generate the wrapper class. It is a **new** type, so using it is still a visible choice in `main`.

## 3. Wrap a Request

A server has one place that every request goes through. Put the behaviour there, as middleware ([Web framework](web.md) §5):

```bestie
class RequireRole ext Middleware {
    override fun handle(req: ptr<Request>, route: ptr<const RouteInfo>, next: Next): own Response {
        if (not allowed(req, route.val.roles)) { return Response.status(403, "forbidden") }
        return next.call(req)
    }
}
```

The route's roles come from its annotations as constant data. The annotation says **what** is required; the middleware, registered in `main`, is what enforces it.

## Choosing

| The behaviour applies to | Use |
| ------------------------ | --- |
| A few calls | A wrapping function |
| Every method of one type | A wrapping object |
| Every request, job, or message | Middleware at the entry point |
