# Bestie API — I/O (`bestie.api.io`)

This document defines the **I/O API layer** for Bestie.

`bestie.api.io` is how Bestie **talks to the outside world** for I/O: console, files, and streams. String interpolation (`"Hello ${name}"`) is core syntax. Codecs (JSON, XML, …) are `bestie.lib.format`.

---

## 1. Scope and Intent

The purpose of `bestie.api.io` is to provide:

* Hosted console I/O (`print`, `println`, `input`, `printf`)
* The `Reader` / `Writer` protocols every other I/O package implements
* `stdin` / `stdout` / `stderr` as ordinary stream values
* Explicit buffering and explicit text encoding
* Explicit resource lifetimes
* Composable I/O pipelines

It is designed for:

* Backend services
* Networking layers
* File systems
* CLI tools
* Streaming and data processing

---

## 2. Hosted Console

```bestie
import bestie.api.io.println
import bestie.api.io.print
import bestie.api.io.input
import bestie.api.io.printf

fun main() {
    println("Hello, Bestie")
    print("Enter name: ")
    val own name = input() ?: return     // the line that was typed: we own it
    defer name.free()
    println("Hello ${name}")
    printf("age %d\n", 30)
}
```

Synchronous and blocking. No streams, no buffering control, no async. Freestanding / bare-metal programs do not use this surface — they use MMIO or other `bestie.api` packages.

* `input()` returns an `own str ?`: the line without its line end, or absent when there is no more input, as after Ctrl-D or at the end of a file that was piped in.
* `print` and `println` each hand their text to the system in one write. They return nothing, so a failure is not reported, for example when the reader of a pipe has gone. A program whose output matters writes to `stdout` (§6.1), where each write can fail visibly.

`printf` uses C format specifiers (`%s`, `%d`, `%f`, `%x`, …), type-checked when the format string is a literal.

---

## 3. Design Principles of `bestie.api.io`

`bestie.api.io` follows these rules:

1. **Explicit resource ownership**
2. **No hidden buffering**
3. **No global state**
4. **Blocking by default**
5. **Async via concurrency, not magic**
6. **No exceptions**
7. **Composable primitives only**

I/O errors are expressed using **core error unions**, not exceptions.

---

## 4. Class Kinds and Ownership Rationale

| Type | Kind | Why |
| ---- | ---- | --- |
| `Reader` | `protocol` | Many unrelated things are readable — a `File`, a `TcpSocket`, a slice in memory. A protocol lets one `copy` serve all of them with static dispatch and no vtable. |
| `Writer` | `protocol` | Same, for writing. |
| `SliceReader` | `value class` | A `Reader` over bytes in memory. It holds a view and a position. |
| `TextReader<S>` | `class` | Wraps a byte stream plus encoder state. Stateful (a multi-byte scalar can straddle a read boundary) and has identity. |
| `TextWriter<S>` | `class` | Same, for encoding out. |
| `BufferedReader<S>` | `class` | Owns a heap buffer and a cursor. Mutable state, identity. |
| `BufferedWriter<S>` | `class` | Same, plus unflushed data — losing track of *which* writer holds it would be a correctness bug, so identity is essential. |
| `Encoding` | `enum` | A closed set of text encodings. No state. |

Every wrapper **owns** the stream it wraps, so wrapper classes declare `own` fields and `close()` releases the whole chain. Ownership flows one way: a wrapper takes ownership of what it wraps, which is why `move` is required to build one. The type of the wrapped stream is a type parameter, so every call goes straight to it: `TextReader.new(move file, …)` is a `TextReader<File>`.

---

## 5. Stream Protocols

All I/O is modelled on **two protocols**. Everything else in this document is a class that implements or wraps them.

```bestie
protocol Reader {
    /// Reads into `dst`, returning the number of bytes read.
    /// A return of 0 means end of stream — it is not an error.
    fun read(dst: slice<var byte>): int ! ReadError

    /// Reads until `dst` is full. The result is smaller than `dst` only at the end of the stream.
    fun readFull(dst: slice<var byte>): int ! ReadError {
        var filled = 0
        while (filled < dst.length) {
            val n = try this.read(dst[filled..])
            if (n == 0) { break }
            filled += n
        }
        return filled
    }
}

protocol Writer {
    /// Writes from `src`, returning the number of bytes accepted: at least 1, unless `src` is empty.
    /// A short write is normal and is not an error.
    fun write(src: slice<byte>): int ! WriteError

    fun flush(): void ! WriteError

    /// Writes all of `src`.
    fun writeAll(src: slice<byte>): void ! WriteError {
        var done = 0
        while (done < src.length) { done += try this.write(src[done..]) }
    }
}
```

**`writeAll` is the one to use** unless a short write tells you something. `write` may accept only a part, and code that ignores its result loses the rest.

**The protocols say nothing about closing.** A function that takes a `ptr<Writer>` writes; whoever owns the stream closes it (§7.2).

**`ptr<S>` is a `Reader` or a `Writer` whenever `S` is**, as with collections (`lib/utils.md` §2.3). A wrapper can therefore be built on a stream that it does not own, by address: `TextReader.new(conn.address(), Encoding.Utf8)`. Closing that wrapper leaves the stream open.

**Why two protocols and not four.** Splitting byte and text streams into separate protocol pairs is the obvious alternative, and it is wrong: text is not a different kind of stream, it is a byte stream plus an encoding. A separate pair would duplicate every method for one field's worth of difference. Encoding is a **wrapper** instead (§6), which also makes "no implicit encoding conversion" structural rather than a rule to remember.

**Why protocols and not classes.** A `File` and a `TcpSocket` genuinely *are* readable. If streams were classes, their `read` methods would be unrelated functions that merely share a name, and no generic operation over "something readable" could be written at all:

```bestie
fun <S impl Reader, D impl Writer> copy(src: ptr<S>, dst: ptr<D>, buffer: slice<var byte>): int ! IoError {
    var total = 0
    while (true) {
        val n = try src.val.read(buffer)
        if (n == 0) { return total }
        try dst.val.writeAll(buffer[..n])
        total += n
    }
}
```

Protocol dispatch is static by default (`core/oop.md` §2.2), so this monomorphizes per pair — no vtable, no boxing — and both type parameters are inferred from the arguments (`core/lang.md` §7.1).

### 5.1 `copy`

`copy` is the one utility the protocols exist to make possible, and it ships with the package:

```bestie
fun <S impl Reader, D impl Writer> copy(src: ptr<S>, dst: ptr<D>): int ! IoError
fun <S impl Reader, D impl Writer> copy(src: ptr<S>, dst: ptr<D>, buffer: slice<var byte>): int ! IoError
```

It reads until end of stream, writes everything it reads, and returns the total byte count. The first form uses 8 KiB of stack; the second uses the memory you give it, for a larger buffer or a small stack. Neither allocates, and neither flushes the destination, which remains the caller's decision.

Because the parameters are protocol-constrained, one function serves every pair: file to socket, socket to file, buffer to `stdout`. Each instantiation monomorphizes into a direct call.

**Rules:**

* `read` returning `0` is end of stream. EOF is **not** an error, so it needs no error variant and no separate `eof()` query.
* Short reads and short writes are normal. `readFull` and `writeAll` are the loops for them.
* `read` takes `slice<var byte>` — the caller owns the buffer and the stream writes through the view, so no allocation happens per call (`core/types.md` §6).
* Streams are **not** implicitly thread-safe. Sharing one across threads needs ownership transfer or a `Lock`.

---

### 5.2 `SliceReader`

```bestie
value class SliceReader impl Reader {
    data: slice<byte>
    var position: int = 0
}
```

It gives bytes in memory to code that wants a `Reader`: `SliceReader.new(data: text[..])`. It holds a slice, so it is a view and cannot outlive the bytes (`core/types.md` §6).

---

## 6. Standard Streams and Text

### 6.1 `stdin`, `stdout`, `stderr`

The three standard streams are values, so they compose with everything above:

```bestie
import bestie.api.io.stdout
import bestie.api.io.stderr

val stdin  : ptr<StdInput>        // class StdInput impl Reader
val stdout : ptr<StdOutput>       // class StdOutput impl Writer
val stderr : ptr<StdOutput>
```

They live as long as the process, and the program does not own them. A pointer never owns, so closing or moving a standard stream is a compile-time error.

The console functions of §2 are built on these, and having them as values is what makes redirection possible:

```bestie
fun report(out: ptr<Writer>, msg: str): void ! WriteError {
    try out.val.writeAll(msg[..])
}

try report(stdout, "done\n")               // to the console
try report(logFile.address(), "done\n")    // same function, to a file
```

### 6.2 `Encoding`

```bestie
enum Encoding {
    Utf8,
    Utf16Le,
    Utf16Be,
    Ascii,
    Latin1
}
```

### 6.3 `TextReader` / `TextWriter`

Text is a byte stream plus an encoding, and the wrapping is always explicit:

```bestie
class TextReader<S impl Reader> {
    public init(own source: S, encoding: Encoding, capacity: int = 8 * 1024)

    fun readLine(): str ? ! ReadError    // absent at end of stream; a view, see below
    fun readAll(): own str ! ReadError
    fun close(own this): void            // closes the wrapped stream
}

class TextWriter<S impl Writer> {
    public init(own sink: S, encoding: Encoding)

    fun write(text: str): void ! WriteError
    fun writeLine(text: str): void ! WriteError
    fun flush(): void ! WriteError
    fun close(own this): void ! WriteError
}
```

`readLine()` returns `str ? ! ReadError` — a line, a clean end of stream, or a read failure. All three are distinct outcomes, which is exactly the shape `core/types.md` §8.4 permits, so a line-oriented reader iterates with `try for` (`core/lang.md` §13).

**A line is a view of the reader's buffer.** It is valid until the next read, so reading a file line by line allocates nothing per line, as an expert would write it in C. Reading again while an earlier line is still in use is a compile-time error (`core/types.md` §6). To keep a line, copy it: `lines.add(line.toStr())`. `readAll()` has to build the whole text, so it returns an `own str`.

**Rules:**

* A `TextReader` reads ahead into its own buffer of `capacity` bytes. A longer line makes the buffer grow. A `TextWriter` has no buffer: put a `BufferedWriter` below it for many small writes.
* Constructing a `TextReader` **moves** the byte stream into it. The source is no longer separately usable, which is what prevents interleaved raw and decoded reads from desynchronising the decoder.
* Invalid bytes for the declared encoding are a `ReadError`, never a silent replacement character.
* UTF-8 is the conventional default but never the implicit one — the encoding is always written at the construction site.

---

## 7. Buffering and Resource Management

### 7.1 Buffering is explicit

```bestie
class BufferedReader<S impl Reader> impl Reader {
    public init(own source: S, capacity: int)

    fun read(dst: slice<var byte>): int ! ReadError
    fun close(own this): void
}

class BufferedWriter<S impl Writer> impl Writer {
    public init(own sink: S, capacity: int)

    fun write(src: slice<byte>): int ! WriteError
    fun flush(): void ! WriteError
    fun close(own this): void ! WriteError
}
```

Because both implement the stream protocols, a buffer is transparent to everything downstream — `copy` neither knows nor cares that one is present.

Rules:

* Buffer capacity is a required constructor argument. There is no default size to be surprised by.
* Buffering changes performance, never semantics.
* Buffering never hides an error: a failure during an internal flush surfaces from the `write` or `flush` that triggered it.

### 7.2 Closing

I/O resources are not garbage collected and are never closed implicitly. This section holds for every handle in `bestie.api`: files, sockets, pipes, cursors, and the wrappers around them.

**`close()` consumes the object** (`core/oop.md` §9.1.1). It is declared `close(own this)`, so it is the discharge that ownership asks for:

```bestie
fun readConfig(path: Path): own str ! (FsError | ReadError) {
    val own file = try fs.open(path, OpenMode.Read)
    val own reader = TextReader.new(move file, Encoding.Utf8)
    defer reader.close()

    return try reader.readAll()
}
```

* Forgetting to close is a compile-time error, and so is closing twice or using the object afterwards.
* It cannot be called through a pointer, so a function that got a `ptr<File>` cannot close your file.
* Wrapping transfers ownership, so a chain has exactly one owner and one `close()`, on the outermost wrapper. Using `file` after the `move` is a compile-time error.
* A handle inside another object is closed by `freeDeep()` on that object, because each of these classes has a `deinit` that closes it.

**Which `close()` can fail.** Letting a handle go cannot fail in a way a program can act on, so `File`, sockets, and readers return `void`. Writing out what is still in a buffer can fail, so `BufferedWriter` and `TextWriter` return `void ! WriteError`. They flush first, close the stream below in any case, and then report the error. Such an error means lost data, so handle it on the normal path:

```bestie
fun saveReport(path: Path, lines: slice<own str>): void ! (FsError | WriteError) {
    val own file = try fs.open(path, OpenMode.Truncate)
    val own out  = BufferedWriter.new(move file, capacity: 64 * 1024)
    errdefer out.close() catch |e| { }       // a step below failed: that error counts

    for (line in lines) {
        try out.writeAll(line[..])
        try out.writeAll("\n"[..])
    }
    try out.close()                          // the last bytes are written here
}
```

`freeDeep()` on an object that contains a buffered writer has no way to report an error, so it throws unwritten bytes away. Flush or close such a writer first.

To know that a **file** has reached the disk and not only the system's memory, call `sync()` before `close()` (`fs.md` §6).

---

## 8. Integration with Concurrency

`bestie.api.io` does **not** introduce async keywords.

Concurrency is achieved via:

* core `thread`
* `Fiber` from `bestie.lib.concurrency`

Example:

```bestie
import bestie.lib.concurrency.Fiber

// The fiber takes ownership of the stream — nothing is shared across the boundary.
Fiber.new([move stream]() => {
    var buf : array<byte>[4096] = array<byte>[4096].fill(0)
    defer stream.close()

    while (true) {
        val n = stream.read(buf[..]) catch |e| { return }
        if (n == 0) { break }
        process(buf[..n])
    }
}).detach()
```

A blocking `read` parks the fiber and releases its host thread; it does not block the scheduler. Files on disk are the exception (`fs.md` §11). That is the whole reason `bestie.api.io` needs no async colouring — the blocking call *is* the async call, and which one it is depends on what is running it.

This keeps:

* I/O explicit
* Scheduling visible
* Semantics predictable

---

## 9. Error Handling

All I/O functions return **typed errors**:

```bestie
errors ReadError {
    TimedOut,          // the stream has a read timeout, and it expired
    Cancelled,         // the waiting fiber was cancelled
    Interrupted,       // interrupt() was called on the waiting thread
    Closed,            // this side was shut down for reading
    Reset,             // the peer broke the connection off
    WrongMode,         // the handle was not opened for reading
    InvalidEncoding,
    DeviceFailure
}

errors WriteError {
    TimedOut, Cancelled, Interrupted,
    Closed,            // nobody reads the other end any more
    Reset,
    WrongMode,         // the handle was not opened for writing
    NoSpace,
    DeviceFailure
}

errors IoError = ReadError | WriteError
```

Error sets compose per `core/exceptions.md` §3.1, so a function declaring `! IoError` accepts `try` on anything returning `! ReadError` or `! WriteError` with no conversion.

**`Cancelled` and `Interrupted`** mean that somebody asked this wait to end: `Fiber.cancel()` for a fiber (`lib/concurrency.md` §3.6), `thread.interrupt()` for a thread without fibers. **A signal never ends a call.** The C habit of calling again after `EINTR` is done inside the library, so no loop has to do it. To react to a signal, wait for it (`os.md` §7).

**There is no `Eof` variant.** End of stream is a normal outcome, reported as a `0` return from `read` (§5) and as absence from `TextReader.readLine()`. Making it an error would force every caller to pattern-match a failure on the most ordinary path in the API — the same mistake as an `End` iterator variant (`core/types.md` §8.4).

Rules:

* No exceptions
* A short read is returned to you, not looped over internally
* Errors must be handled or propagated

---

## 10. What `bestie.api.io` Explicitly Excludes

`bestie.api.io` does **not** include:

* File system operations (→ `bestie.api.fs`)
* Networking (→ `bestie.api.network`)
* Interprocess communication (→ `bestie.api.ipc`)
* HTTP (→ `bestie.api.http`)
* Compression formats
* Serialization formats (JSON, CSV, etc.)
* Async/await
* Event loops

Each concern has its own API layer.

---

## 11. Relationship to Other APIs

* `bestie.api.fs` builds on `bestie.api.io`
* `bestie.api.network` builds on `bestie.api.io`
* `bestie.api.ipc` builds on `bestie.api.io`, and on `bestie.api.os` for handing handles to children
* `bestie.api.http` builds on `bestie.api.network`
* Higher-level frameworks build on all of the above

This ensures **clean layering and testability**.

---

## 12. Stability and Evolution

Rules:

* I/O APIs evolve conservatively
* Breaking changes require major version bumps
* No feature is added unless it cannot be expressed cleanly using streams

---

## 13. Summary

`bestie.api.io` is the smallest package that everything else talking to the outside world builds on:

* **Two protocols** — `Reader` and `Writer`. `bestie.api.fs` and `bestie.api.network` implement them; nothing re-invents them.
* **`stdin` / `stdout` / `stderr` are values**, not just functions, so the console is a stream like any other and output can be redirected without changing a signature.
* **Text is a wrapper, not a second stream family.** An encoding is always written at the construction site, which makes "no implicit encoding conversion" structural.
* **Buffering is a wrapper too**, transparent to everything downstream because it implements the same protocols.
* **EOF is not an error.** A `0` read and an absent line are ordinary outcomes.
* **Ownership flows one way** — a wrapper owns what it wraps, so one `close()` releases the chain, and the compiler rejects forgetting it, doing it twice, and any use of the moved-from handle.

Interpolation stays core syntax; structured codecs stay in `bestie.lib.format`, which wins the `format` name over any api package.
