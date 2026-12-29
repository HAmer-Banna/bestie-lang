# Foreign Function Interface (FFI)

The purpose of this API is **interoperability**, not extension of the language semantics.
It allows Bestie programs to interoperate with **existing native codebases** (C, Assembly, and compatible ABIs) **without weakening Bestie’s safety guarantees**.

---

## 1. Design Goals

`bestie.api.foreign` exists to:

* Interoperate with existing systems and libraries
* Enable gradual migration to Bestie
* Support low-level system integration when required

While preserving:

* No-null guarantees
* Explicit ownership
* No hidden unsafe behavior
* Compile-time validation wherever possible

---

## 2. Non-Goals

This API intentionally does **not**:

* Introduce runtime reflection
* Allow unchecked pointer arithmetic
* Bypass ownership rules
* Enable dynamic language embeddings
* Support high-level foreign runtimes (e.g., JVM, Python VM)

Bestie remains a **native-first language**.

---

## 3. Supported Foreign Targets (Initial)

* **C (C99 ABI)**
* **Assembly (platform ABI)**
* Other languages only if they expose a stable C-compatible ABI

Examples:

* Rust (via `extern "C"`)
* Zig
* C++

---

## 4. Foreign Function Declarations

### 4.1 `foreign fun`

Foreign functions are declared explicitly:

```bestie
foreign fun strlen(s: ptr<const byte>): uint
```

Rules:

* No implementation body
* Signature must be fully explicit — every parameter is **named and typed**, exactly as in an ordinary `fun` declaration (`core/fp.md` §2.1). C header style, where a parameter may be a bare type, is not accepted
* A parameter the callee does not write is declared `ptr<const T>`, matching the C `const` qualifier (`core/memory.md` §8.4.1). Declare it so even when the C header forgot the `const`: callers can then pass the address of a `val` or a `const` with no cast
* ABI defaults to C unless specified
* Nullability must be expressed explicitly

---

**Functions with a variable number of arguments** are declared with a final `...`, as in C:

```bestie
foreign fun printf(format: ptr<const byte>, ...): c.int
```

* At least one named parameter comes before it.
* C receives no types for these arguments, so only types that C passes this way are accepted: `c.int` and wider integers, `float64`, and pointers. Convert smaller ones yourself. An argument of another Bestie type is a compile-time error.
* Whether the arguments fit the function, such as the format string, is known to C only.
* Declare such a function with `...` even when you always pass the same arguments. Some targets pass variable arguments in a different place.

**When the C name does not suit**, give it after the ABI. This allows two declarations of one symbol and names that are reserved words in Bestie:

```bestie
foreign(c, "move") fun moveCursor(y: c.int, x: c.int): c.int
```

---

### 4.2 ABI Specification

```bestie
foreign(c) fun memcpy(
    dest: ptr<byte>,
    src: ptr<const byte>,
    size: uint
): ptr<byte>
```

Supported ABI tags:

* `c`
* `system`
* `interrupt` and `naked` — definitions only (`core/freestanding.md` §5)
* Architecture-qualified conventions — `x86.sysv`, `x86.win64`, `arm.aapcs`, `riscv.lp64d`, …

C `union` types map to Bestie `union`, which always has C layout, and C bit-fields map to `bitfield` with the bit positions of the target ABI stated explicitly (`core/freestanding.md` §7).

### 4.3 Exporting to C — `export(c) fun`

The reverse direction: a Bestie function that C (or anything speaking the C ABI) can call. This is how a Bestie `staticlib` or `dynlib` target exposes its API (`core/modules-and-packaging.md` §13).

```bestie
@repr(C)
value class Version {
    major: int32
    minor: int32
}

export(c) fun acme_version(): Version {
    return Version.new(major: 1, minor: 4)
}

export(c) fun acme_checksum(data: ptr<const byte>, len: uint): uint32 {
    ...
}
```

Rules:

* The symbol name is the function name, **unmangled**. It must be unique across everything linked into the artifact, so the C convention of a library prefix (`acme_`) is the idiom.
* Every parameter and the return type must map to C (§5): primitives, `ptr<T>`, `ptr<T> ?`, `foreign fn` function pointers (§9), and `@repr(C)` types. `str`, `slice<T>`, collections, error unions, and `own` classes cannot cross — pass a pointer and a length, and return status codes.
* An `export(c)` function cannot be generic, and must be `public`.
* **A panic never crosses the boundary.** C has no unwinding contract Bestie can rely on, so a panic that reaches an `export(c)` frame aborts the process. Convert recoverable failure to a status code before returning.
* The build writes a C header for the target — `include/<project>.h` — declaring every `export(c)` function and the `@repr(C)` types they use. The header is generated, never hand-maintained.

`export(c)` is the only way Bestie code gets a stable binary interface. Ordinary Bestie functions have none, by design (`core/modules-and-packaging.md` §13.2).

---

## 5. Type Mapping Rules

### 5.1 Primitive Mapping

| Bestie   | C         |
| -------- | --------- |
| `int`    | `intptr_t` |
| `int8` … `int64`, `uint8` … `uint64` | `int8_t` … `int64_t`, `uint8_t` … `uint64_t` |
| `int128` / `uint128` | `__int128` / `unsigned __int128`, on targets whose C compilers define them; elsewhere they cannot cross |
| `uint`   | `uintptr_t` / `size_t` |
| `float16` · `bfloat16` | `_Float16` · `__bf16`, on targets whose C compilers define them; elsewhere they cannot cross |
| `float32` / `float64` | `float` / `double` — IEEE binary32 and binary64 on every supported target |
| `bool`   | `_Bool`    |
| `byte` / `uint8` | `uint8_t` |
| `char`   | `uint32_t` — a Unicode scalar, **not** a C `char`. A C `char*` is `ptr<byte>` (§5.3) |
| `ptr<T>` | `T*`       |
| `ptr<byte>` | also `void*` — there is no `ptr<void>` (`core/types.md` §8.5) |
| `void`   | `void`, as a return type only |
| `simd<T>[N]` | Cannot cross. C's vector types differ for each CPU. Pass a `ptr<T>`, or put an `array<T>[N]` in a `@repr(C)` type |
| `foreign fn(P) -> R` | `R (*)(P)` — a function pointer (§9) |

C's `int`, `long`, `long double`, and the other types whose width the C ABI chooses per target are in §5.4.

---

### 5.2 Struct Mapping

Bestie has no `struct` keyword — a C-ABI aggregate is a **`value class`** (`core/oop.md` §3.2): no identity, no vtable, copy-by-value, laid out inline.

Bestie types in ordinary code are **always packed by the compiler** (`core/memory-layout.md` §4). Declaration order is not the ABI.

To match a C header's declared layout and padding, mark the type `@repr(C)` — that is an FFI contract, not a core language mode. There is no `@layout(stable)` / `@stable` in core.

```bestie
@repr(C)
value class Point {
    x: int32
    y: int32
}
```

Under `@repr(C)` the compiler emits fields in **declaration order** with C's padding and alignment rules, suppressing the reordering it would otherwise perform. Prefer fixed-width types (`int32`, `uint64`) over `int` / `uint` in a `@repr(C)` type unless the C header genuinely uses `intptr_t` / `size_t`.

---

**A C type whose content you do not know**, such as `FILE`, is declared with `foreign class`:

```bestie
foreign class CFile                      // C: FILE

foreign fun fopen(path: ptr<const byte>, mode: ptr<const byte>): ptr<CFile> ?
foreign fun fclose(file: ptr<CFile>): c.int
```

Such a type has no size, no fields, and no constructor. It can be used only as `ptr<CFile>` or `ptr<const CFile>`, and two of these types can never be confused, as they could be if both were `ptr<byte>`.

---

### 5.3 Strings

C strings are **NUL-terminated byte sequences**, so they map to `ptr<byte>` — never `ptr<char>`. Bestie's `char` is a 32-bit Unicode scalar (`core/types.md` §2.6), four times the width of a C `char`, and declaring a C string as `ptr<char>` would read every fourth byte.

```bestie
foreign fun strlen(s: ptr<const byte>): uint
```

Conversion is explicit in both directions, because both directions have a cost and a failure mode:

```bestie
fun toCStr(s: str): own List<byte> ! ForeignError           // appends a NUL; caller owns the buffer
fun fromCStr(p: ptr<const byte>): own str ! ForeignError    // scans to NUL, validates UTF-8
```

Rules:

* `toCStr` allocates a NUL-terminated copy in a `List<byte>`; `c[0].address()` is the `ptr<byte>` to hand to C, and it converts to `ptr<const byte>` implicitly because adding `const` is always allowed (`core/memory.md` §8.8). A Bestie `str` is **not** NUL-terminated and may contain interior NUL bytes — one that does is `ForeignError.InteriorNul`, because truncating it silently is how injection bugs start.
* `fromCStr` is fallible: C makes no UTF-8 guarantee, and invalid bytes are `ForeignError.InvalidUtf8` rather than a replacement character.
* `fromCStr` **copies**. The returned `str` does not alias foreign memory, so it stays valid after the foreign buffer is freed.
* Neither function frees anything on the C side. If the C API says the caller must free the returned pointer, call its free function (§6).

---

### 5.4 C's Platform-Dependent Types — `c.long` and Its Relatives

Many C headers use types whose width the C ABI chooses for each target: `long` is 64 bits on Linux and macOS and 32 bits on Windows; `char` is signed on x86 and unsigned on ARM Linux; `long double` is 80 bits on x86-64 Linux, 128 on AArch64 Linux, and 64 on Windows. A binding that maps `long` to `int64` is right on one target and wrong on another. The package `bestie.api.foreign.c` names these types exactly:

```bestie
import bestie.api.foreign.c

// C: long labs(long x);
foreign fun labs(x: c.long): c.long

val n = labs(-5 as c.long).toInt64()
```

| Bestie | C | Width |
| ------ | - | ----- |
| `c.char` | `char` | 8 bits; signedness per target |
| `c.schar` / `c.uchar` | `signed char` / `unsigned char` | 8 bits |
| `c.short` / `c.ushort` | `short` / `unsigned short` | Per target (16 on every supported target) |
| `c.int` / `c.uint` | `int` / `unsigned int` | Per target (32 on every supported target) |
| `c.long` / `c.ulong` | `long` / `unsigned long` | Per target — 64 on LP64 (Linux, macOS), 32 on LLP64 (Windows) and 32-bit targets |
| `c.longLong` / `c.ulongLong` | `long long` / `unsigned long long` | Per target (64 on every supported target) |
| `c.longDouble` | `long double` | Per target — 64, 80 (in 16 bytes), or 128 bits |

Rules:

* **Each is a distinct type**, a newtype over the fixed-width type that matches the target (`core/types.md` §8.1). `c.long` is never interchangeable with `int64` or `int32`: mixing them needs a conversion on **every** target, so code that is only correct on Linux does not compile on Linux either. An alias would hide that until the Windows build.
* The integer types have the operators and conversions of their underlying type. `c.long` on Windows is `int32`-shaped; `labs(x).toInt64()` widens on every target.
* **`c.longDouble` is storage only.** It crosses the boundary and converts with `toFloat64()` and `c.longDouble.fromFloat64(x)`; it has no arithmetic. Bestie has no 80-bit or 128-bit float (`core/types.md` §2.4), and a value computed at a precision that differs per target would break the rule that results do not depend on the target.
* Fixed-width C types need nothing here: `int32_t`, `uint64_t`, `size_t`, `intptr_t`, `float`, and `double` map directly (§5.1). Prefer them in new C interfaces.
* `bestie bind` (`tools/tools.md` §9) maps every platform-dependent C type to its `c.` counterpart, so generated bindings are correct on every target by construction.
* These types exist only for the C boundary. Ordinary Bestie code uses the fixed-width types and `int` / `uint`.

---

## 6. Class Kinds and Ownership Rationale

| Type | Kind | Why |
| ---- | ---- | --- |
| A C-ABI aggregate | `value class` + `@repr(C)` | No identity, copy-by-value, laid out inline in declaration order (§5.2). |
| A C enum | `enum ... as int32` | Explicit discriminants pin the wire values (`core/oop.md` §3.3). |
| A foreign handle | `class` | An opaque pointer with a lifetime the C library defines. Wrapping it in a `class` with a `deinit` puts the release call next to the type. |
| `ForeignError` | `errors` | A closed set of boundary failures. |

Foreign memory has **no `own` semantics of its own** — the C library's documentation is the contract. Where a C API hands back memory the caller must free, wrap it in a `class` whose `deinit()` calls the C free function (`core/oop.md` §11.11), so the release is written once next to the type rather than at every call site.

---

## 7. Ownership and Safety Model

Foreign calls are **never assumed safe**.

Rules:

1. Ownership does **not** cross FFI boundaries implicitly
2. Returned pointers are treated as **unowned**
3. Caller must explicitly convert or wrap foreign memory
4. No automatic lifetime extension
5. **Memory is freed by the side that allocated it.** The two allocators do not know each other: Bestie's needs the size when it frees, and C's `free` reads it from its own bookkeeping. Memory given to the wrong one is corrupted

| Memory from | Goes to | Who frees it |
| ----------- | ------- | ------------ |
| C | Bestie | Bestie calls the library's own free function, in the `deinit` of a wrapper class, as below |
| Bestie | C, for one call | Bestie, after the call. C must not keep the address |
| Bestie | C, which keeps it | Bestie, when C hands it back through an `export(c)` function made for that, such as `acme_result_free` |
| Bestie | C code that will call `free` on it | Allocate it with C's `malloc` in the first place |

```bestie
foreign fun malloc(size: uint): ptr<byte> ?
foreign fun free(p: ptr<byte>): void

// The C library owns the allocation; a wrapper puts the release next to the type.
class CBuffer {
    val ptr:  ptr<byte>
    val size: uint

    private init(p: ptr<byte>, n: uint) {
        this.ptr = p
        this.size = n
    }

    init(n: uint): ! ForeignError {
        val p = malloc(n) ?: return ForeignError.AllocationFailed
        this.init(p, n)
    }

    fun bytes(): slice<var byte>

    deinit() {
        free(this.ptr)
    }
}
```

```bestie
val own buf = try CBuffer.new(128)
defer buf.free()                  // runs deinit(), which calls C free()
```

`CBuffer.new` is fallible because `malloc` may return `NULL`, which the FFI layer surfaces as absent (§8).

---

## 8. No-Null Guarantee Preservation

Bestie has no `null`, no `nil`, and no nullable pointer type. These concepts do not exist in the language. A `ptr<T>` is never the zero address (`core/memory.md` §8.7); a pointer that may be missing is `ptr<T> ?`.

C APIs routinely return nullable pointers. At the FFI boundary, Bestie maps them to `ptr<T> ?`:

```bestie
// C: char* getenv(const char* name);  — may return NULL
foreign fun getenv(name: ptr<const byte>): ptr<byte> ?
```

`ptr<T> ?` is one word and stores absent as the zero address (`core/memory-layout.md` §11), so the mapping costs nothing — the bits cross unchanged:
- C `NULL` (zero address) ↔ absent
- Any non-zero C pointer ↔ present

The same holds inside data. A `@repr(C)` field that C may set to `NULL` is declared `ptr<T> ?` and keeps C's layout: one pointer, no tag byte.

The caller handles the result like any other `T ?`:

```bestie
val own key = try toCStr("PATH")
defer key.free()

if (val p = getenv(key[0].address())) {
    val own value = try fromCStr(p)
    defer value.free()
    use(value)
}
```

**`null` is not a keyword, a type, a value, or a literal in Bestie.** It cannot appear anywhere in Bestie source code. Any C function that may return `NULL` must be declared with `ptr<T> ?` as its return type — the compiler rejects a bare `ptr<T>` return for known-nullable C functions. A declaration that says `ptr<T>` where C can produce `NULL` breaks the never-zero rule, as any wrong `foreign` type breaks the program; `bestie bind` (`tools/tools.md` §9) declares every C pointer it cannot prove non-null as `ptr<T> ?`.

No implicit null propagation is possible because null does not exist to propagate.

---

## 9. Callbacks and Function Pointers

Callbacks are supported **without environment closures**. A C function pointer is `foreign fn(P) -> R`: one word, a code address with the C calling convention (`core/fp.md` §6.6). The function-type spelling is core's — there is no separate FFI syntax for it.

### 9.1 Plain Callbacks

```bestie
foreign fun atexit(handler: foreign fn() -> void): int32
foreign fun signal(sig: int32, handler: foreign fn(int32) -> void): foreign fn(int32) -> void ?

fun flushLogs() { ... }
atexit(flushLogs)
```

Rules:

* A named function, local function, non-capturing lambda, or unbound method reference converts to `foreign fn` when every parameter and the return type are C-representable (§5). The compiler emits a C-ABI entry point for it; no exported symbol is created.
* A capturing lambda does not convert — it has no single code address. Use a context callback (§9.2).
* A C function pointer that may be `NULL` is `foreign fn(P) -> R ?` (§8).
* Other calling conventions take the ABI tags of §4.2: `foreign(system) fn(...)` is a Windows `CALLBACK`.
* No allocation, no trampolines on the stack, no run-time code generation.
* **C may call back on a thread that Bestie did not start.** The callback then runs like the body of a new thread: `threadlocal` values start fresh, there are no fibers to wait for, and everything it touches must be safe to share (`core/concurrency.md` §4). The compiler cannot see this, so the binding should say which thread a callback comes from.
* A panic in a callback ends the process, as in any function that C calls (§4.3).

### 9.2 Context Callbacks — the `void* user_data` Pattern

Most C APIs that take a callback also take a `void*` that they pass back to it, so the callback can reach the caller's data. Bestie binds that pair to **one** parameter: a capturing callable.

The declaration states the C shape, and marks the context argument in both places with `@context`:

```bestie
foreign fun qsort_r(
    base: ptr<byte>, count: int, size: int,
    compare: foreign fn(ptr<const byte>, ptr<const byte>, @context ptr<byte>) -> int32,
    @context(compare) arg: ptr<byte>
): void
```

At the call, the program passes any callable of the remaining shape, and omits the context argument:

```bestie
val key = sortKey
qsort_r(rows[0].address().cast<byte>(), rows.length, strideOf(Row),
        [key](a, b) => compareBy(key, a.cast<Row>(), b.cast<Row>()))
```

What the compiler emits is what a C programmer writes by hand:

* The callable is converted to a `fn[]` view — the lambda's captures stay in the caller's frame (`core/fp.md` §6.4).
* One **static C-ABI trampoline** per `@context` declaration takes the C arguments, reads the view through the context pointer, and calls it.
* The trampoline is passed as `compare`, and the address of the view as `arg`.

Rules:

* A `@context` parameter of the callback must be pointer-sized; the matching `@context(name)` parameter of the function supplies it. Each callback has at most one context.
* The callable is a **view**, so the binding is valid only for C functions that **do not keep the callback after they return** — `qsort_r`, `bsearch_s`, iteration and visitor functions. The binding author asserts this, as with every other fact in a `foreign` declaration.
* The program may still call the function with an explicit `foreign fn` and an explicit context: passing both arguments disables the conversion.

### 9.3 Retained Callbacks

A C library that stores a callback and calls it later — an event loop, a logger hook — outlives any view. The program owns the context and passes it explicitly:

```bestie
foreign fun uv_timer_start(timer: ptr<UvTimer>, cb: foreign fn(ptr<UvTimer>) -> void,
                           timeout: uint64, repeat: uint64): int32

fun onTick(t: ptr<UvTimer>) {
    val app = t.val.data.cast<App>()       // the context the program stored on the handle
    app.val.tick()
}
uv_timer_start(timer, onTick, 0, 16)
```

The context's lifetime is the program's responsibility, exactly as in C. A `Closure` from `bestie.lib.functional` can serve as that context when callbacks of different types share one slot (`lib/functional.md`).

---

## 10. Error Handling

Foreign functions do not throw and do not return error unions. C reports failure in one of three ways, and each is translated **explicitly at the binding**, never automatically:

```bestie
errors ForeignError {
    AllocationFailed,
    InteriorNul,        // a str containing NUL cannot become a C string
    InvalidUtf8,        // a C string was not valid UTF-8
    NullReturn,         // a documented-non-null pointer came back null
    ErrorCode,          // the callee reported failure through its own convention
    LibraryNotFound,    // openLibrary could not load the file (§11.2)
    SymbolNotFound      // the library has no such symbol (§11.2)
}
```

**Sentinel return** — the C function returns a value that means failure, and often leaves the reason in `errno`:

```bestie
import bestie.api.foreign.c
import bestie.api.foreign.posix

foreign fun open(path: ptr<const byte>, flags: c.int, ...): c.int

errors OpenError { NotFound, NoAccess, Failed }

fun openFile(path: str): c.int ! (OpenError | ForeignError) {
    val own name = try toCStr(path)
    defer name.free()

    val fd = open(name[0].address(), posix.O_RDONLY)
    if (fd >= 0) { return fd }

    switch (c.errno()) {
        case posix.ENOENT => return OpenError.NotFound
        case posix.EACCES => return OpenError.NoAccess
        case _            => return OpenError.Failed
    }
}
```

`c.errno(): c.int` is the `errno` of the current thread. Read it directly after the call that failed: any other call may change it, `defer` included. The compiler never places a call of its own between a foreign call and a `c.errno()` that follows it. On Windows, `win32.lastError()` does the same for `GetLastError`.

**Out parameter** — the C function writes the result through a pointer and returns a status:

```bestie
foreign fun parse(input: ptr<const byte>, out: ptr<int32>): int32

fun parseValue(s: str): int32 ! ForeignError {
    val own text = try toCStr(s)
    defer text.free()

    var result: int32 = 0
    val status = parse(text[0].address(), result.address())
    if (status != 0) { return ForeignError.ErrorCode }
    return result
}
```

**Nullable return** — handled by `ptr<T> ?` (§8), with no manual check needed.

Bestie does **not** reinterpret foreign errors. A C `errno` is not translated into an `OsError`, and a library's error codes are not mapped onto a Bestie error set on your behalf — the binding author decides what each code means, because only they know.

---

## 11. Linking and Loading Native Libraries

### 11.1 Link-Time — Declared by the Project

A `foreign fun` declaration names a symbol, not a library. **Which library provides it is a build decision**, declared once in `bestie-project.toml` (`tools/package-manager.md` §4.6):

```toml
[native]
links = [
  { name = "ssl",    kind = "dynamic" },               # -lssl
  { name = "z",      kind = "static", search = "vendor/zlib/lib" },
  { name = "Cocoa",  kind = "framework", when = "target.os == 'macos'" },
]
```

* `kind` is `dynamic`, `static`, or `framework` (macOS). There is no default: the choice decides what must be present on the machine that runs the program, so it is written.
* `when` uses the same compile-time `target.*` constants as the language's `when` (`core/constants.md`).
* A dependency's `[native]` links propagate to the final artifact and are listed by `bestie tree --native`, so a program never links a system library nobody can see.

Keeping library names out of source means one `foreign fun` declaration serves every platform where the symbol lives in a differently named library.

### 11.2 Run-Time — Explicit Loading

Loading a library while the program runs — plugins, optional acceleration, a driver chosen by configuration — is explicit. It is never what `foreign fun` does.

```bestie
class Library {
    fun <F> symbol(name: str): F ! ForeignError    // F is a foreign fn(...) -> ... type
    fun close(own this): void
}

fun openLibrary(path: Path): own Library ! ForeignError
```

```bestie
val own lib = try openLibrary(Path.new("./plugins/libresize.so"))
defer lib.close()

val resize = try lib.symbol<foreign fn(ptr<byte>, int32, int32) -> int32>("resize_image")
val status = resize(pixels, 640, 480)
```

Rules:

* `symbol<F>` trusts that the symbol has type `F` — a shared library carries no type information. It is the FFI boundary, with the same responsibility as a `foreign fun` declaration.
* A symbol must not be called after `close()`. `close()` consumes the library, so it is visible and happens once, but the symbol is a raw `foreign fn`, so the rule is the programmer's — exactly as for any pointer into freed memory.
* `symbol<F>` on a data symbol is not supported; `F` must be a `foreign fn` type.
* Errors are `ForeignError.LibraryNotFound` and `ForeignError.SymbolNotFound`.
* A Bestie `dynlib` loaded this way is used through its `export(c)` functions only (§4.3). Two Bestie libraries in one process each contain their own copy of the standard library; no Bestie object, allocation, or panic crosses between them.

---

## 12. Platform-Specific Extensions

Platform-specific bindings must live under:

```text
bestie.api.foreign.<platform>
```

Examples:

```text
bestie.api.foreign.posix
bestie.api.foreign.win32
```

They must not alter core semantics.

---

## 13. Relationship to Other APIs

| API               | Responsibility            |
| ----------------- | ------------------------- |
| Core language     | Safety, ownership, ptr<T> |
| `bestie.api.memory`  | MMIO, memory regions      |
| `bestie.api.os`      | OS abstractions           |
| `bestie.api.foreign` | ABI interoperability      |

---

## 14. Intentional Restrictions

This API intentionally avoids:

* Loading a library or looking up a symbol that the program did not ask for (§11.2)
* Bindings generated while compiling: `bestie bind` writes them as source that you can read
* Translating C's errors on its own (§10)
* Language-level unsafe blocks

Unsafe power is available — **only explicitly and locally**.

---

## 15. Summary

`bestie.api.foreign` is:

* Explicit
* Minimal
* ABI-focused
* Safety-preserving

It exists to **connect Bestie to the real world**, not to dilute its principles.
