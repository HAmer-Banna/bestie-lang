# Example: Web Framework (`example.web`)

> **An example, not part of Bestie.** It shows how to build this with public features; see the [index](../README.md).

An HTTP framework with annotation-driven routing, built on `bestie.api.http` and core metaprogramming.

```toml
[dependencies]
"example/web" = "1.0"
```

```bestie
import example.web
```

## Purpose

`web` shows that Bestie is a first-class language for backend servers. It is **not** a Spring or Django competitor. It is a small, complete web layer: routing, parameter binding, JSON, middleware, errors, static files, and server-sent events.

It is a **reference for framework authors**. Everything `web` does is done with public mechanisms — compile-time reflection and processors (`core/metaprogramming.md`) over `bestie.api.http`. Your framework has exactly the same power; nothing here is privileged.

Rules it follows (`vision.md` §2):

* Routing and binding are generated at compile time. There is no runtime scanning and no reflection.
* A request costs what a hand-written `bestie.api.http` loop with a table of handlers costs, plus the work your handler does.
* Where concurrency happens is stated: one fiber per connection, and one per request on HTTP/2 (§6).

## Layering

| Depends on | For |
| ---------- | --- |
| `core` | Metaprogramming, ownership, `T ?`, `T ! E` |
| `bestie.lib.format` | JSON encoding and decoding of bodies |
| `bestie.lib.concurrency` | Fibers |
| `bestie.api.http` | The server, requests, responses |
| `bestie.api.fs` | Static files (only when used) |

## 1. A Controller

```bestie
import example.web

data class UserDto {
    id: int
    own email: str
}

data class CreateUser {
    own email: str
}

@Controller("/users")
class UserController {
    val ref service: UserService

    @Get("/{id}")
    fun get(@Path id: int): own UserDto ? {
        return service.find(id)                 // absent → 404
    }

    @Get("/")
    fun list(@Query page: int ?): own List<own UserDto> {
        return service.page(page ?: 1)
    }

    @Post("/")
    @Roles("admin")
    fun create(@Body req: ptr<const CreateUser>): own UserDto ! UserError {
        return try service.create(req.val.email)
    }
}

const ADDRESS = SocketAddress.parse("0.0.0.0:8080")     // a mistake here is a compile-time error

fun main() {
    val own service = UserService.new(db: openDb())
    defer service.freeDeep()
    val own users = UserController.new(service: service.address())
    defer users.freeDeep()

    val own app = App.new()
    defer app.freeDeep()                    // runs first: `app` refers to `users`
    app.use(RequestLog.new())
    app.onError((e: UserError) => Response.status(409, e.toStr()))
    app.mount(users.address())

    app.listen(ADDRESS) catch |e| panic(e.toStr())
}
```

Dependencies are plain `ref` fields filled by the memberwise `init` (`core/oop.md` §11.4). Wiring happens in `main`, where you can read it, and so does cleanup: `app.listen` returns when the server is told to stop, and the `defer`s free everything in reverse order. A processor can generate that wiring ([Dependency injection](dependency-injection.md)); `web` does not need one.

## 2. Annotations

All are declared annotations with processors in `example.web` (`core/annotations.md`).

| Annotation | Target | Effect |
| ---------- | ------ | ------ |
| `@Controller(prefix: str)` | class | Groups the class's routes under `prefix` |
| `@Get(path)` `@Post(path)` `@Put(path)` `@Patch(path)` `@Delete(path)` | method | Declares a route |
| `@Path` | parameter | Binds the path segment `{name}` with the parameter's name |
| `@Query` | parameter | Binds the query value with the parameter's name. `T ?` makes it optional |
| `@Header(name: str)` | parameter | Binds a request header. `T ?` makes it optional |
| `@Body` | parameter | Decodes the body as JSON. The parameter is a `ptr<const T>`: the generated code owns the value and frees it after the call. Write `own T` to keep it |
| `@Auth` | class or method | The route requires an authenticated principal |
| `@Roles(roles: str...)` | class or method | The route requires one of the roles |

A parameter of type `ptr<Request>` receives the request itself, and one of type `ptr<Context>` the per-request context.

**Checked at compile time**, at the user's annotation:

* A `{name}` in the path with no matching `@Path` parameter, or the reverse
* A parameter with no binding annotation and no recognised type
* A `@Path`, `@Query`, or `@Header` parameter whose type cannot be parsed from text (it must be a primitive, `str`, a newtype of one, or have `fromStr`)
* A `@Body` or return type with no JSON codec (`lib/format.md` §11.2)
* Two routes with the same method and path in one module

## 3. Return Types

| Handler returns | Response |
| --------------- | -------- |
| A serializable `T` | `200` with a JSON body. A value that owns something is freed once it is written |
| `T ?` | `200` with `T`, or `404` when absent |
| `T ! E` | `200` with `T`, or the response `app.onError` maps `E` to; `500` if no mapping is registered |
| `own Response` | Exactly that response |
| `void` | `204 No Content` |

Absence and errors are the language's own (`core/absence.md`, `core/exceptions.md`), so a handler never builds a 404 by hand.

## 4. What Is Generated

`@Controller` has an aggregate processor (`core/metaprogramming.md` §3.2). It runs once for each module and sees all its controllers together, which is how it finds two routes with the same path. For each controller it emits one dispatch function per route and an `App.mount` overload. `bestie expand UserController` shows it:

```bestie
// @generated by example.web for UserController

fun App.mount(c: ptr<UserController>) {
    this.route(HttpMethod.Get,  "/users/{id}", RouteInfo.new(auth: false, roles: {}), c, UserController_get)
    this.route(HttpMethod.Get,  "/users/",     RouteInfo.new(auth: false, roles: {}), c, UserController_list)
    this.route(HttpMethod.Post, "/users/",     RouteInfo.new(auth: false, roles: {"admin"}), c, UserController_create)
}

fun UserController_get(c: ptr<UserController>, req: ptr<Request>): own Response {
    val id = req.val.pathParam(0).toInt() catch |e| return Response.badRequest("id")
    val dto = c.val.get(id) ?: return Response.notFound()
    defer dto.freeDeep()
    return Response.json(dto.address())
}
```

**What happens when.** The paths, the parameter binding, and the metadata of every route are settled at compile time. Which controllers exist is decided by the calls to `app.mount`, so the router is filled when the program starts:

* `route` keeps the controller's address and the dispatch function together in a `Closure` (`lib/functional.md`), so that controllers of different types fit in one table. That is one small allocation per route, at the start.
* For each request, the lookup compares path segments and allocates nothing. The dispatch function is then reached through **one indirect call**. From there on, every call is direct: the binding, the handler, and the JSON encoder for `UserDto`, which comes from Tier 1 reflection.

## 5. Middleware

```bestie
abstract class Middleware {
    abstract fun handle(req: ptr<Request>, route: ptr<const RouteInfo>, next: Next): own Response
}

class RequestLog ext Middleware {
    override fun handle(req: ptr<Request>, route: ptr<const RouteInfo>, next: Next): own Response {
        val start = monotonic()
        val own res = next.call(req)
        log("${req.val.method} ${req.val.path} ${res.status} ${monotonic() - start}")
        return move res
    }
}
```

* `app.use` takes ownership and keeps the middleware in one list. The list holds different types, so `Middleware` is an abstract class (`core/memory.md` §10.1.4).
* Middleware runs in the order it is registered with `app.use`, around every route.
* `RouteInfo` carries the route's constant metadata — `auth` and `roles` from `@Auth` and `@Roles` — so an authorization middleware reads policy without any lookup.
* `web` ships `Cors`, `RequestLog`, `Compress`, and `BearerAuth`. Anything else is a class that extends `Middleware`.

## 6. Execution Model

`app.listen` runs the loop of `bestie.api.http` §8.1:

1. Accept a connection and move it into a **new fiber** (`lib/concurrency.md`). A client that misbehaves ends only its own connection.
2. In that fiber, take each request from the connection. On HTTP/2, each request gets a fiber of its own.
3. Run the middleware chain, then the matched handler.
4. Respond, consuming the request.

Controllers are shared by every request, through the `ptr` given to `app.mount`. A controller's mutable state is therefore shared between fibers and must use `bestie.lib.concurrency` types (atomics, locks, channels). The controller must outlive `app.listen`, which it does when both are owned by `main`.

`AppOptions` sets the connection limit, the `HttpLimits` of `bestie.api.http` (§8.4), timeouts, and graceful shutdown on `SIGTERM`, for which it waits with `signals` (`api/os.md` §7.2). It can also shut down a `example/schedule` scheduler (`schedule.md` §6).

## 7. Without Annotations

For a small service, routes can be registered with lambdas:

```bestie
const VERSION = "1.4.0"
const LOCAL   = SocketAddress.parse("127.0.0.1:8080")

val own app = App.new()
defer app.freeDeep()
app.get("/health",  req => Response.text("ok"))
app.get("/version", req => Response.text(VERSION))
app.listen(LOCAL) catch |e| panic(e.toStr())
```

Both styles share the router, middleware, and execution model.

## 8. Also Included

* **Static files** — `app.static("/assets", Path.new("public"))`, with `ETag` and range requests.
* **Server-sent events** — a handler may return `own SseStream`; each `send` writes one event, and `SseStream.new(move sub, q => json.serialize(q.address()))` sends every value of a `Broadcast` subscription (`lib/concurrency.md` §10.5). When the client disconnects, the response closes the subscription.
* **Testing** — `TestClient` sends requests to an `App` in-process without a socket, for use with `bestie.lib.test`.

Server-rendered HTML templates are left out.

## 9. Non-Goals

* No runtime annotation scanning, reflection, or classpath discovery
* No built-in DI container — wiring is code in `main`, or a third-party package
* No aspect weaving — cross-cutting behaviour is middleware ([Cross-cutting behaviour](cross-cutting.md))
* No hidden global state; no implicit thread-per-request
