# Bestie — Error Handling

This document defines **how Bestie handles errors and failures**.

Bestie has two and only two failure paths:

* **`!` error returns** — for expected, recoverable failures. Compile-time typed values. Zero runtime cost.
* **Panics** — for invariant violations and unrecoverable faults. Terminate the program. Cannot be caught.

There is no `throw`, no exception hierarchy, and no runtime exception unwinding machinery.
`catch` exists only as an **inline operator on `!` values**, following Zig-style error handling. It is not an exception mechanism.

---

## 1. Design Goals

1. **Compile-time when possible** — all recoverable error types are known and checked at compile time.
2. **Explicit** — errors are visible at every call site. No hidden propagation.
3. **Zero cost** — errors are integer-tag values. No allocation, no stack walk, no unwinding.
4. **No surprises** — a panic terminates. An error return must be handled. Nothing is silent.

**Golden Rule:** If a failure can be represented as a typed value, it must use `!`. If a failure represents a violated invariant, it is a panic.

---

## 2. Error Returns (`!`)

`!` is the sole mechanism for expected, recoverable failures.

### 2.1 Error Sets

Errors are declared as lightweight named sets — not classes, no heap allocation:

```bestie
errors ParseError {
    InvalidFormat,
    Overflow,
    UnexpectedEnd
}

errors IoError {
    NotFound,
    PermissionDenied,
    Interrupted
}
```

* Tag-only, like enums
* Compile-time closed set
* Zero allocation — errors are integer tags
* Exhaustively matchable in `switch`

---

### 2.2 Function Signatures

`!` is postfix on the return type, mirroring `?`:

```bestie
fun parse(s: str): int ! ParseError         // returns int or ParseError
fun readFile(path: str): own str ! IoError  // returns the text or IoError
fun process(s: str): void !                  // error type inferred from body
```

A function returning `T ! E` either produces a `T` or an error value from set `E`.

---

### 2.3 Propagation with `try`

`try` unwraps the success value or immediately returns the error to the caller.
The caller must also declare `!` — propagation is always visible at the call site.

```bestie
fun run(): void ! {
    val n = try parse("123")   // propagates ParseError up if it fails
    print(n)
}
```

* No hidden propagation
* Every `try` is visible in source
* Compiler enforces the caller also declares `!`

---

### 2.4 Inline Recovery with `catch`

```bestie
val n = parse("123") catch 0

val n = parse("123") catch |e| switch (e) {
    case ParseError.InvalidFormat => -1
    case ParseError.Overflow      => -2
    case ParseError.UnexpectedEnd => -3
}
```

* `catch` handles only `!` error returns
* **Write `try` or `catch`, never both on one call.** `try` sends the error to the caller; `catch` handles it here. `try f() catch …` would leave `catch` nothing to handle, so it is a compile-time error (`lang.md` §15.2)
* `catch` produces the fallback value inline
* Recovery remains explicit and local to the expression
* No allocation, no unwinding

---

### 2.5 Returning Errors Explicitly

```bestie
fun divide(a: int, b: int): int ! MathError {
    if (b == 0) {
        return MathError.DivisionByZero
    }
    return a / b
}
```

---

### 2.6 Exhaustive Matching

Error sets are closed and can be exhaustively matched in a `switch`:

```bestie
switch (err) {
    case ParseError.InvalidFormat => print("bad format")
    case ParseError.Overflow      => print("overflow")
    case ParseError.UnexpectedEnd => print("truncated")
}
```

The compiler enforces exhaustiveness — missing variants are compile-time errors.

---

## 3. Error Set Composition

Error sets are **composable at compile time**. Multiple error sets can be combined into a larger set — either named or anonymous. The compiler verifies composition at every `try` call site.

---

### 3.1 Named Error Set Union

A named error set can be declared as the union of existing sets:

```bestie
errors FileError = ParseError | IoError
```

`FileError` is a new flat error set whose variants are the union of all variants from `ParseError` and `IoError`. At runtime it is an integer tag — same representation as any other error set, just with more variants (§3.6).

**A variant keeps the name of the set that declared it.** In a `FileError`, the variant is still `ParseError.InvalidFormat`, never `FileError.InvalidFormat`. Two sets may therefore use the same word: `ParseError.Overflow` and `MathError.Overflow` are two different errors, also inside a union of both.

Named unions can chain:

```bestie
errors AppError = FileError | NetworkError | AuthError
```

No nesting at runtime. `AppError` is always a flat set of integer tags.

---

### 3.2 Anonymous Union in Function Signatures

When a function can fail with errors from multiple sets, the union is written inline:

```bestie
fun process(path: str): int ! (ParseError | IoError)
```

Anonymous unions follow the same rules as named ones — flat, compact, exhaustively matchable. They are not a separate type from a named equivalent; `ParseError | IoError` and `FileError` (if declared identically) are structurally identical.

---

### 3.3 Subset Propagation — `try` Across Error Types

`try` works across error set boundaries when the callee's error type is a **subset** of the caller's error type. The compiler verifies this statically. No explicit conversion, no runtime cost: an error has the same number in every set (§3.6), so the tag is passed on unchanged.

```bestie
errors FileError = ParseError | IoError

fun loadConfig(path: str): Config ! FileError {
    val own raw = try readFile(path)  // readFile returns ! IoError  — IoError ⊆ FileError ✅
    defer raw.free()                  // the text is needed only here, also when parse fails
    val cfg = try parse(raw)          // parse returns ! ParseError — ParseError ⊆ FileError ✅
    return cfg
}
```

The compiler checks: is every variant in the callee's error set present in the caller's declared error set? If yes, `try` compiles to a direct propagation — one branch, zero overhead.

If the callee's error type is **not** a subset, the compiler rejects the bare `try` and requires explicit handling (see §3.4).

---

### 3.4 Explicit Error Mapping

When a callee's error type is not a subset of the caller's declared error type, the error must be explicitly converted at the call site:

```bestie
errors AppError { ConfigBad, NetworkDown, AuthFailed }

fun start(): void ! AppError {
    // IoError is not a subset of AppError — must map
    val cfg = loadConfig("app.toml") catch |e| return AppError.ConfigBad

    // NetworkError is not a subset of AppError — map per variant
    connect() catch |e| switch (e) {
        case NetworkError.Timeout    => return AppError.NetworkDown
        case NetworkError.Refused    => return AppError.NetworkDown
        case NetworkError.AuthFailed => return AppError.AuthFailed
    }
}
```

There is no implicit coercion between unrelated error sets. Every boundary crossing is visible in source.

---

### 3.5 Inferred Error Type (`!` without a set)

A function declared with bare `!` (no named set) has its error type **inferred by the compiler** from the body:

```bestie
fun run(): void ! {
    val n = try parse("123")      // contributes ParseError
    val own f = try readFile("x.txt") // contributes IoError
    defer f.free()
    // inferred return type: void ! (ParseError | IoError)
}
```

The inferred type is the union of all error sets reachable via `try` in the body. It is resolved at compile time and written into the compiled signature — callers see the full concrete type.

Bare `!` is a convenience for functions where enumerating the full union upfront would be verbose. It does not weaken exhaustiveness or type safety — callers still see and handle the full set.

---

### 3.6 ABI — How `!` Returns Are Represented

A function returning `T ! E` uses a **register pair** on all targets:

| Register | Content on success | Content on error |
| -------- | ------------------ | ---------------- |
| Return register(s) | The `T` value | Undefined |
| Error register | `0` (no error) | Error tag (non-zero) |

**The error register is the first integer return register that the value does not use.** Functions called only from Bestie use Bestie's own convention, which has more return registers than C's, so the value and the error always have room side by side:

| Value | x86-64: value · error | ARM64: value · error |
| ----- | --------------------- | -------------------- |
| `void` | none · `rax` | none · `x0` |
| One word: `int`, `ptr<T>`, an object | `rax` · `rdx` | `x0` · `x1` |
| Two words: `str`, `slice<T>`, `int128` | `rax`, `rdx` · `rcx` | `x0`, `x1` · `x2` |
| Three or four words | `rax`, `rdx`, `rcx`, `rsi` · `rdi` | `x0`–`x3` · `x4` |
| Up to four floats | from `xmm0` · `rax` | from `v0` · `x0` |
| A `simd` value of up to four vector registers | from `xmm0` · `rax` | from `v0` · `x0` |
| Larger | the caller's result slot · `rax` | the caller's result slot · `x0` |

In the last row the caller passes the address of a result slot, and the callee writes only a successful `T` into it.

**Every error has one number in the whole program.** The compiler knows all error sets, because Bestie compiles whole programs, and gives each declared variant its own `uint16`. `0` means no error. That is why an error can move into a larger set with no conversion (§3.3): `ParseError.Overflow` has the same number in `ParseError`, in `FileError`, and in an inferred union.

* An error set is therefore two bytes wherever it is stored, however few variants it has. This is the one exception to the smallest-tag rule of `lang.md` §6.3, and it costs nothing in a register.
* The numbers may change with every build. Do not store or send them: write an `enum … as T` with fixed values for that.
* More than 65,535 error variants in one program is a compile-time error.

**Zero overhead on the success path:** checking the error register against zero is a single comparison the branch predictor learns immediately. No allocation, no stack walk, no heap touch.

---

## 4. Panics — Unrecoverable Faults

A panic represents a **violated invariant**. The program cannot recover meaningfully. Panics terminate execution.

**Panics cannot be caught.** There is no mechanism to intercept them.

### 4.1 Sources of Panics

* Integer division or remainder by zero, and a shift by a negative count or by the full width or more (`lang.md` §22.4)
* Signed integer overflow, in `debug` and `safe` builds (`lang.md` §22.2)
* Stack overflow
* Memory allocation failure (when allocation is not fallible)
* Out-of-bounds index access (when not statically provable safe)
* Explicit `panic()` call
* Failed `assert()`
* Failed downcast, `s as Circle` on an object of another type (`oop.md` §5.2)

### 4.2 Behavior by Build Mode

| Build mode | Panic behavior                            |
| ---------- | ----------------------------------------- |
| `debug`    | Trap with message and source location     |
| `release`  | Terminate immediately (minimal overhead)  |
| `safe`     | Trap with message (release speed + checks)|

Build mode is selected by the toolchain; see `core/lang.md` §22.2. How much a panic reports before it ends the program is the profile's `panic-info` setting: by default the message and location in `debug` and `safe`, and the location alone in `release` (`tools/package-manager.md` §4.7).

On a **freestanding** target there is no process to terminate: a panic calls the program's `@panicHandler`, which every freestanding program must provide (`freestanding.md` §3.3). A hosted program may provide one too, to record a crash before it ends. In no case does a panic unwind — Bestie emits no unwind tables (`freestanding.md` §10.4).

### 4.3 Explicit Panic

```bestie
panic("unreachable state reached")
```

### 4.4 Divergence and `never`

Some expressions cannot complete. `panic()` is one; so are `return`, `break`, and `continue`. An expression that provably does not complete **satisfies any expected type**, because it never produces a value for the type to describe:

```bestie
val port = config.port ?: panic("no port configured")   // port: int
val mode = if (ok) Mode.Fast else panic("unreachable")        // mode: Mode
```

Neither `panic` nor the surrounding branch needs a cast, and neither is a special case in the type checker — the branch simply contributes no type to the result.

**`never` is the return type of a function that does not return.** It is an ordinary prelude type name (`lang.md` §3.1.4), not a keyword:

```bestie
fun panic(message: str): never
fun exit(code: int): never              // bestie.api.os
```

Rules:

* A function declared `: never` must not have a reachable path that returns. The compiler rejects one that does.
* A call to a `never` function is a diverging expression, so it satisfies any expected type exactly as `panic` does.
* Statements after a diverging expression in the same block are **unreachable and a compile-time error**, matching the rule for `break` and `continue` (`lang.md` §13.6).
* **`T ! never` is `T`.** As an error set, `never` is the empty one: no error can occur, so there is nothing to handle. Generic code that is written for any `E` still says `try`, and it compiles to nothing when `E` is `never`.
* `never` cannot be written as a parameter type or a field type, and it can be a generic argument in one case only: for a parameter that the declaration uses only as an error set, like `E` in `Stream<T, E>`. There is no value of type `never`, so a binding of that type could never be initialized. `void` is different: it has one value, and it is a valid type argument (`types.md` §8.5).

This is what lets a library express process termination without the compiler having to special-case its name. `bestie.api.os.exit` is an ordinary function; the type says it does not come back.

---

### 4.5 Assertions

```bestie
assert(x > 0)                          // panics if false
assert(x > 0, "x must be positive")   // panics with message
```

Assertions are active in `debug` and `safe` builds, elided in `release`.

---

## 5. Resource Cleanup — `defer`

`defer` replaces `finally` — and works for all scope exits, not just error paths.

See `lang.md` §23 for the full specification of `defer` and `errdefer`.

```bestie
fun readConfig(path: str): own str ! IoError {
    val own f = try openFile(path)
    defer f.close()              // runs on every exit path
    return try f.readAll()
}
```

**`errdefer` runs only when the scope is left with an error.** Use it for an object that is built here and handed on: on success the caller gets it, and on failure it is freed (`lang.md` §23.5):

```bestie
fun connect(cfg: ptr<const Config>): own Session ! NetError {
    val own s = Session.new(cfg)
    errdefer s.freeDeep()        // only if one of the next two lines fails
    try s.handshake()
    try s.login()
    return s
}
```

---

## 6. Integration with Core Return Types

| Mechanism | When to use | Layer |
| --------- | ----------- | ----- |
| `T ?` | Function return, parameter, or field that may be absent | **Core syntax** |
| `T ! E` | Recoverable failure with a typed reason | **Core syntax** |
| `panic()` | Violated invariant — no recovery possible | Core |

`T ?` is absence. `T ! E` is success-or-error. There are exactly two, each with exactly one spelling — no named `option<T>` / `result<T,E>` aliases, and nothing to import.

Matching a failure matches the **error set** directly inside a `catch` (§3.4); absence is unwrapped with `if`-let or `?:` (`absence.md` §3). Neither has constructors to destructure.

See `absence.md` and `types.md` §8.4.

---

## 7. Compiler Enforcement

1. `!` error sets are **closed** — only declared variants are valid.
2. `try` requires the enclosing function to also declare `!`.
3. Unhandled `!` errors are **compile-time errors**. The one place an error may leave the program is `main`, which prints its name and ends with exit code `1` (`lang.md` §11.2).
4. Error set exhaustiveness in `switch` is **compile-time enforced**.
5. Panics are **not catchable** — no mechanism exists to intercept them.
6. `assert()` conditions are **compile-time evaluated when possible**.
7. `try` across error set boundaries is valid only when the callee's set is a **subset** of the caller's declared set — verified at compile time.
8. Bare `!` inferred types are resolved fully at compile time — the inferred type is concrete and visible in the compiled signature.
9. Named error set unions (`errors A = B | C`) are resolved at compile time to a flat set of variants — no runtime nesting.

---

## 8. What Bestie Deliberately Avoids

* `throw` and exception hierarchies
* Exception-style runtime catching
* Runtime exception unwinding machinery
* Unchecked exceptions — every `!` must be handled or propagated
* Hidden propagation — every `try` is visible at the call site
* Recoverable system faults modeled as hidden runtime traps

---

## 9. Summary

* `!` handles all recoverable failures — explicit, typed, zero-cost, compile-time checked.
* Panics handle all invariant violations — uncatchable, terminate.
* `defer` handles cleanup on every exit path, and `errdefer` on failure only.

Nothing is hidden. Nothing propagates silently. Nothing allocates unexpectedly.
