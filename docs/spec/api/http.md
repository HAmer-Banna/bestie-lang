# bestie.api.http — HTTP API

This document defines the **Bestie Standard HTTP API (`bestie.api.http`)**.

`bestie.api.http` provides a **correct, explicit, and minimal HTTP protocol implementation** over any stream that is a `Reader` and a `Writer` (`bestie.api.io`). A TCP socket is one; a TLS connection is another.

It is **not** a web framework.

---

## 1. Scope and Non-Goals

### 1.1 What This API Provides

* The server side and the client side of one HTTP connection, for HTTP/1.1 and HTTP/2
* A single request/response model shared by both versions
* Header parsing and serialization, including HPACK compression
* Multiplexing of many requests on one HTTP/2 connection
* Bodies as ordinary `Reader`s and `Writer`s
* Limits against peers that send too much or too slowly

### 1.2 What This API Does *Not* Provide

* Routing, controllers, middleware pipelines
* Dependency injection
* Authentication frameworks
* REST or GraphQL abstractions
* Its own body abstraction — a body is a `Reader` (§6)
* Listening, connecting, and name resolution — `bestie.api.network` does that
* Connection pools, retries, and redirects
* Trailers and server push
* TLS and HTTP/3 — see §10

These belong in packages built on top of it.

---

## 2. Design Principles

1. **Protocol correctness first** — the model represents what HTTP actually allows, including repeated headers
2. **No magic defaults**
3. **Explicit request lifecycle**
4. **Streaming, not buffering**
5. **Composable, not opinionated**
6. **Reuse the layers below** — no second stream type, no second buffer type, no second address type

---

## 3. Namespacing

```text
bestie.api.http
```

---

## 4. Class Kinds and Ownership Rationale

| Type | Kind | Why |
| ---- | ---- | --- |
| `HttpVersion` | `enum` | A closed set of wire protocols. |
| `HttpMethod` | `enum` | A closed set. Extension methods are not supported; see §5.2. |
| `HttpStatus` | newtype | `uint16 in 100..=599` — a status outside that range is not a status, and the range constraint checks it once at construction (`core/lang.md` §6.2). |
| `Headers` | `class` | Owns its storage and is mutated while a message is built. |
| `HttpRequest` | `value class` | What a client wants to send: a view of text that the caller has. Building one allocates nothing. |
| `HttpResponse` | `class` | What a client received. Owns its headers and its body, which is read once. |
| `HttpServerRequest` | `class` | What a server received. Owns its headers and body, and must be answered (§8.2). |
| `BodyReader` · `BodyWriter` | `class` | One body being received, or being sent. |
| `HttpServerConnection` · `HttpClientConnection` | `class` | Owns the stream and the state of the protocol on it. |
| `HttpLimits` | `value class` | Plain numbers. |

**Why the received request and the request to send are two types.** They have opposite duties. A received request is a client that waits, so the type insists on an answer. A request to send is a description, which may be sent again after a failure.

---

## 5. Messages

### 5.1 `HttpVersion`

```bestie
enum HttpVersion { Http10, Http11, Http2 }
```

The version determines **wire encoding and connection behavior only**. The types below are the same for all of them. `Http10` occurs only in messages that a peer sent; this API itself speaks 1.1 and 2.

### 5.2 `HttpMethod`

```bestie
enum HttpMethod {
    Get, Post, Put, Delete, Patch, Options, Head, Trace, Connect
}
```

The set is closed. HTTP permits arbitrary method tokens, but a closed enum makes `switch` exhaustive and keeps a server from dispatching on a method it has never seen. A request with any other method is answered with `501 Not Implemented` by the connection, and your code does not see it.

### 5.3 `HttpStatus`

```bestie
type HttpStatus as uint16 in 100..=599
```

A range-constrained newtype (`core/lang.md` §6.2): checked once where a status is constructed, then trusted everywhere. Common values are `const`s in the package namespace:

```bestie
const OK          : HttpStatus = 200 as HttpStatus
const NOT_FOUND   : HttpStatus = 404 as HttpStatus
const SERVER_ERROR: HttpStatus = 500 as HttpStatus
```

### 5.4 The Messages

```bestie
value class HttpRequest {                     // a client sends it
    method:    HttpMethod
    scheme:    str = "https"
    authority: str                            // "example.com" or "example.com:8080"
    path:      str                            // "/search?q=tea"
    headers:   ptr<const Headers> ? = absent
}

class HttpResponse {                          // a client receives it
    val version: HttpVersion
    val status:  HttpStatus
    val own headers: Headers
    fun body(): ptr<BodyReader> ?             // absent when the message has no body
}

class HttpServerRequest {                     // a server receives it
    val version: HttpVersion
    val method:  HttpMethod
    val own authority: str ?                  // an HTTP/1.0 client may leave it out
    val own path: str
    val own headers: Headers
    fun body(): ptr<BodyReader> ?
    // the ways to answer it: §8.2
}
```

* `path` is the target as it was sent, with the query and with percent-encoding. Splitting and decoding it is the work of a router.
* **What the protocol itself needs is not a header here.** The connection writes `Host`, `Content-Length`, `Transfer-Encoding`, `Connection`, and the HTTP/2 pseudo-headers from the fields and arguments, so a message cannot contradict itself. In received headers all but `Host` can be read; `Host` is `authority`.

---

## 6. Bodies Are Streams

There is **no `HttpBody` protocol**. It would be `Reader` under another name. A received body is a `BodyReader`, which is a `Reader`, so every tool that already works on streams — `copy`, `BufferedReader`, `TextReader` — works on it with no adapter:

```bestie
class BodyReader impl Reader {
    val length: int64 ?                                              // absent when the peer did not say
    fun read(dst: slice<var byte>): int ! ReadError
    fun readText(limit: int): own str ! (HttpError | ReadError)      // UTF-8
    fun readBytes(limit: int): own List<byte> ! (HttpError | ReadError)
}
```

```bestie
// Stream a response body straight to a file. No HTTP-specific code.
fun save(resp: ptr<HttpResponse>, out: ptr<File>): int ! IoError {
    val body = resp.val.body() ?: return 0
    return try copy(body, out)
}
```

* **The message owns its body.** `body()` gives the address of it, which is valid as long as the message, and the body is released with the message.
* `body()` is absent when a message genuinely has none, such as a `GET` request or a `204 No Content` response.
* `readText` and `readBytes` hold the whole body in memory, so they ask for a `limit`. A longer body is `HttpError.BodyTooLarge`, found out before it is stored when the peer gave the length. There is no version without a limit, because the size is the peer's choice.
* A body that ends too early is `ReadError.Reset`, never a shorter body.

**Backpressure** surfaces the same way it does on any stream: a `read` waits, and data that nobody reads makes the peer wait.

---

## 7. Headers

```bestie
class Headers {
    fun get(name: str): str ?                              // first value for the field
    fun getAll(name: str): HeaderValues                    // every value, in wire order
    fun contains(name: str): bool
    fun iterator(): HeaderIterator                         // every field as (name, value): (str, str)

    fun set(name: str, value: str): void ! HttpError       // replaces all existing values
    fun add(name: str, value: str): void ! HttpError       // appends another value
    fun remove(name: str): void
}

value class HeaderValues impl Sequence<str>
```

```bestie
val own headers = Headers.new()
defer headers.freeDeep()
try headers.set("cache-control", "no-store")

for (cookie in req.val.headers.getAll("cookie")) { parseCookies(cookie) }
```

**Headers are not a `Map<own str, own str>`.** HTTP permits a field to appear more than once — `Set-Cookie` routinely does, and `Accept-Encoding` and `Via` may — so a map keyed by name silently discards data. This API's first principle is protocol correctness, and a model that cannot represent a valid message fails it.

Rules:

* **`set` and `add` check what they are given.** A name that is not a valid field name, a value with a line break or a NUL byte, and a field that the connection writes itself (§5.4) are `HttpError.InvalidHeader`. User input placed in a header can therefore never add a second header or a second response.
* Field names are matched **case-insensitively** (`Content-Type` and `content-type` are one field) and preserved in the case they were written for HTTP/1.1 serialization. HTTP/2 lower-cases them on the wire, as it requires.
* `get` returns the first value; `getAll` walks all of them. A caller that treats a possibly-repeated field as single is making that choice visibly.
* `set` replaces; `add` appends. There is no method that "sets or appends depending on the field", because that would require this API to know which fields repeat.
* The text that `get`, `getAll`, and the iterator give is a view of what `Headers` holds. `set` and `add` copy the text they are given.
* Values are not parsed. `Content-Type` is a `str`, not a structured media type — parsing belongs above this layer.

---

## 8. Connections

**One object is one connection.** You accept or open the stream yourself and hand it over. HTTP then happens on that stream, and nowhere else:

```bestie
fun <S impl Reader, Writer> serverConnection(
    own stream: S,
    version: HttpVersion = HttpVersion.Http11,
    limits: HttpLimits = HttpLimits.new()
): own HttpServerConnection

fun <S impl Reader, Writer> clientConnection(
    own stream: S,
    version: HttpVersion = HttpVersion.Http11,
    limits: HttpLimits = HttpLimits.new()
): own HttpClientConnection
```

* The stream may be a `TcpSocket`, a `LocalSocket` (`ipc.md` §7), a TLS connection from a package, or a stream of your own for tests.
* **What it costs.** The connection types do not name `S`, so that a handler does not have to be generic. The connection therefore holds the stream behind one pointer: one allocation for the connection with its buffers, and one indirect call each time a buffer is read from or written to the stream.
* A connection and everything that comes from it stay on one thread. Its requests may be handled in different fibers of that thread.
* There is no hidden fiber. Whichever call is waiting reads from the stream, and hands on what belongs to another request.

### 8.1 `HttpServerConnection`

```bestie
class HttpServerConnection {
    fun next(): own HttpServerRequest ? ! HttpError     // absent when the client is done
    fun finish(): void                                  // take no more requests; those that have begun are completed
    fun close(own this): void
}
```

The connection has a `next()`, so `try for` walks its requests (`core/lang.md` §13). A complete server is this:

```bestie
import bestie.lib.concurrency.Fiber

fun serve(listener: ptr<TcpListener>): void ! NetError {
    while (true) {
        val own sock = try listener.val.accept()          // which errors to survive: network.md §10
        Fiber.new([move sock]() => {
            serveClient(move sock) catch |e| { logFailure(e) }
        }).detach()
    }
}

fun serveClient(own sock: TcpSocket): void ! HttpError {
    val own conn = serverConnection(move sock)
    defer conn.close()

    try for (req in conn) {
        try handle(move req)
    }
}
```

**A bad client harms only itself.** Each client has its own connection object and its own fiber, so a malformed request or a slow sender ends or delays that connection and no other.

* **`next()` never yields half a request.** It returns when the headers are complete and valid. When they are not, there is nothing that you could answer, so the connection sends the `400`, `431`, or `408` itself, and `next()` returns the error. The connection is then finished.
* A request whose length is stated in two different ways is malformed. This closes the door to request smuggling.
* On HTTP/1.1, `next()` waits until the previous request has been answered. On HTTP/2 it returns the next request at once, so several can be in work. To handle them at the same time, give each its own fiber; the same code then works for both versions:

```bestie
try for (req in conn) {
    Fiber.new([move req]() => { handle(move req) catch |e| { logFailure(e) } }).detach()
}
```

* `close()` waits until every request that was taken from the connection has been answered, because a request points to its connection.

### 8.2 Answering

A request is answered by one of its **consuming methods** (`core/oop.md` §9.1.1):

```bestie
class HttpServerRequest {
    // ... fields as in 5.4 ...

    // the whole body is at hand
    fun respond(own this, status: HttpStatus, headers: ptr<const Headers>, body: slice<byte>): void ! HttpError

    // the body is read from a stream until its end; `length` is sent when you know it
    fun <B impl Reader> respondFrom(own this, status: HttpStatus, headers: ptr<const Headers>,
                                    body: ptr<B>, length: int64 ?): void ! (HttpError | ReadError)

    // the body is written step by step
    fun startResponse(own this, status: HttpStatus, headers: ptr<const Headers>): own BodyWriter ! HttpError

    // HTTP/1.1 only: 101, and then the bytes of another protocol, such as WebSocket
    fun upgrade(own this, headers: ptr<const Headers>): own UpgradedStream ! HttpError

    private deinit() { }
}

class BodyWriter impl Writer {
    fun write(src: slice<byte>): int ! WriteError
    fun flush(): void ! WriteError
    fun close(own this): void ! WriteError       // the body is complete
}

class UpgradedStream impl Reader, Writer { ... } // with close(own this): void
```

```bestie
fun handle(own req: HttpServerRequest): void ! HttpError {
    val own headers = Headers.new()
    defer headers.freeDeep()

    if (req.path != "/health") {
        return try req.respond(NOT_FOUND, headers.address(), ""[..])
    }
    errdefer req.respond(SERVER_ERROR, headers.address(), ""[..]) catch |e| { }

    try headers.set("content-type", "text/plain")
    try req.respond(OK, headers.address(), "ok"[..])
}
```

* **An unanswered request does not compile.** The `deinit` is private, so `free()` and `freeDeep()` are not available, and the only ways to end a request are the methods above. This holds on every path, including the path of an error: without the `errdefer` line, the `try` on `headers.set` would be rejected.
* `respond` needs no response object, so answering from memory allocates nothing.
* For a `HEAD` request the body is not sent, but its length is, as the protocol asks.
* What the client is still sending is read and thrown away up to `HttpLimits.unreadBody` bytes. If there is more, the connection ends after the response.
* A client that asks for `100 Continue` gets it when you first read the body. If you answer without reading it, the client never sends the body.
* **A `BodyWriter` that is freed without `close()` breaks the response off**, so the client notices that the body is not complete. This is the right end when a step fails in the middle: `errdefer out.free()`, and `try out.close()` at the end.

### 8.3 `HttpClientConnection`

```bestie
class HttpClientConnection {
    fun send(req: HttpRequest): own HttpResponse ! HttpError
    fun send(req: HttpRequest, body: slice<byte>): own HttpResponse ! HttpError
    fun <B impl Reader> sendFrom(req: HttpRequest, body: ptr<B>, length: int64 ?): own HttpResponse ! (HttpError | ReadError)
    fun close(own this): void
}
```

```bestie
fun fetchStatus(address: SocketAddress, host: str): HttpStatus ! (HttpError | NetError) {
    val own sock = try connect(address)
    val own http = clientConnection(move sock)
    defer http.close()

    val req = HttpRequest.new(method: HttpMethod.Get, scheme: "http", authority: host, path: "/index.html")
    val own resp = try http.send(req)
    defer resp.freeDeep()
    return resp.status
}
```

For `https`, a TLS package turns the socket into an encrypted stream, and that stream is given to `clientConnection` instead (§10).

Rules:

* **A connection can carry many requests.** On HTTP/2 several fibers may send at the same time. On HTTP/1.1 only one request can be in work: `send` returns `HttpError.ConnectionBusy` while an earlier response has not been released.
* A response must be released before `close()`; it points to its connection. `defer` in the order above does this.
* Releasing a response whose body was not read to the end makes an HTTP/1.1 connection unusable for the next request, which then fails with `HttpError.ConnectionClosed`. On HTTP/2 only that one stream ends.
* No connection pool, no retries, no redirect following. A `301` is returned to you as a `301`.

### 8.4 `HttpLimits`

```bestie
value class HttpLimits {
    headerBytes:    int = 16 * 1024                              // all headers of one message together
    headerCount:    int = 100
    headerTimeout:  Duration = Duration.new(10 as Seconds)       // from the first byte to the end of the headers
    unreadBody:     int64 = 64 * 1024                            // see §8.2
    streams:        int = 100                                    // HTTP/2: requests in work at one time
}
```

* Every limit has a default, because a server without limits can be stopped by a single client.
* How long to wait for the next byte is a property of the stream: set `readTimeout` and `writeTimeout` on the socket (`network.md` §9). An expired one is `HttpError.Timeout`. `headerTimeout` is looked at after each read, so it takes effect together with a `readTimeout`: the first stops a client that sends one byte at a time, the second one that sends nothing.
* The number of connections is not limited here, because your loop accepts them.

---

## 9. Protocol Versions

**The version is given when the connection is created, and it never changes.** Nothing is tried and nothing falls back in the background:

* On a plain stream, both sides must know the version. HTTP/1.1 is the default. HTTP/2 also works on a plain stream when both sides expect it, as is usual between a proxy and a server.
* On a TLS connection, client and server agree on it during the handshake (**ALPN**, with the names `http/1.1` and `h2`). The TLS package tells you the result, and you pass it on as `version`.

If the peer does not speak the given version, the first call fails with `HttpError.UnsupportedVersion` or `HttpError.MalformedMessage`.

### 9.1 HTTP/2

HTTP/2 carries many requests on one connection at the same time, in binary frames and with compressed headers (HPACK).

* Each request is one stream of the connection. Its body arrives in `DATA` frames, and you see only a `Reader`.
* The flow control of the protocol is connected to your reading: the window of a body opens when you have read from it.
* Server push is **not** offered — it is deprecated and adds implicit behavior this API rejects.
* A peer that opens and resets streams quickly, or sends a stream of control frames, ends its connection with `HttpError.ProtocolAbuse`.
* One lost TCP packet delays all requests of the connection. That is a property of HTTP/2 over TCP.

---

## 10. TLS and HTTP/3

**TLS is a separate package** (`vision.md` E2). It takes a stream and gives back a stream, so it fits between the two layers without either of them knowing it:

```bestie
// `tls` stands for a package; its names are only an example
val own secure = try tls.accept(move sock, tlsConfig.address())
val version = if (secure.agreedProtocol() == "h2") HttpVersion.Http2 else HttpVersion.Http11
val own conn = serverConnection(move secure, version)
```

**HTTP/3 is not part of this API.** It does not run on a stream of bytes but on QUIC, which has many streams and its own encryption, and Bestie has no QUIC package yet. One can offer HTTP/3 with its own connection types and with `Headers`, `HttpMethod`, and `HttpStatus` from here.

---

## 11. Error Model

```bestie
errors HttpError {
    MalformedMessage,      // the peer sent something that is not valid HTTP
    InvalidHeader,         // a header that you tried to set (§7)
    HeadersTooLarge,
    BodyTooLarge,          // longer than the limit given to readText or readBytes
    UnsupportedVersion,
    ConnectionBusy,        // HTTP/1.1: an earlier response is still in use (§8.3)
    ProtocolAbuse,         // HTTP/2: the peer misuses the protocol
    StreamReset,           // HTTP/2: the peer ended this one request
    ConnectionClosed,      // the peer closed or lost the connection
    Timeout,
    Interrupted,           // interrupt() was called on the waiting thread
    Cancelled              // the waiting fiber was cancelled
}
```

A failure of the stream below surfaces as `ConnectionClosed`, `Timeout`, `Interrupted`, or `Cancelled`. Reading a body fails with `ReadError`, and writing one with `WriteError`, like any other stream. Error sets compose (`core/exceptions.md` §3.1), so a handler declaring `! (HttpError | IoError)` propagates them with `try` and no conversion.

Rules:

* Protocol errors are explicit and typed
* A malformed message is never partially delivered
* No silent recovery, no automatic retry, no redirect following

---

## 12. Relationship to Other Layers

| Concern | Package |
| ------- | ------- |
| Sockets, addresses, DNS | `bestie.api.network` |
| Body streams, buffering, text decoding | `bestie.api.io` |
| TLS and ALPN | A separate package (`vision.md` E2) |
| Routing, controllers, middleware | A web framework package; a worked example is `effective-bestie/examples/web.md` |

`bestie.api.http` provides **raw HTTP mechanics**. REST frameworks, GraphQL servers, RPC frameworks, and WebSocket implementations are built on top of it, not inside it.

---

## 13. Summary

`bestie.api.http` is protocol-correct, explicit, minimal, and framework-agnostic:

* **HTTP works on any stream.** You accept or open it, so TCP, local sockets, TLS, and tests all use the same code.
* **One object is one connection.** A bad client ends its own connection and no other.
* **Headers model what HTTP allows, and nothing else.** Repeated fields are representable, and text with a line break is refused.
* **A body is a `Reader`.** `copy`, `BufferedReader`, and `TextReader` all work on HTTP bodies unchanged.
* **The server loop is yours.** There is no callback that hides where concurrency happens.
* **An unanswered request will not compile.** A received request can only be ended by answering it.
* **What a peer can make you store is limited**, by defaults that you can see and change.

It is the **foundation**, not the final product.
