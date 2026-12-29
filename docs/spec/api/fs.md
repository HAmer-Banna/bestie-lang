# Bestie API — File System (`bestie.api.fs`)

This document defines the **File System API layer** for Bestie.

`bestie.api.fs` provides **explicit, structured, and portable access** to files, directories,
and file metadata. It builds directly on [`bestie.api.io`](io.md) for reading and writing,
and on [`bestie.api.os`](os.md) for process- and platform-level concerns.

`bestie.api.fs` is **not** a virtual file system, **not** a watcher framework, and **not** a
path-manipulation DSL. It exposes the file system as the OS presents it, without hiding cost.

---

## 1. Scope and Intent

### 1.1 What `bestie.api.fs` Provides

* Opening files as `bestie.api.io` streams
* Path representation and inspection
* File and directory metadata (`stat`)
* Directory creation, listing, and removal
* File operations: rename, copy, remove, link
* Explicit permission and timestamp queries

### 1.2 What `bestie.api.fs` Does *Not* Provide

* Stream primitives (→ `bestie.api.io`)
* Process / environment access (→ `bestie.api.os`)
* Networking or remote file systems (→ `bestie.api.network`)
* Serialization formats — JSON, CSV, etc.
* File watching / inotify-style events
* Implicit recursive globbing as a query language

Each concern has its own API layer. `bestie.api.fs` is the bridge between paths on disk and
the streams defined in `bestie.api.io`.

---

## 2. Design Principles

1. **Explicit resource ownership** — open handles must be closed; lifetimes are visible.
2. **No hidden buffering** — buffering comes from `bestie.api.io`, opt-in.
3. **No global state** — no current-working-directory mutation hidden in calls.
4. **Blocking by default** — concurrency comes from threads, not async magic.
5. **No exceptions** — every fallible operation returns a typed error.
6. **Portable surface, platform-specific backends** — one API, honest about platform limits.
7. **Paths are values, not strings** — `Path` is a first-class value type.

---

## 3. Namespacing

All file system APIs live under:

```text
bestie.api.fs
```

No re-exports.

```bestie
import bestie.api.fs
```

---

## 4. Class Kinds and Ownership Rationale

| Type | Kind | Reasoning |
| ---- | ---- | --------- |
| `Path` | `value class` | A view of text that names a file (§5.1); inlined; no identity; freely copyable |
| `Metadata` | `data class` | A snapshot of file attributes; structural equality is meaningful; immutable |
| `Permissions` | `value class` | A small bitset of mode flags; inlined; no identity |
| `FileType` | `enum` | Closed set of variants (file, dir, symlink, other) |
| `OpenMode` · `SeekFrom` · `MapMode` | `enum` | Closed sets; no flag bitmasks |
| `FileMapping` | `class` | Holds a range of a file mapped into memory; must be closed |
| `File` | `class` | Holds an OS file descriptor — mutable, identity-bearing, must be closed. Implements the `bestie.api.io` stream protocols (§6) |
| `DirIterator` | `class` | Holds an open directory handle and cursor state; stateful; must be closed |

**Why `File` and `DirIterator` are `class`:**
Both wrap a live OS handle (a file descriptor / directory stream). They carry mutable state
(position, open/closed status) and an identity that must not be duplicated by assignment — a
copied descriptor would alias the same kernel object and double-close it. They therefore
require identity, ownership (`own`), and an explicit `close()`, which consumes them (`io.md` §7.2).

**Why `Path`, `Metadata`, `Permissions` are value/data types:**
They are immutable snapshots — pure data with no live OS resource. `Path` and `Permissions`
are small and inlined; `Metadata` has structural equality (two stats with the same fields are
equal). None owns a heap resource.

**Field ownership:** `Path` owns nothing; it views text that someone else holds. `File`, `FileMapping`, and `DirIterator` own
their OS handle and are the only types here that require `own` at use sites. No field carries a
`ref` qualifier.

---

## 5. Paths

### 5.1 `Path`

```bestie
value class Path {
    val raw: str   // platform-native textual form — a view
}
```

Paths are **values**, compared and combined explicitly — never mutated in place.

**A `Path` is a view**, because it holds a `str` (`core/types.md` §6). Passing one around costs two words, and taking a part of one allocates nothing. Text that is built or read from the system comes back as an `own str`, and `Path.new` views it:

```bestie
val own file = join(Path.new("/var/log"), "app.log")
defer file.free()

val own f = try open(Path.new(file), OpenMode.Read)
```

To keep a path in a `class`, keep its text: `own path: str`.

Construction is `Path.new`; the query functions are free functions and pure:

```bestie
Path.new(text: str): Path                  // an ordinary init, core/oop.md §13.2

fun join(base: Path, child: str): own str  // new text
fun parent(p: Path): Path ?                // a view; absent if p has no parent
fun fileName(p: Path): str ?               // a view; absent for the root path
fun extension(p: Path): str ?
fun isAbsolute(p: Path): bool
fun normalize(p: Path): own str            // lexical only — no disk access
```

Rules:

* Path operations in §5 are **lexical** — they never touch the disk
* No implicit separator guessing; `join` uses the platform separator
* `normalize` resolves `.` / `..` textually, not via the file system

**A path is text.** Almost every file name is, but no system insists on it: Linux allows any bytes, and Windows allows broken UTF-16. A `str` cannot hold such a name, and Bestie does not invent a replacement for it, because the replaced name would open nothing:

* `readDir` reports `FsError.NameNotText` for such an entry. The next call of `next()` goes on with the following entry, so a loop written by hand can skip it.
* `removeAll` works with the names as the system has them, so it removes these entries too.
* A program that must handle every name, such as a backup tool, uses `bestie.api.fs.unix` or `bestie.api.fs.windows`, where a name is a `slice<byte>` or a `slice<uint16>`.

---

## 6. Opening Files

A `File` **is** a stream. It implements the `bestie.api.io` protocols, so everything written against those works on a file with no file-specific code:

```bestie
import bestie.api.io.Reader
import bestie.api.io.Writer

class File impl Reader, Writer {
    fun read(dst: slice<var byte>): int ! ReadError
    fun write(src: slice<byte>): int ! WriteError
    fun flush(): void ! WriteError                              // nothing to do: a File has no buffer

    fun readAt(offset: int64, dst: slice<var byte>): int ! ReadError    // the position is not used and not moved
    fun writeAt(offset: int64, src: slice<byte>): int ! WriteError

    fun metadata(): Metadata ! FsError
    fun sync(): void ! FsError            // flush OS buffers to durable storage
    fun truncate(size: int64): void ! FsError
    fun seek(offset: int64, from: SeekFrom): int64 ! FsError
    fun path(): Path

    fun close(own this): void
}

enum OpenMode {
    Read,       // read only; fails if missing
    Truncate,   // write; create or empty
    Append,     // write; create or append
    CreateNew,  // write; fail if it already exists
    ReadWrite   // read and write; create if missing
}

enum SeekFrom {
    Start, Current, End
}

fun open(p: Path, mode: OpenMode): own File ! FsError
```

There is **one** way to open a file. An earlier shape offered `openRead` / `openWrite` returning streams *and* a separate `File` handle for metadata and syncing, which meant choosing up front whether you would ever need to `stat` what you had opened. Since `File` implements the stream protocols, the split buys nothing.

**`readAt` and `writeAt`** name the place in the file on each call. Several threads may therefore use them on one `File` at the same time, which a shared position would not allow. This is what a database or an archive reader needs.

**For small files there are functions that do everything:**

```bestie
fun readText(p: Path): own str ! (FsError | ReadError)               // UTF-8
fun readBytes(p: Path): own List<byte> ! (FsError | ReadError)
fun writeText(p: Path, text: str): void ! (FsError | WriteError)     // creates or replaces the file
fun writeBytes(p: Path, bytes: slice<byte>): void ! (FsError | WriteError)
```

```bestie
val own config = try readText(Path.new("app.toml"))
defer config.free()
```

They hold the whole file in memory. For a file whose size you do not know, open it and read it in parts.

### 6.1 Example

```bestie
import bestie.api.io.TextReader
import bestie.api.io.Encoding
import bestie.api.io.copy

fun readConfig(p: Path): own str ! (FsError | ReadError) {
    val own f = try open(p, OpenMode.Read)
    val own text = TextReader.new(move f, Encoding.Utf8)
    defer text.close()                    // closes the wrapped file too

    return try text.readAll()
}

fun backup(from: Path, to: Path): int ! (FsError | IoError) {
    val own src = try open(from, OpenMode.Read)
    defer src.close()

    val own dst = try open(to, OpenMode.CreateNew)
    defer dst.close()

    return try copy(src.address(), dst.address())
}
```

Rules:

* A `File` is `own` and must be closed explicitly — nothing closes at scope exit
* Wrapping a `File` in a `TextReader` or `BufferedReader` **moves** it; closing the wrapper closes the file (`bestie.api.io` §7.2)
* No implicit buffering. A raw `File` write is a syscall; wrap in `BufferedWriter` when that matters.
* Reading from a file opened `OpenMode.Truncate` is `ReadError.WrongMode`, and writing to one opened `OpenMode.Read` is `WriteError.WrongMode` — the mode is enforced, not advisory
* The system may still hold written bytes in memory after `close()`. When they must survive a power failure, call `sync()` first, which reports any error of the disk

---

## 7. Metadata

### 7.1 `Metadata`

```bestie
data class Metadata {
    val kind: FileType
    val size: int64           // bytes
    val permissions: Permissions
    val modified: Instant       // bestie.lib.datetime value type
    val created:  Instant ?     // absent where the platform does not record it
}
```

```bestie
enum FileType {
    Regular,
    Directory,
    Symlink,
    Other
}
```

Stateless queries (free functions):

```bestie
fun stat(p: Path): Metadata ! FsError       // follows symlinks
fun lstat(p: Path): Metadata ! FsError       // does not follow symlinks
fun exists(p: Path): bool                    // false also when the path cannot be checked
```

Rules:

* `Metadata` is an immutable **snapshot** taken at the time of the call
* `exists` answers whether the path can be seen to exist. If a parent directory may not be read, the answer is `false`. To know the reason, call `stat`. Do not use `exists` to decide whether to create a file, because another program may be faster: open it with `OpenMode.CreateNew`
* Timestamps reuse `Instant` from [`bestie.lib.datetime`](../lib/datetime.md) — no bespoke time type
* `created` is `Instant ?`: several filesystems do not record a creation time, and reporting the modification time instead would be a lie

### 7.2 `Permissions`

```bestie
value class Permissions {
    val bits: uint32   // platform mode bits
}
```

* A copyable value snapshot, not a live handle
* Interpretation is platform-defined; helpers expose the portable subset

```bestie
fun isReadOnly(perm: Permissions): bool
fun setReadOnly(p: Path, readOnly: bool): void ! FsError
```

---

## 8. Directories

### 8.1 Creation and Removal

```bestie
fun createDir(p: Path): void ! FsError            // fails if parent is missing
fun createDirAll(p: Path): void ! FsError          // creates intermediate dirs
fun remove(p: Path): void ! FsError                // file or empty dir
fun removeAll(p: Path): void ! FsError             // recursive — explicit, never implicit
```

Rules:

* Recursive removal is a **separate, explicitly named** function (`removeAll`) — never a flag
* `createDir` does not silently create parents; use `createDirAll` for that

### 8.2 Listing — `DirIterator`

Directory listing is an **iterator over a live handle**, not an eagerly materialized list, so
large directories do not force an allocation.

```bestie
class DirIterator {
    fun next(): Path ? ! FsError
    fun close(own this): void
}

fun readDir(p: Path): own DirIterator ! FsError
```

```bestie
fun scanLogs(): void ! FsError {
    val own dir = try readDir(Path.new("/var/log"))
    defer dir.close()

    try for (entry in dir) {
        process(entry)
    }
}
```

`try for` is required because `next()` is fallible (`core/lang.md` §13): `try` propagates an `FsError` out of the loop and out of `scanLogs`, while a clean end of directory ends the loop normally. Written by hand the same loop is:

```bestie
while (true) {
    val entry = try dir.next() ?: break
    process(entry)
}
```

Rules:

* `DirIterator` owns an OS handle and must be closed
* `next()` returns absent at end of directory and `! FsError` on a read failure — the two outcomes are genuinely different and both must be expressible. `T ? ! E` is legal (`core/types.md` §8.4); iterate with `try for` (`core/lang.md` §13).
* Iteration order is **not** guaranteed across platforms
* Entries are returned as `Path`: the path given to `readDir`, joined with the name, so `open(entry, …)` works. `fileName(entry)` is the name alone. Call `stat` if metadata is needed
* An entry is a view of the iterator's buffer, valid until the next step. To keep it, copy the text: `entry.raw.toStr()`

---

## 9. File Operations

```bestie
fun rename(from: Path, to: Path): void ! FsError       // atomic when same volume
fun copyFile(from: Path, to: Path): void ! FsError     // contents + permissions
fun symlink(target: Path, link: Path): void ! FsError
fun readLink(link: Path): own str ! FsError
```

Rules:

* `rename` is atomic on the same volume; cross-volume moves are an error, not a silent copy
* `copyFile` never follows into directories implicitly — it copies a single regular file. It is named `copyFile` rather than `copy` so it does not collide with `bestie.api.io.copy`, which streams between any two handles
* Symlink support may be conditionally unavailable on some platforms (reported via `FsError`)

### 9.1 Mapping a File into Memory

```bestie
enum MapMode {
    ReadOnly,
    ReadWrite,      // writes reach the file
    Private         // writes stay in this process
}

class FileMapping {
    fun bytes(): slice<byte>
    fun writableBytes(): slice<var byte>      // panics on a ReadOnly mapping
    fun sync(): void ! FsError                // writes changed pages to the disk
    fun close(own this): void
}

fun mapFile(f: ptr<File>, mode: MapMode): own FileMapping ! FsError
fun mapFile(f: ptr<File>, mode: MapMode, offset: int64, length: int): own FileMapping ! FsError
```

```bestie
val own f = try open(Path.new("index.bin"), OpenMode.Read)
defer f.close()
val own index = try mapFile(f.address(), MapMode.ReadOnly)
defer index.close()

lookup(index.bytes(), key)          // the system loads the pages that are touched
```

* The slices are views of the mapping, so the compiler rejects using one after `close()`.
* The mapping stays valid when the `File` is closed first.
* `offset` must be a multiple of the page size (`os.md` §10), or the call fails with `FsError.InvalidArgument`.
* **Nobody else may change or shorten the file while it is mapped.** The compiler relies on a slice not changing by itself (`core/types.md` §6), and it cannot see another program. If the file is shortened, touching a lost page ends the process. Map only files that your program controls, and read all others.
* To share memory between processes, use `SharedMemory` (`ipc.md` §8), which hands out pointers for this reason.

---

## 10. Error Model

All fallible operations return a **typed error** via the core error union (`!`), consistent
with `bestie.api.io` and `bestie.api.os`.

```bestie
errors FsError {
    NotFound,
    PermissionDenied,
    AlreadyExists,
    NotADirectory,
    IsADirectory,
    NotEmpty,
    CrossDevice,        // e.g. rename across volumes
    NoSpace,            // the disk or the user's quota is full
    ReadOnly,           // the file system does not allow writing
    ResourceExhausted,  // too many open files, or out of memory
    InvalidArgument,    // a path with a NUL byte or too long, or an offset out of range
    NameNotText,        // a directory entry whose name is not text (§5.1)
    DeviceFailure,      // the disk or its driver failed
    Unsupported         // operation not available on this platform
}
```

Rules:

* No exceptions
* No hidden retries or silent fallbacks
* Absence (`exists` == false) is **not** an error; only failed operations are
* Reading and writing fail with `ReadError` and `WriteError` from `bestie.api.io`, so a function that opens and reads declares `! (FsError | ReadError)`

---

## 11. Integration with Concurrency

`bestie.api.fs` introduces **no** async keywords. Blocking calls run on whatever thread invokes
them; concurrency is achieved with core `thread` or `Fiber` from `bestie.lib.concurrency` (matching `bestie.api.io`):

```bestie
import bestie.lib.concurrency.Fiber

fun scanInBackground(p: Path): void ! FsError {
    val own f = try open(p, OpenMode.Read)

    // The handle is moved into the fiber, which owns and closes it.
    Fiber.new([move f]() => {
        defer f.close()

        var buf : array<byte>[4096] = array<byte>[4096].fill(0)
        while (true) {
            val n = f.read(buf[..]) catch |e| { return }
            if (n == 0) { break }
            process(buf[..n])
        }
    }).detach()                  // it owns the file, so nobody has to wait for it
}
```

* **Reading a file on disk holds the thread.** The system can tell when a socket has data, and a fiber waits for that without holding its thread. For a disk it always answers "ready" and then blocks, usually for microseconds, on a slow or remote disk for much longer. A server whose fibers must not wait for that gives file work to a `thread` of its own and receives the result through a `Channel` (`lib/concurrency.md` §4)
* File handles are **not** implicitly thread-safe, except for `readAt` and `writeAt`
* A handle should be owned and used by one thread at a time

---

## 12. Relationship to Other APIs

* `bestie.api.fs` **builds on** `bestie.api.io` — a `File` *is* a `Reader` / `Writer`, so this package defines no read or write surface of its own
* `bestie.api.fs` **uses** `bestie.api.os` for platform metadata and `bestie.lib.datetime` for timestamps
* `bestie.api.network` and `bestie.api.http` are independent peers, not built on `fs`

This preserves the clean layering described in `bestie.api.io`.

---

## 13. What `bestie.api.fs` Explicitly Excludes

* File watching / change notifications
* Glob / pattern-matching query language
* Temp-file lifecycle frameworks
* Implicit current-working-directory state
* Serialization or encoding of file contents

---

## 14. Stability and Evolution

* APIs are additive within a major version
* Platform-specific behavior is reported through `FsError`, never hidden
* No feature is added unless it cannot be expressed cleanly via streams + paths

---

## 15. Summary

`bestie.api.fs` is:

* Explicit — handles are owned and closed; paths are values
* Portable — one surface, honest about platform limits
* Composable — a `File` *is* a stream, so `copy`, `BufferedReader`, and `TextReader` all work on it unchanged
* Predictable — typed errors, no exceptions, no hidden state

`File`, `FileMapping`, and `DirIterator` are the only classes — the types that own live OS handles. `Path`,
`Permissions`, and `Metadata` are value/data snapshots. The file system is exposed as it is,
**without leaking OS chaos into the language**.
