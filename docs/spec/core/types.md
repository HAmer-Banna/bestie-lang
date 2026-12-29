# Bestie Core Types

This document defines the **programmer-facing surface** of Bestie's built-in core types.
It answers questions such as:

* Which types are built into the language?
* Which operators are valid on them?
* Which methods appear directly on values such as `5`, `'A'`, `"hello"`, or `0..10`?

Bestie core types behave like **zero-cost value classes** from the programmer's point of view:

```bestie
val a: int64   = 5.toInt64()
val b: float64 = 5.toFloat64()
val c: int32   = 'A'.toInt32()
```

These method calls do **not** imply heap allocation, object headers, or runtime dispatch.
They are compile-time known operations lowered directly by the compiler. The one exception says so in its type: `toStr()` builds text, so it returns an `own str` (§3).

`ptr<T>` is intentionally excluded from this document.
Raw pointer semantics are defined in `memory.md`.

---

## 1. Design Principles

Core type operations follow these rules:

* Built-in types are always available without import
* Methods on built-in value types are statically resolved
* No implicit numeric widening or narrowing exists
* Conversion is always explicit
* Operators never hide allocation
* Higher-level domain behavior belongs in `lib`, not in core

As a result, core methods are intentionally small, predictable, and close to the machine model.

---

## 2. Primitive Numeric Types

Bestie includes these primitive numeric families:

| Family | Types |
| ------ | ----- |
| Signed integers | `int8`, `int16`, `int32`, `int64`, `int128`, `int` |
| Unsigned integers | `uint8`, `uint16`, `uint32`, `uint64`, `uint128`, `uint` |
| Byte alias | `byte` (`uint8`) |
| Floating point | `float16`, `float32`, `float64`, `float`; `bfloat16` for storage only (§2.4) |

`int` and `uint` are pointer-sized; `float` is the target's natural float, `float64` on every current mainstream target (`lang.md` §5.1). There are no width modifiers such as `long` or `short` — every other name states its width.

All numeric primitives are **value types**.
They copy by value, have deterministic layout, and require no deallocation.

### 2.1 Common Numeric Conversions

All numeric types support explicit conversion methods.
Method naming follows the target type:

* `toInt8()`, `toInt16()`, `toInt32()`, `toInt64()`, `toInt128()`, `toInt()`
* `toUInt8()`, `toUInt16()`, `toUInt32()`, `toUInt64()`, `toUInt128()`, `toUInt()`
* `toFloat16()`, `toFloat32()`, `toFloat64()`, `toFloat()`
* `toByte()` when converting to the `byte` alias
* `toStr()` for textual conversion — an `own str`, on every type (§3)

Rules:

**The type of a conversion says whether it can fail.** One that always has a result gives a plain `T`. One that may have none gives `T ! RangeError`, and is handled with `try` or `catch` like any error:

| From → to | Type of the result | Meaning |
| --------- | ------------------ | ------- |
| Integer → an integer type that holds every value of it (`int8` → `int32`, `uint8` → `int16`) | `T` | Exact |
| Integer → any other integer type (`int32` → `int8`, `int32` → `uint32`, `uint32` → `int32`) | `T ! RangeError` | Exact, or an error |
| Integer → float | `T` | The nearest value; a tie goes to the even one. Exact when it fits |
| Float → a wider float | `T` | Exact |
| Float → a narrower float | `T` | The nearest value. Too large gives an infinity; NaN stays NaN |
| Float → integer | `T ! RangeError` | Rounds toward zero, as C does. NaN, an infinity, or a value outside the type is an error |
| `char` → `int32`, `uint32`, or a wider integer | `T` | The Unicode scalar value |
| Integer → `char`, `n as char` | `char ! RangeError` | An error for a surrogate, or above `0x10FFFF` |

```bestie
val a: int64 = 5.toInt64()             // exact
val own b    = 5.toStr()               // own str
val c = try userInput.toUInt8()        // userInput is an int: may not fit
val d = 1e10.toInt32() catch int32.MAX // too large for int32
val e = 300 as uint8                   // ❌ compile-time error: a constant is checked now
```

* Method syntax and `as` are two spellings of the same conversion: `n.toUInt8()` and `n as uint8` have the same type and the same check.
* **A constant is converted at compile time.** The result is a plain `T`, and a value that does not fit is a compile-time error.
* **`int` and `uint` count as 32 or 64 bits wide, whatever the target.** `int32` → `int` and `int` → `int64` always fit; `int64` → `int` may not, so it has the error form on every target. Code that compiles on one target therefore compiles on all of them, and on a 64-bit target the check costs nothing.
* A value with a known range (`lang.md` §6.2) that fits the target type needs no check: a `Port` converts to `int32` as a plain `int32`. The `length` of an array or a slice, and `byteSize()`, are never negative, so `buf.length as uint` is a plain `uint`.
* `@trusted` removes the check, and a value that does not fit is then undefined behavior.

**Keeping the low bits — `truncateTo<T>()`.** Hashing, serialization, and device registers often need the low bits of a number, whatever the rest holds. That is a different operation with its own name:

```bestie
val low  = hash.truncateTo<uint32>()       // the low 32 bits of a uint64
val bits = (-1 as int32).truncateTo<uint32>()   // 0xFFFF_FFFF — same width: the same bits
```

`x.truncateTo<T>()` works from any integer type to an integer type of the same or a smaller width. It never fails, needs no `try`, and is at most one instruction. To a wider type it is a compile-time error, because there is nothing to drop.

---

### 2.2 Signed Integers

Signed integer types are:

* `int8`
* `int16`
* `int32`
* `int64`
* `int128`
* `int` (pointer-sized)

#### Operators

Signed integers support:

* Arithmetic: `+`, `-`, `*`, `/`, `%`
* Unary negation: `-x`
* Comparisons: `==`, `!=`, `<`, `<=`, `>`, `>=`
* Bitwise operations: `&`, `|`, `^`, `~`, `<<`, `>>`
* Compound assignment: `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`

#### Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `toStr()` | `own str` | Decimal text by default |
| `toInt8()` … `toFloat64()` | target type | Explicit conversion (§2.1) |

Arithmetic and bit helpers (`abs`, `sign`, `isZero`, `countOnes`, `leadingZeros`, `trailingZeros`, …) are extension functions in `bestie.lib.math` — see §2.7.

Example:

```bestie
val n: int = -42
val own s = n.toStr()      // core
val big = n.toInt64()      // core
```

#### 128-bit integers

`int128` and `uint128` are 16 bytes, aligned to 16 — the layout of C's `__int128` on x86-64 and AArch64. They exist for the work that overflows 64 bits in the middle: a full 64 × 64 → 128 multiply in hashing, random number generators, and cryptography; fixed-point money whose products exceed `int64`; UUIDs, IPv6 addresses, and 128-bit bitsets.

```bestie
fun mulHigh(a: uint64, b: uint64): uint64 {
    val wide = a.toUInt128() * b.toUInt128()     // one `mul` on x86-64: rdx:rax
    return (wide >> 64).truncateTo<uint64>()
}
```

* They have every operator and conversion of the other integers. Overflow follows the same rules (`lang.md` §22).
* On 64-bit targets they live in register pairs. Addition, subtraction, comparison, shifts, and bitwise operations are a few instructions; multiplication of two widened 64-bit values is one. Division and remainder call a compiler support routine (`freestanding.md` §10.5), as C's `__int128` does.
* On 32-bit targets every operation is a support routine or a short instruction sequence. The type is the same; the cost is the target's.
* `Atomic<T>` does not accept them: they are wider than a machine word (`lib/concurrency.md` §5).
* At the C boundary, `int128` is `__int128` and `uint128` is `unsigned __int128` on the targets whose C compilers define them (`api/foreign.md` §5.1).

---

### 2.3 Unsigned Integers and `byte`

Unsigned integer types are:

* `uint8`
* `uint16`
* `uint32`
* `uint64`
* `uint128` (§2.2, *128-bit integers*)
* `uint` (pointer-sized)
* `byte` (`uint8`)

`byte` is the idiomatic spelling when the value represents raw binary data rather than a small number.

#### Operators

Unsigned integers support:

* Arithmetic: `+`, `-`, `*`, `/`, `%`
* Comparisons: `==`, `!=`, `<`, `<=`, `>`, `>=`
* Bitwise operations: `&`, `|`, `^`, `~`, `<<`, `>>`
* Compound assignment forms of the above

#### Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `toStr()` | `own str` | Decimal text by default |
| `toUInt8()` … `toFloat64()` | target type | Explicit conversion (§2.1) |

Bit helpers live in `bestie.lib.math` — see §2.7.

Example:

```bestie
val raw: byte = 0x41
val own text = raw.toStr() // core
```

---

### 2.4 Floating-Point Types

Floating-point types are:

* `float16` — IEEE 754 binary16
* `float32` — binary32
* `float64` — binary64
* `float` — the target's natural float, `float64` on every current mainstream target (`lang.md` §5.1)

All use IEEE 754 semantics.

#### Operators

Floating-point values support:

* Arithmetic: `+`, `-`, `*`, `/`
* Unary negation: `-x`
* Comparisons: `==`, `!=`, `<`, `<=`, `>`, `>=`
* Compound assignment: `+=`, `-=`, `*=`, `/=`

#### Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `toStr()` | `own str` | Explicit textual conversion |
| `toFloat32()` / `toFloat64()` / `toInt*()` | target type | Explicit conversion (§2.1) |
| `isNaN()` | `bool` | IEEE 754 NaN check |
| `isInfinite()` | `bool` | Positive or negative infinity |
| `isFinite()` | `bool` | True when neither NaN nor infinity |

The three classification predicates stay in core because `core/constants.md` §3.2 makes them normative: `T.NAN` is never equal to itself, so `.isNaN()` — not `== float64.NAN` — is the *only* correct test, and core must supply the operation it mandates.

#### Comparing floats

The operators follow IEEE 754 and compile to one machine comparison. A NaN is not less than, greater than, or equal to anything, so `<`, `<=`, `>`, `>=`, and `==` give `false` when either side is NaN, and `!=` gives `true`.

Sorting and searching need more: a **total order**, in which any two values can be placed. That is what `compareTo` promises (`lib/utils.md` §4), so for floats it is defined separately:

* Numbers are ordered as usual, with the infinities at the two ends.
* `-0.0` and `0.0` are equal.
* **NaN comes after every number**, and all NaNs are equal to each other.

```bestie
a < b                              // the machine comparison
a.compareTo(b.address()) < 0       // the total order
```

This holds in generic code too: with `T = float64`, `a < b` is still the machine comparison. An algorithm whose correctness needs a total order, such as `sort`, calls `compareTo`. For every other primitive type the two are the same instructions.

Rounding and sign helpers (`abs`, `floor`, `ceil`, `round`, `trunc`) are extension functions in `bestie.lib.math` — see §2.7 — alongside `sqrt`, `pow`, trigonometry, and linear algebra.

#### `float16`

Half precision halves the memory and bandwidth of `float32` where 11 bits of precision are enough: model weights and activations in ML inference, vertex and texture data in graphics, audio buffers.

* 2 bytes, aligned to 2. It has every operator, method, and constant of the other float types (`constants.md` §3).
* **Results are identical on every target.** Where the hardware computes in binary16 (ARM64, x86-64 with AVX-512 FP16), each operation is one instruction. Elsewhere the compiler converts to `float32` (one instruction with x86-64 F16C), computes, and rounds back — and for `+`, `-`, `*`, `/`, and square root that gives exactly the correctly rounded binary16 result, so the value never depends on the target.
* Conversions follow §2.1: `float16` → `float32` / `float64` is exact; the other direction rounds to the nearest value, as `float64` → `float32` does.
* At the C boundary, `float16` is `_Float16` (`api/foreign.md` §5.1).

#### `bfloat16`

The upper half of a `float32`: the same range, with 8 bits of precision instead of 24. Machine-learning models are stored in it. **It is a format for storing numbers, not for computing with them.**

```bestie
fun <const N: int> scaled(weights: simd<bfloat16>[N], k: float32): simd<bfloat16>[N] =
    (weights.toFloat32() * k).toBFloat16()
```

* 2 bytes, aligned to 2.
* `x.toFloat32()` is exact. `y.toBFloat16()` on a `float32` gives the nearest value, and a tie goes to the even one. Both exist on `simd` too (§5a.5), and `as` spells the same conversions. Any other type goes through `float32`.
* It has no operators, not even `==`, and no constants. Apart from the conversion, it has only `toStr()`. A constant is written `1.5 as bfloat16`.
* The CPUs' own `bfloat16` dot products round by rules of their own, so the compiler never uses them. They are available through `asm`.
* At the C boundary, `bfloat16` is `__bf16` (`api/foreign.md` §5.1).

#### Wider Floats

There is no `float128` or 80-bit float: few targets compute them in hardware, so arbitrary precision is a third-party package's job and exact decimals are `Decimal64` / `Decimal128` in `bestie.lib.math` (`lib/math.md` §4b), and C's `long double` exists only at the boundary (`api/foreign.md` §5.4).

---

### 2.5 `bool`

`bool` is a primitive logical value with exactly two states:

* `true`
* `false`

#### Operators

`bool` supports:

* Logical negation: `not`
* Logical conjunction: `and`
* Logical disjunction: `or`
* Equality and inequality: `==`, `!=`

`!`, `&&`, and `||` are not boolean operators. `!` is reserved for `T ! E` and overflow-trap (`+!`). See `lang.md` §15.

#### Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `toStr()` | `own str` | `"true"` or `"false"`. Constant text, so nothing is allocated |
| `toInt()` | `int` | `1` or `0` |

---

### 2.6 `char`

`char` is a 32-bit Unicode scalar value.
It is not a UTF-16 code unit and not a byte.

#### Operators

`char` supports:

* Equality and inequality: `==`, `!=`
* Ordering: `<`, `<=`, `>`, `>=`

#### Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `toStr()` | `own str` | Single-character string |
| `toInt32()` | `int32` | Unicode scalar value. For the other direction, `n as char`, see §2.1 |

Classification (`isAscii`, `isDigit`, `isLetter`, …) is provided by `bestie.lib.strings`. Text-shaping behavior such as locale-aware casing, normalization, and segmentation belongs there too.

---

### 2.7 Numeric Helpers Live in `bestie.lib.math`

Core keeps exactly two things on a numeric primitive:

* **Operators** — `+`, `-`, `*`, `/`, `%`, comparisons, bitwise, compound assignment. The compiler lowers these directly (`lang.md` §15).
* **Explicit conversions** — `toStr()`, `toInt64()`, `toFloat32()`, and the rest of §2.1. These are semantic: they are the method spelling of the `as` casting rules, and core owns casting.

Everything else — `abs`, `sign`, `isZero`, `countOnes`, `leadingZeros`, `trailingZeros`, `floor`, `ceil`, `round`, `trunc` — is an **extension function** in `bestie.lib.math`:

```bestie
import bestie.lib.math

val n: int = -42
val a = n.abs()                    // lib extension, reads as a method
val bits = 0xFF00_FF00.countOnes() // lib extension
```

This is the same split core already applies to `str` (§3): core `str` has `byteSize()`, `char(i)`, and `chars()`; `substring`, `split`, `trim`, and `toInt()` are lib extensions.

**Why:** these helpers are the part of the numeric surface that will keep growing — `rotateLeft`, `nextPowerOfTwo`, `copySign`, `clamp`, `saturatingAbs`. A programmer who does not know Bestie has `countOnes` has learned nothing wrong about the language; a programmer who does not know Bestie has `data class` has. Freezing the growable half into core would mean every future addition is a core release, for no gain: an extension function is statically resolved and monomorphized, so `n.abs()` compiles to exactly the same instruction either way (`fp.md` §11.2).

The **operators** are the part that must never move, and they stay.

---

## 3. `str`

`str` is Bestie's built-in UTF-8 string type. Text never changes once it exists. There are two ways to hold it, and the type says which:

| Type | What it is | Who frees the text |
| ---- | ---------- | ------------------ |
| `str` | A **view** of text that is stored somewhere else | Nobody, through this name |
| `own str` | The **owner** of the text | Whoever holds it (`memory.md` §5.1) |

Both are two words, a base and a length. `str` follows the view rules of `slice<T>` (§6), so the compiler checks that a view does not outlive its text.

```bestie
fun greet(name: str): own str = "Hello ${name}"    // a view in, new text out

val own msg = greet("Ada")       // we own the new text
defer msg.free()

val word = msg.take(5)           // str — a view of msg, nothing is copied
```

### Viewing and Owning

* **An `own str` is accepted wherever a `str` is expected.** The callee gets a view of it, and the owner keeps it.
* **The other direction is written out.** `s.toStr()` copies the text and returns an `own str`. It always allocates, and it is the only spelling for "a copy that I keep".
* **An `own str` is discharged like any owned value**: `free()`, `move`, or returning it. It has no parts, so `free()` and `freeDeep()` do the same.
* **New text needs an owner.** Binding it without `own` is a compile-time error:

```
error: 'name.toUpper()' returns new text that nobody owns — write 'val own upper = …'
```

| Place | Write |
| ----- | ----- |
| A parameter that is only read | `name: str` |
| A parameter that the callee keeps | `own name: str` |
| A field of a `class` or a `data class` | `own name: str` — a plain `str` there is a compile-time error (§6) |
| A field of a `value class` | `name: str` — the type is then a view |
| A payload of an `enum` | `Text(str)` makes the type a view; `Text(own str)` makes it move-only (`memory.md` §4.3) |
| An element of a collection | `List<own str>`, `Map<own str, int>`. Lookups take a `str`: `ages.get("ann")` |
| A return type | `str` for a view of a parameter or for constant text; `own str` for new text |

### Constant Text

A literal, and any other compile-time constant, is stored in the program itself and is never freed. That gives it two freedoms:

* **A `str` over it is valid everywhere**, so it can be returned, or bound at module level.
* **It can be used as an `own str`, with no copy and no allocation.** Its owner may call `free()` as usual, which does nothing. An `own str` marks constant text with one spare bit of its length, and `free()` tests that bit. Viewing it as a `str` clears the bit, so reading text costs nothing extra.

```bestie
class Server { own host: str; port: int }

val own a = Server.new(host: "localhost", port: 80)         // no allocation for the text
val own b = Server.new(host: input.toStr(), port: 80)       // a copy, because input is only a view

fun sizeName(n: int): own str = if (n == 0) "empty" else "${n} items"
```

### Building Text

* `+` and `"…${x}…"` give an `own str`. When every part is constant, the result is a constant too.
* **One expression allocates once.** `a + ": " + b` and `"${a}: ${b}"` add up the lengths, allocate, and copy each part. A number inside `${…}` is written straight into the result.
* `s += x` on an `own str` would lose the old text, so it is a leak error like any assignment over an owned value (`memory.md` §5.2.1). To build text in a loop, use `StringBuilder` (`lib/utils.md` §1).

### Text Built Inside a Call

New text is often needed only while one call runs. No name holds it, so nobody could free it:

```bestie
println("Hello ${name}")
log(user.id.toStr())
if (suffix.toLower() == "png") { … }
```

**The compiler frees it.** When an `own str` is produced as an argument, a receiver, or an operand, and is only viewed there, it is freed as soon as the statement ends, on every path, including an early return through `try`. In the condition of an `if` or a `while`, and in the subject of a `switch`, that is when the condition has been decided.

* The allocation is still visible: `${…}`, `+`, and a call that returns `own str` are written at the place where they happen.
* If the text is passed to an `own` parameter, it is moved, and nothing is freed here. If a `try` further along in the same call returns before the move happens, the text is freed, as every owned argument is (`memory.md` §7.4).
* **A view of it cannot be kept.** `val t = s.toUpper().trim()` is a compile-time error, because `t` would view text that is freed at the end of the line. Name the owner first: `val own upper = s.toUpper()`.
* This rule is for `str` only. Every other owned value that is only viewed still needs a name and a `free` (`memory.md` §7.4).

### Operators

`str` supports:

* Concatenation: `+` — an `own str`
* Equality and inequality: `==`, `!=`
* Lexicographic comparison: `<`, `<=`, `>`, `>=`
* Byte indexing: `s[i] -> byte`
* Negative byte indexing: `s[-i] -> byte` — `s[-1]` is the last byte
* Byte slicing: `s[lo..hi] -> slice<byte>` — a borrowed, zero-copy view; see §6

### Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `toStr()` | `own str` | A copy of the text that the caller owns |
| `isEmpty()` | `bool` | Zero bytes |
| `byteSize()` | `int` | UTF-8 byte length |
| `char(index: int)` | `char` | Unicode scalar at codepoint index |
| `chars()` | iterator over `char` | Iterates over Unicode scalars |
| `bytes()` | iterator over `byte` | Iterates over raw UTF-8 bytes |

Rules:

* `s[i]` is raw byte access, not character access
* `s[-i]` is end-relative byte access — `s[-1]` is the last byte; short for `s[s.byteSize() - i]` (§5.4)
* `s.char(i)` is the explicit Unicode-aware path
* Bestie intentionally does not overload a single ambiguous `length()` meaning in core

> **Why `s[i]` returns `byte` and not `char`.** `str` is stored as UTF-8, which is **variable-width** (a codepoint is 1–4 bytes). Byte access at a byte offset is therefore **O(1)** — a single memory read with no decoding. Indexing by *codepoint* (`s[i] -> char`) cannot be O(1) on a UTF-8 buffer: finding the i-th scalar requires decoding from the start, which is **O(n)**. Bestie refuses to hide that cost behind `[]`. Making `s[i]` return `char` would force either O(n) subscripting (a hidden cost) or a fixed-width 32-bit internal representation (4× memory and no zero-copy interop with byte buffers, I/O, and FFI). So `[]` stays the fast byte path, and codepoint access is explicit via `s.char(i)` / `s.chars()`. (A `char` is still only a Unicode scalar, not a grapheme cluster, so no integer subscript yields a user-perceived "character" anyway — that belongs in `lib/strings.md`.)

Example:

```bestie
val s: str = "Bestie"

val firstByte: byte = s[0]
val lastByte:  byte = s[-1]
val firstChar: char = s.char(0)
val empty: bool = s.isEmpty()
```

#### Slicing a `str`

Because `str` indexing is **byte-level**, slicing is byte-level too: `s[lo..hi]` returns a `slice<byte>` view (not a new `str`), with no copy. The bound forms match `array<T>` and `range<T>`:

```bestie
val s : str = "Bestie"

val head = s[0..3]    // slice<byte> over the bytes of "Bes"
val tail = s[-2..]    // slice<byte> over the last two bytes
```

`str` is immutable, so a `slice<byte>` over a `str` is always a **read-only** view and never risks the source mutating underneath it (see §6).

> A slice taken at an arbitrary byte boundary may split a multi-byte UTF-8 scalar. Core slicing does not validate this — it is raw byte access by definition. A codepoint-aware substring, which returns a `str` and is a view as well, is a **lib** concern, alongside searching, splitting, normalization, and case conversion.

#### String parsing and text operations (lib)

Core `str` deliberately omits **parsing** (`str → int`, etc.) and **higher-level text operations** (`substring`, `split`, `trim`, case conversion, search). These are provided as **extension functions** in `lib/strings.md`, so they read as methods (`s.toInt()`, `s.substring(0, 3)`) without enlarging the core type:

```bestie
import bestie.lib.strings

val n   = s.toInt() catch |e| { 0 }   // fallible parse — returns int ! ParseError
val sub = s.substring(0, 3)           // codepoint-aware, a view of s
```

Parsing is fallible (it returns `T ! ParseError`), which is exactly why it lives outside core alongside the other text utilities, rather than next to the total, infallible numeric `toStr()`.

---

## 4. `tuple`

Tuples are built-in positional value aggregates.

Example:

```bestie
val pair: (int, str) = (7, "days")
```

### Properties

* Tuples are value types
* Tuple layout is compile-time known
* No heap allocation is required
* Tuples are positional, not nominal
* A tuple with an `own` part is **move-only**, like an `enum` that owns its payload (`memory.md` §4.3). Destructuring moves the parts out, and each name that takes an owner says `own`: `val (own reader, own writer) = try pipe()`

### Operations

| Operation | Meaning |
| --------- | ------- |
| `t.0`, `t.1`, ... | Positional field access |
| `val (a, b) = t` | Destructuring (`lang.md` §4.5) |
| `return (x, y)` | Return several values |

Example:

```bestie
fun divMod(x: int, y: int): (int, int) {
    return (x / y, x % y)
}

val (q, r) = divMod(10, 3)
```

Tuples do not define domain behavior.
If named meaning, invariants, or methods are needed, use a class or a `data class`.

---

## 5. `array<T>`

`array<T>[N]` is Bestie's built-in **static array**: exactly `N` elements of `T`, stored contiguously, with `N` fixed at compile time. It is a C array — same layout, same cost — with an API that is easier to use than Java's.

```bestie
val primes : array<int>[] = {2, 3, 5, 7, 11}     // length 5, inferred from the literal
var buf    : array<byte>[4096] = array<byte>[4096].fill(0)

primes.length          // 5 — a compile-time constant
buf[0] = 0x7F
```

### 5.1 Length Is Part of the Type

`N` is a compile-time constant — a literal, a `const`, or a `target.*` constant (`constants.md`). It is part of the type: `array<int>[3]` and `array<int>[4]` are different types, exactly as `int[3]` and `int[4]` are in C.

There is **no runtime-length array**. A buffer whose length is known only at run time is a `List<T>` from `bestie.lib.collections`, viewed as a `slice<T>` with `ls[..]` wherever a function only needs the elements. That keeps `array<T>` honest: when you see one, its length, its layout, and its stack footprint are all known to the compiler.

`array<T>` without `[N]` is not a type on its own. It is written only where the length is inferred from a literal on the same line (`array<int>[] = {…}`) or in prose to mean "an array of any length". A function that accepts arrays of any length takes `slice<T>` (§5.10).

### 5.2 Construction — Every Element Is Initialized

An array is always **full**. Every one of its `N` elements holds a value from the moment it exists; there is no empty array, no `add()`, and no uninitialized element.

| Form | Meaning |
| ---- | ------- |
| `array<T>[] = {v1, v2, ...}` | Length inferred from the literal |
| `array<T>[N] = {v1, ..., vN}` | Length stated; the literal must have exactly `N` values |
| `array<T>[N].fill(v)` | All `N` elements set to `v` |
| `array<T>[N].from(f)` | Element `i` set to `f(i)` |

```bestie
val days    : array<str>[] = {"Mon", "Tue", "Wed", "Thu", "Fri"}
var counts  : array<int>[26] = array<int>[26].fill(0)
val squares : array<int>[10] = array<int>[10].from((i: int) => i * i)
```

Rules:

* A declaration with no initializer — `val a : array<int>[5]` — is a compile-time error. C leaves those elements as garbage; Java silently zeroes them. Bestie makes you say which value you mean.
* A literal whose count differs from a stated `N` is a compile-time error.
* `fill` and `from` cost nothing extra: `fill(0)` lowers to the same `memset` a C compiler emits, and `from` takes its lambda as a generic callable (`fp.md` §6.5), so the call is inlined into the initializing loop — captures included. When the compiler can prove every element is overwritten before it is read, the fill is removed.

### 5.3 Operators

| Operation | Meaning |
| --------- | ------- |
| `arr[i]` | Element access — **panics** if out of bounds |
| `arr[-i]` | Access from the end — `arr[-1]` is the last element. Short for `arr[arr.length - i]` |
| `arr[i] = v` | Element assignment on a `var` array — **panics** if out of bounds |
| `arr[lo..hi]` | A borrowed `slice<T>` view over `[lo, hi)`; **no copy**. See §6 |
| `for (x in arr)` | Iterate over all elements |

When the index is a compile-time constant, the bounds check is resolved at compile time: an out-of-range constant index is a compile-time error, and an in-range one emits no check at all.

### 5.4 Negative Indexing

A minus sign written at the start of an index counts from the end. `arr[-i]` means `arr[arr.length - i]`, and because `length` is a constant, the subtraction is folded away when `i` is one too:

```bestie
var xs : array<int>[] = {10, 20, 30, 40, 50}

val last   = xs[-1]    // 50
val penult = xs[-2]    // 40
xs[-1] = 99            // xs → {10, 20, 30, 40, 99}
```

**It is the written minus that counts from the end, not the value.** This keeps a wrong index an error instead of a wrong element:

```bestie
var k = 1
xs[-k]                 // the last element: the minus is written
k = -1
xs[k]                  // panics: -1 is out of bounds, as any other bad index
```

* In `arr[-i]`, `i` runs from `1` to `length`. Anything else panics, `0` included: `arr[arr.length - 0]` is past the end.
* The constant `-0` as an index is a compile-time error, because it looks like the first element and is not.
* The same rule holds for the bounds of a slice (§5.5), for `slice<T>`, for the bytes of a `str`, and for a collection whose elements have places (`lang.md` §15.3).

### 5.5 Slicing

`arr[lo..hi]` produces a **`slice<T>`** — a borrowed, zero-copy view over a contiguous run of the array. The bound syntax matches `range<T>` (§7):

```bestie
val xs : array<int>[] = {10, 20, 30, 40, 50}

val a = xs[1..4]     // {20, 30, 40}   (half-open)
val b = xs[1..=3]    // {20, 30, 40}   (inclusive end)
val c = xs[2..]      // {30, 40, 50}
val d = xs[..2]      // {10, 20}
val e = xs[..]       // the whole array
val f = xs[-2..]     // {40, 50}
val g = xs[..-1]     // {10, 20, 30, 40}
```

A slice of a `var` array may be taken as `slice<var T>` to write through it. Out-of-range bounds panic; `lo > hi` panics. See §6.

### 5.6 Members

| Member | Type | Notes |
| ------ | ---- | ----- |
| `length` | `int` | The element count `N`. A compile-time constant, read like a field — not a method call |
| `get(index: int)` | `T` | Method form of `arr[i]` |
| `set(index: int, value: T)` | `void` | Method form of `arr[i] = v`; `var` arrays only |
| `a == b`, `a != b` | `bool` | Element-wise, when `T` is `Equable` and both have the same `N`. One `memcmp` for primitive elements |

That is the whole core surface. Searching, sorting, and copying between ranges are `bestie.lib.algorithms`; conversions to a growable collection (`toList()`, `toSet()`) are extension functions in `bestie.lib.collections` — the same split core applies to `str`.

**Why `length` and not `size()`.** In Bestie, *size* means bytes — `sizeOf(T)`, `str.byteSize()`. An array's element count is a different quantity, and it never changes, so it gets a different word and no call parentheses: `arr.length`, exactly as in Java and C#. Growable collections in `bestie.lib.collections` keep `size()`, because their count is a live, changing value and reading it is a real (if cheap) operation. The distinction is visible at the call site: `length` is fixed, `size()` can change.

### 5.7 Iteration

`array<T>` implements `Iterable<T>`, and the `for/in` loop over it lowers to a direct index walk with no call:

```bestie
val scores : array<int>[] = {91, 84, 77}

for (s in scores) {
    println(s.toStr())
}

for (i in 0..scores.length) {
    println("${i}: ${scores[i]}")
}
```

### 5.8 Layout and Performance

`array<T>[N]` is laid out as **exactly `N` elements, `strideOf(T)` apart** — `N * strideOf(T)` bytes, aligned to `alignOf(T)` (`memory-layout.md` §3). Nothing else is stored: no header, no length word (the length is in the type), no capacity, no pointer. This is byte-for-byte the layout of a C array `T a[N]`.

It is a value type, so it lives **inline** wherever it is declared — in a stack frame, as a field inside an object, or as an element of another array — and is never separately heap-allocated. An array in a heap-allocated `class` is part of that object's single allocation.

| Property | `array<T>[N]` |
| -------- | ------------- |
| Object header | ❌ none |
| Stored length | ❌ none — `N` is in the type |
| Identity | ❌ none |
| Separate heap allocation | ❌ never |
| Element access `arr[i]` | one multiply-add-load, plus a bounds branch the predictor learns immediately |
| Inheritance / virtual dispatch | ❌ not applicable |

Because it lives inline, a very large array declared as a local occupies the stack. The compiler warns when a single frame exceeds the target's stack-size guidance; large buffers belong in a `class` field or a `List<T>`.

### 5.9 Copying

An array is a value: assignment copies every element, exactly like a `value class`.

```bestie
var a : array<int>[] = {1, 2, 3}
var b = a              // b is an independent copy — Java needs a.clone()
b[0] = 99              // a is still {1, 2, 3}
```

That copy is `N * strideOf(T)` bytes. It is what you want for small fixed records (a 3-vector, an IPv6 address); for buffers, pass a view instead (§5.10).

### 5.10 Passing Arrays — No Decay

C silently converts an array to a pointer to its first element whenever it is passed or used in an expression, and the length is lost. **Bestie has no array-to-pointer decay.** Every form of passing is written:

| You want | Parameter type | Call | Cost |
| -------- | -------------- | ---- | ---- |
| Read the elements, any length | `slice<T>` | `f(arr)` | Two words: base + length |
| Write the elements, any length | `slice<var T>` | `f(arr[..])` on a `var` array | Two words |
| Every length, each compiled exactly | `array<T>[N]` with `const N` (`lang.md` §7.2) | `f(arr)` | One pointer for a `val` parameter (`memory.md` §6.1) — no copy |
| One exact length | `array<T>[8]` | `f(arr)` | One pointer for a `val` parameter — no copy |
| A private copy to modify | `var xs: array<T>[N]` | `f(arr)` | A real copy, because you asked for one |
| A pointer to the first element (C interop) | `ptr<T>` | `f(arr[0].address())` | One word |

```bestie
fun average(xs: slice<int>): float64 {
    var total = 0
    for (x in xs) { total += x }
    return (total as float64) / (xs.length as float64)
}

val scores : array<int>[] = {91, 84, 77}
val avg = average(scores)         // the array is viewed, not copied
```

**An array converts to a read-only `slice<T>` wherever one is expected.** The conversion is a view — it copies nothing and keeps the length — so it is not decay, and it needs no syntax. A *mutable* view is never implicit: passing `arr[..]` to a `slice<var T>` parameter is how a call site says the callee may write the caller's array.

**A `val` array parameter is never copied.** Parameters are `val` unless declared `var` (`memory.md` §6.1), and a `val` parameter of a value type larger than four machine words is passed as a pointer to the caller's storage. The semantics are still those of a copy — the callee cannot modify it — so the pointer is invisible. Only a `var` parameter, which the callee may modify, costs a real copy.

#### Not Go's Arrays

Go also puts the length in the array type, and its arrays are rarely used because of what came with that. Bestie keeps the layout and drops the problems:

| Go | Bestie |
| -- | ------ |
| No way to write one function for `[3]int` and `[8]int` — everyone falls back to slices | `fun <const N: int>` (`lang.md` §7.2): one source, compiled exactly for each length |
| Passing an array copies all of it, silently | A `val` parameter is passed by pointer; only `var` copies |
| `f(arr[:])` needed everywhere a slice is expected | An array is a `slice<T>` argument as written |
| No methods — `len()` and loops by hand | `length`, slicing, negative indexing, `for/in`, `==`, and every `bestie.lib.algorithms` function (`sort`, `stableSort`, `binarySearch`, `partition`, `fold`, `zip`, …), which take slices and iterables and so accept arrays directly |
| Arrays and slices are two different worlds | Every slice operation works on an array; an array is the storage, a slice is the view |

A slice parameter is C's `(T *p, size_t n)` pair, carried as one value that cannot fall out of sync. `ptr<array<T>[N]>` is C's pointer-to-array, `T (*p)[N]`, which C programmers rarely reach for because the decaying form is the default.

### 5.11 Multi-Dimensional Arrays

Multi-dimensional arrays nest the length brackets. `array<int>[R][C]` is `array<array<int>[C]>[R]`: `R` rows, each an `array<int>[C]`.

Because an array stores nothing but its elements, the nested form is **one flat, contiguous, row-major block** of `R * C` elements — identical to C's `int a[R][C]`, with no row pointers and no per-row length:

```bestie
var grid : array<int>[3][4] = array<int>[3][4].fill(0)    // 12 contiguous ints
val mat  : array<float64>[][] = {{1.0, 2.0}, {3.0, 4.0}}  // 2×2, inferred
val cube : array<byte>[4][4][4] = array<byte>[4][4][4].fill(0)

grid[1][2] = 42        // offset (1 * 4 + 2) * strideOf(int) — one address computation
grid.length            // 3 — rows
grid[0].length         // 4 — columns
```

Rules:

* **Every dimension is a compile-time constant**, so every row has the same length and the element offset is computed with constants. Any or all of them may be inferred from a literal (`[][]`), but only from a **rectangular** literal — rows of different lengths are a compile-time error.
* `fill` and `from` apply at the innermost element: `array<int>[3][4].fill(0)` sets all 12 ints. `from` on a two-dimensional array receives the row index and returns a row.
* Indexing chains: `grid[r]` is a row (`array<int>[4]`, a place, not a copy), and `grid[r][c]` an element. Each index is bounds-checked against a constant.
* `grid[r][..]` is a `slice<int>` over one row. `grid[..]` is a `slice<array<int>[4]>` over the rows — the exact equivalent of C's `int (*p)[4]` plus a row count, and the way to pass a matrix of any height to a function.
* **There are no jagged arrays.** Rows of different lengths are a list of lists — `List<own List<T>>` in `bestie.lib.collections` — which is a different structure with a different cost (§5.12).
* A matrix whose dimensions are known only at run time is one `List<T>` of `rows * cols` elements with `r * cols + c` indexing, or a matrix type from `bestie.lib.math` that does that for you.

### 5.12 Arrays vs `List<T>`, and Lists of Lists

`array<T>[N]` and `List<T>` share indexing, negative indexing, slicing, and `for/in`, so moving between them needs no relearning. They differ in what they are:

| | `array<T>[N]` | `List<T>` |
| - | ------------- | --------- |
| Kind | Core value type | `class` in `bestie.lib.collections` |
| Length | Compile-time constant, `arr.length` | Runtime, changes, `ls.size()` |
| Storage | Inline — no allocation of its own | Heap buffer owned by the list object |
| Grows | ❌ never | ✅ reallocates as needed |
| Copy on assignment | ✅ all elements | ❌ — it is an owned object; copying is explicit |

The difference matters most for nesting:

| Declaration | Memory | Access `x[i][j]` | Like |
| ----------- | ------ | ---------------- | ---- |
| `array<int>[R][C]` | One flat block of `R * C` ints | One address computation, one load | C `int[R][C]` |
| `List<own List<int>>` | An outer buffer of pointers to inner list objects, each pointing to its own buffer | Load the inner list, load its buffer, load the element | Java `int[][]` / `List<List<Integer>>`, minus the object headers |

`List<List<int>>` without a qualifier is a compile-time error: `List<int>` is a reference type, so the outer list must say whether it **owns** its rows (`own`) or **borrows** them (`ref`) — `lib/collections.md` §0. Unlike C++'s `vector<vector<int>>`, which stores each inner vector's header inline in the outer buffer, each inner `List` is its own object reached through a pointer. Use a list of lists for genuinely jagged or growing data; use a multi-dimensional array, or one flat `List<T>`, for a dense matrix.

### 5.13 Immutability

An array is a value type, so it follows the value-type rule (`immutability.md` §4): **the binding freezes the whole value.**

| Declaration | Rebind? | Mutate elements? | Storage |
| ----------- | ------- | ---------------- | ------- |
| `var arr : array<int>[3] = …` | ✅ | ✅ | inline |
| `val arr : array<int>[3] = …` | ❌ | ❌ | inline |
| `const arr : array<int>[] = {1, 2, 3}` | ❌ | ❌ | `.rodata`, literal only |

```bestie
val fixed : array<int>[] = {1, 2, 3}
fixed[0] = 9           // ❌ compile-time error — a val array is frozen, like a val value class
```

This is C's `const int a[3]` for a `val`, and a true compile-time table for a `const`. There is no `array<T>.immutable` and no `freeze()` — those exist for heap collections, whose binding freezes only a reference. Sharing a `val` or `const` array across threads needs no lock.

### 5.14 Coming from Java

| Java | Bestie |
| ---- | ------ |
| `int[] a = new int[5];` | `var a : array<int>[5] = array<int>[5].fill(0)` |
| `int[] a = {1, 2, 3};` | `val a : array<int>[] = {1, 2, 3}` — or just `val a = {1, 2, 3}` |
| `a.length` | `a.length` |
| `a.clone()` | `var b = a` |
| `Arrays.fill(a, 7)` | `a = array<int>[5].fill(7)` |
| `new int[3][4]` (array of row objects) | `array<int>[3][4]` — one flat block |
| `int[][]` with ragged rows | `List<own List<int>>` |
| `final int[] a` (elements still mutable) | `val a` (elements frozen too) |
| `ArrayIndexOutOfBoundsException` | panic — or a compile error for a constant index |
| Length chosen at run time | `List<T>` |
| `a[i] = null` to empty a slot | `array<T ?>[N]` and `a[i] = absent` — or, for a partly filled array, a count and `a[..count]`, or `Bounded<T, N>` (`fp.md` §3.5) |

---

## 5a. `simd<T>[N]`

`simd<T>[N]` holds `N` elements of `T`, like `array<T>[N]`, and **computes on all of them at once** with the vector instructions of the CPU. It is for loops that the compiler cannot turn into vector code by itself, because it would have to change the result or guess what is meant (`compiler/backend.md` §5).

```bestie
val a: simd<float32>[4] = {1.0, 2.0, 3.0, 4.0}
val b = a * 2.0 + a              // {3.0, 6.0, 9.0, 12.0}
b.sum()                          // 30.0
```

### 5a.1 Elements, Length, and Memory

* `T` is an integer type of up to 64 bits, `float16`, `float32`, `float64`, `bfloat16` (§2.4), or `bool`. `byte`, `int`, `uint`, and `float` are the types they stand for.
* `N` is a power of two from 1 to 64 and part of the type. It may be a value parameter: `fun <const N: int> f(v: simd<float32>[N])`.
* **`N` need not match the CPU.** A `simd<float32>[16]` is one register with AVX-512, two with AVX2, and four with SSE or NEON. A CPU without vector instructions computes the elements one by one. The program is the same everywhere.
* It is a value type. It is copied on assignment, and a `val` freezes every element. It may be a field, an array element, or a `const`.
* **In memory it is an `array<T>[N]`:** the same bytes, size, and alignment. So it adds no padding to an object, and `p.cast<simd<float32>[8]>().val` reads eight neighbouring `float32` values through a `ptr<float32>`. In calls it travels in vector registers (`exceptions.md` §3.6).

**The width of the target** is `target.lanes<T>()` (`constants.md` §1.3), a compile-time constant: how many `T` fit in one vector register. Use it as `N` where a loop should use what the CPU has.

### 5a.2 Making One, Loading, and Storing

| Form | Meaning |
| ---- | ------- |
| `simd<T>[N] = {v1, ..., vN}` | A literal with exactly `N` values |
| `simd<T>[N].fill(v)` | Every element is `v` |
| `simd<T>[N].from(f)` | Element `i` is `f(i)` |
| `simd<T>[N].load(xs, at)` | The `N` elements of a `slice<T>` from index `at`. **Panics** if they are not all there |
| `simd<T>[N].loadPart(xs, at)` | The same, with zero, or `false`, for each element after the end of `xs`. **Panics** if `at` is not in `0..=xs.length` |
| `v.store(to, at)` | Writes all elements to a `slice<var T>`. **Panics** if they do not fit |
| `v.storePart(to, at)` | Writes the elements that fit. **Panics** if `at` is not in `0..=to.length` |
| `v[i]`, `v[i] = x` | One element. Slower than working on all of them |
| `v.toArray()` | An `array<T>[N]` |

A load or store makes one bounds check for all its elements, and the compiler takes it out of a loop like any other (`compiler/codegen-advantages.md` §2.7). The address needs no special alignment.

**`loadPart` and `storePart` handle the end of the data**, so a loop needs no second version for the elements that are left:

```bestie
fun dot(a: slice<float32>, b: slice<float32>): float32 {
    if (a.length != b.length) { panic("lengths differ") }
    const W: int = target.lanes<float32>()
    var acc = simd<float32>[W].fill(0.0)
    for (i = 0; i < a.length; i += W) {
        acc += simd<float32>[W].loadPart(a, i) * simd<float32>[W].loadPart(b, i)
    }
    return acc.sum()
}
```

The compiler splits such a loop. All rounds but the last use full loads.

A single element is not a place: `v[i].address()` is a compile-time error, because `v` is normally in a register. `for (x in v)` is not allowed either. Use `v.toArray()` for both.

### 5a.3 Operators

| Operators | Elements | Result |
| --------- | -------- | ------ |
| `+` `-` `*`, unary `-` | Numbers | Element by element |
| `/` | Floats | Element by element |
| `+%` `-%` `*%` · `+\|` `-\|` `*\|` · `+!` `-!` `*!` | Integers | As for one number (`lang.md` §22.3) |
| `&` `\|` `^` `~` | Integers and `bool` | Element by element |
| `<<` `>>` | Integers | The count is one integer for all elements, or a `simd` of the same type |
| `==` `!=` | All but `bfloat16` | **One** `bool`, as for an array: are all elements equal? |

* **Each element follows the rules of a single number:** rounding, overflow by build mode (`lang.md` §22.2), and the panic for a shift count out of range. In `debug` and `safe`, `+` traps when any element overflows. Where wrapping is meant, `+%` says so and costs one instruction in every mode.
* **One number may stand for all.** Either operand of a binary operator may be a plain `T`, which is then used for every element: `v * 2.0`, `1.0 - v`. The method arguments below called `b` accept it too. There is no other implicit conversion, and both operands otherwise have the same `T` and `N`.
* **Integer `/` and `%` are compile-time errors.** CPUs generally have no vector instruction for them, and a division that is secretly done element by element would hide its cost. Shift, multiply, or use `toArray()`.
* The compound assignments `+=`, `&=`, and the rest exist wherever the operator does.

### 5a.4 Comparing and Choosing

A comparison of each element has a name, because `<` and `==` give one `bool` everywhere in Bestie. `a < b` on two `simd` values is a compile-time error that names `less`.

| Method | Result |
| ------ | ------ |
| `a.less(b)` · `a.lessEqual(b)` · `a.greater(b)` · `a.greaterEqual(b)` | `simd<bool>[N]` |
| `a.matches(b)` | `simd<bool>[N]`: which elements are equal? |

The first four are for numbers, and `matches` is for `bool` as well. As with the operators, `bfloat16` has none of them.

The result, a **mask**, is an ordinary `simd<bool>[N]`. It combines with `&`, `|`, `^`, and `~`, and has methods of its own:

| Method on `simd<bool>[N]` | Result |
| ------------------------- | ------ |
| `m.select(x, y)` | A `simd<T>[N]` with the element of `x` where `m` is true and of `y` where it is false. Both are computed. One of them may be a single number |
| `m.any()` · `m.all()` | `bool` |
| `m.countTrue()` | `int` |
| `m.firstTrue()` | `int ?`: the index of the first true element |
| `m.toBits()` | `uint64`: bit `i` is element `i` |

```bestie
fun indexOf(text: slice<byte>, wanted: byte): int ? {
    const W: int = target.lanes<byte>()
    for (i = 0; i < text.length; i += W) {
        val hits = simd<byte>[W].loadPart(text, i).matches(wanted)
        if (val n = hits.firstTrue()) {
            // elements after the end are zero, and may match a zero byte
            return if (i + n < text.length) i + n else absent
        }
    }
    return absent
}
```

In a register, a mask has whatever form the CPU uses. In memory it is `N` bytes, like an `array<bool>[N]`. Floats compare by IEEE 754, as single ones do (§2.4), so a NaN matches nothing.

### 5a.5 Converting and Rearranging

| Method | Result |
| ------ | ------ |
| `v.toFloat32()`, `v.toInt64()`, and the rest of §2.1 | The same `N` with other elements. Where a single number would give `T ! RangeError`, this gives `simd<T>[N] ! RangeError`, an error if any element does not fit |
| `v.truncateTo<T>()` | The low bits of each element |
| `v.bitsAs<U>()` | The same bytes, in memory order, with elements of type `U`: a `simd<byte>[16]` becomes a `simd<uint32>[4]`. Not from or to `bool` |
| `v.shuffle({3, 2, 1, 0})` | The elements at these positions, in this order. The positions are constants, and their number is the new `N` |
| `a.shuffle(b, {0, 4, 1, 5})` | The same, from two vectors: positions from `N` on mean `b` |
| `table.lookup(index)` | `table` is a `simd<byte>[M]` and `index` a `simd<byte>[N]`. Gives a `simd<byte>[N]`: for each index the byte of `table` there, or 0 if the index is not below `M` |

A position out of range in `shuffle` is a compile-time error. `lookup` is the operation behind fast parsers and text codecs. It is a few instructions on ARM64 and from `x86-64-v2` on, and works byte by byte below that.

### 5a.6 One Order, One Result

**`v.sum()` adds in a fixed order:** the upper half to the lower half, element by element, until one element is left. For four elements that is `(v[0] + v[2]) + (v[1] + v[3])`. Integers overflow as with `+`.

* **With a fixed `N`, a program gives the same bits on every CPU**, whether `N` elements are one register or eight.
* **With `N = target.lanes<T>()`, a sum of floats may differ between CPU levels**, because another number of partial sums is rounded in another order. That is the one place where a result depends on the target, and the program asks for it by name. Use a fixed `N`, such as 8, where results must agree.
* Nothing is fused: `a * b + c` rounds twice, as for single numbers.

`min`, `max`, `abs`, `sqrt`, `fma`, and other functions on each element are extensions in `bestie.lib.math` (`lib/math.md` §4a.5), for the reason given in §2.7.

### 5a.7 What Is Not in Core

* **CPU-specific instructions.** There is no list of them to learn. `asm` takes `simd` operands (`freestanding.md` §4.1), inside `when (target.has("aes"))`.
* **A choice of the CPU level at run time.** The `cpu` setting holds for the whole program (`tools/package-manager.md` §4.2).
* **Passing one to C.** The C types differ for each CPU and calling convention. Pass a pointer (`api/foreign.md` §5.1).
* **Kernels.** With `simd-registers = false`, a `simd` type is a compile-time error (`freestanding.md` §10.2). `target.lanes<T>()` is 1 there, so a library can choose with `when`.

---

## 6. `slice<T>`

`slice<T>` is a built-in **borrowed view** over a contiguous run of elements. It is the result of slicing an `array<T>` (or, in `lib`, an array-backed `List<T>`), and a `slice<byte>` is the result of slicing a `str`.

A `slice<T>` is exactly two words — a base and a length — with **no heap allocation, no copy, and no ownership of the underlying storage**. Creating one is O(1). It is one of core's three fat views, with `str` (§3) and the callable view `fn[]` (`fp.md` §6.4): it cannot be stored in an object on the heap, and it cannot outlive its source (`memory.md` §13).

```bestie
val xs : array<int>[] = {10, 20, 30, 40, 50}
val mid : slice<int> = xs[1..4]   // view of xs[1], xs[2], xs[3] — no copy
```

### Bound Forms

Slice bounds reuse the `range<T>` syntax (§7), so there is one consistent convention across the language:

| Form | Meaning |
| ---- | ------- |
| `xs[lo..hi]` | Half-open — indices `lo` up to but excluding `hi` |
| `xs[lo..=hi]` | Inclusive — indices `lo` through `hi` |
| `xs[lo..]` | From `lo` to the end |
| `xs[..hi]` | From the start up to `hi` (exclusive) |
| `xs[..]` | The whole source |
| `xs[-k..]` | Last `k` elements |
| `xs[..-k]` | Everything except the last `k` |

Out-of-range bounds **panic** (consistent with `xs[i]`); `lo > hi` **panics**. When bounds and size are compile-time known, the check is resolved at compile time.

### Operators

| Operation | Meaning |
| --------- | ------- |
| `s[i]` | Element access into the slice — **panics** if out of bounds |
| `s[-i]` | End-relative access — `s[-1]` is the slice's last element |
| `s[lo..hi]` | Re-slice — a narrower `slice<T>` view (still no copy) |
| `s[i] = v` | Write-through assignment — **only** on a mutable slice (`slice<var T>`) |
| `for (x in s)` | Iterate over the slice's elements |

### Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `length` | `int` | Number of elements in the view — read like a field, as on `array<T>` (§5.6) |
| `isEmpty()` | `bool` | True when `length == 0` |
| `splitAt(mid: int)` | `(slice<T>, slice<T>)` · `(slice<var T>, slice<var T>)` on `slice<var T>` | The views `[..mid]` and `[mid..]`, known not to overlap — see Read vs Mutable Slices. **Panics** unless `0 <= mid <= length` |
| `copyFrom(src: slice<T>)` | `void` | On `slice<var T>` only: copies `src` element-wise into this view — **panics** if the lengths differ. One `memmove` |
| `base()` | `ptr<const T>` · `ptr<T>` on `slice<var T>` | Address of element 0; the inverse is `p.toSlice(n)` (`memory.md` §8.5.2). Non-zero even on an empty slice, but not to be read through then |

An owned, escapable copy of a slice is a `List<T>` — `toList()`, an extension function in `bestie.lib.collections`. There is no `toArray()`: an array's length is a compile-time constant and a slice's is not. To fill an array from a slice, write `arr[..].copyFrom(s)`.

A `slice<T>` implements `Iterable<T>`, so `for/in`, indexing, negative indexing, and re-slicing all behave exactly as they do on `array<T>`. Element access is a single contiguous load — pointer arithmetic, no indirection.

### View Rules

`slice<T>` is a fat view with a compiler-checked lifetime (`memory.md` §13). It is not `ref` and not `ptr<T>`. `str` (§3) and the callable view `fn[](P) -> R` (`fp.md` §6.4) follow the same rules.

* It **cannot outlive its source** and **cannot be stored in a field of a `class` or a `data class`**.
* It may be passed into calls. Returning a view is valid only when it comes from a parameter, the receiver `this` included, or from constant data (*Returning a View*, below).
* While a `slice<T>` is alive, the source **cannot be mutated in a way that would move or free its storage** — for example, a `List<T>` cannot grow/reallocate while a slice views it. The compiler rejects such use.

### Returning a View

A function may return a view of what it was given. The caller must then know **which** argument the view looks into, because that is the one that has to stay alive:

```bestie
fun longer(a: str, b: str): str = if (a.byteSize() >= b.byteSize()) a else b
fun firstWord(text: str, separators: str): str { … }     // returns a part of text

val own line = input() ?: return
val word = firstWord(line, " \t")      // word depends on line only
```

**The compiler finds it from the body and records it with the function**, as it does for an inferred error set (`exceptions.md` §3.5). Nothing is written in the signature:

* The result of `longer` depends on both `a` and `b`, so it ends with the shorter-lived of the two. The result of `firstWord` depends on `text`, so `separators` may be a temporary.
* Freeing, moving, or growing a source while the result is still used is a compile-time error at that line, which names the parameter: `'word' views 'line' (parameter 'text' of firstWord)`.
* A result that is always constant text depends on nothing.
* **When the body is not known at the call**, the result depends on every argument that a view could come from, the receiver included. That is the case for a `virtual` or `abstract` method and for a call through `fn` or `fn[]`. A `foreign fun` cannot return a view: C returns a `ptr<T>`.
* **A view read through a pointer parameter**, as in `fun nameOf(u: ptr<const User>): str = u.val.name`, depends on the object. The compiler checks it when the argument is `user.address()`, written in the call. With a pointer that was made earlier, the lifetime is the programmer's to uphold, as it already is for the pointer.
* `bestie doc` prints the dependency, because a change of it can break callers.

### Values That Hold a View

A view may be part of a larger value. That value is then **itself a view**, and every rule above applies to it:

| Holder | Example |
| ------ | ------- |
| A tuple or an optional | `xs.splitAt(n)` returns `(slice<T>, slice<T>)` |
| An `enum` with a view as a payload | `Text(str)` and `Blob(slice<byte>)` in `DbValue` (`api/db.md` §5.1) |
| A local array whose elements are views | `array<str>[2]`, the arguments of a program to start |
| A lambda that captures a view | `[xs](i: int) => xs[i]` |
| A `value class` with a view in a field, or as a type argument | `Match` with its `text: str` (`lib/regex.md` §4.2); the adapters of `Sequence<T>` (`lib/functional.md`) |

So a lambda that captures a slice can be called, bound to a local, and passed to a function, but it cannot outlive the slice's source. Like a slice, such a value may be returned only when the views in it come from the function's own parameters or from constant data.

* **A `class` never holds a view**, because an object on the heap can outlive anything. `List<slice<int>>` is a compile-time error, and so is `Closure<…>.new([xs]() => …)`.
* **A view cannot be passed to an `own` parameter.** `own` means that the callee keeps the value.
* **An `enum` may declare a view as a payload, and a `value class` as a field.** The **type** is then a view, whichever value it holds, just as an `own` payload makes a whole enum move-only (`memory.md` §4.3). Both are held in place and never on the heap by themselves, so the rules above are enough. A lexer's token can hold its text this way without a copy. Such a value is still copyable: a view is copied by copying its two words.
* **What is put into an array of views must outlive the array**, as with assigning to a `var` that holds a slice.
* **A `data class` never holds a view either.** It is data that a program keeps and passes on. It owns its text instead: `own name: str` (`memory.md` §4.4).
* If a generic function puts its argument in a `class` inside its body, passing it a view is an error at the **call**. The compiler records this when it compiles the function, as it does an inferred error set (`exceptions.md` §3.5).

### Read vs Mutable Slices

| Form | Meaning |
| ---- | ------- |
| `slice<T>` | Read-only view — elements may be read, not written |
| `slice<var T>` | Mutable view — `s[i] = v` writes through to the backing storage |

A `slice<var T>` is exclusive: while it is alive, no other access to the overlapped region is permitted. A read `slice<T>` may coexist with other read views of the same region.

Copying a `slice<var T>` into a call, a lambda, or a narrower slice hands the exclusive access over: the original cannot be used until the last use of the copy. Two lambdas that are alive together therefore cannot both capture the same `slice<var T>`.

**`splitAt` gives two mutable views at once.** Two separate slicings, `xs[..mid]` and `xs[mid..]`, are rejected as mutable views when both are alive, because the compiler does not compare run-time bounds. `splitAt` cuts at one point, so its two halves cannot overlap, and both may be written:

```bestie
val (left, right) = xs.splitAt(xs.length / 2)     // xs: slice<var int>
left[0] = 1
right[0] = 2                                      // ✅ both alive, never overlapping
xs[0] = 3                                         // ✅ left and right are no longer used
```

This is what lets two threads write two parts of one array without a pointer or a lock (`lib/concurrency.md` §9).

> **Why `slice<var T>` and not `slice<const T>`.** `ptr<T>` and `slice<T>` mark write-through on opposite defaults, and that is deliberate rather than an inconsistency. A `ptr<T>` exists to reach and change memory, so mutability is its default and `const` is the restriction (`memory.md` §8.4.1 — this also mirrors C's four pointer forms exactly, which is the point of that spelling). A `slice<T>` exists to *look at* a run of elements, so read-only is its default and `var` is the escalation. Each type's default is the one it is for, and the marker is always the departure from that default. Both use a qualifier Bestie already has; neither introduces a third spelling.

### Immutable Sources

Slicing immutable storage is always safe and never requires a copy:

* A slice over a `str`, or over a `val` or `const` array, is inherently read-only.
* Because the source cannot mutate in place, the "no mutation while borrowed" rule is satisfied for free — the only remaining constraint is lifetime (the slice must not outlive the source).

### Class Kind and Performance

`slice<T>` has **value-class semantics** — no object header, no vtable, no identity, no heap. It is a fat pointer (base + length) passed in registers. This is what keeps slicing zero-cost: taking a slice is two register writes, and indexing through it is the same single load as indexing the underlying array.

> What slicing does **not** do: it never copies, never allocates, and never owns. To obtain an owned, escapable copy, call `.toList()` with `bestie.lib.collections` imported, or copy into an array you own with `copyFrom`. Only contiguous sources produce a `slice<T>`; non-contiguous collections are covered in `lib/collections.md`.

---

## 7. `range<T>`

`range<T>` is a built-in contiguous range value.

Example:

```bestie
val r1 = 0..10
val r2 = 0..=10
val r3 = 'a'..='z'
```

### Properties

* `range<T>` is a value type
* Constant ranges are compile-time resolved
* Runtime ranges are stack values
* `T` must implement `Comparable`
* A range of integers or of `char` implements `Iterable<T>` and has a `length`. Other ranges, such as `range<float64>`, have neither: there is no next value after `0.5`, so nothing decides the step. They can be tested, matched in a `case`, and used as a constraint. To step through floats, loop over integers and compute: `for (i in 0..=10) { plot(i.toFloat64() / 10.0) }`
* The end of an inclusive range is never passed, so `0..=uint8.MAX` visits 256 values and does not overflow

### Operators and Syntax

| Syntax | Meaning |
| ------ | ------- |
| `a..b` | Exclusive upper bound |
| `a..=b` | Inclusive upper bound |
| `for (x in r)` | Iterate through a range of integers or `char` |

### Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `length` | `int` | Number of values in a range of integers or `char` — read like a field, as on `array<T>` (§5.6). **Panics** when the count does not fit an `int`, as for `int.MIN..int.MAX` |
| `contains(value: T)` | `bool` | Membership test. NaN is in no range |
| `mid()` | `T` | Midpoint of a range of numbers, rounded toward the start. The computation cannot overflow |
| `isEmpty()` | `bool` | Empty or reversed range |

Example:

```bestie
val r: range<int> = 0..100

val n = r.length
val m = r.mid()
val ok = r.contains(42)
```

---

## 8. Derived Core Type Forms

Bestie also has two important **type forms** built on top of the core type system.

### 8.1 Newtypes

`type X as Y` creates a distinct type with the same representation as `Y`. One with a range may take fewer bytes (`lang.md` §6.2).

```bestie
type UserId as int64
```

Properties:

* Distinct from the underlying type
* Zero runtime overhead
* Inherits the underlying type's operators and methods
* May define additional protocols or behavior

Example:

```bestie
type Meters as float64

val d: Meters = 12.5 as Meters
val own s = d.toStr()
```

### 8.2 Range-Constrained Types

`type X as Y in range` creates a distinct type with an enforced invariant.

```bestie
type Port as uint16 in 1..=65535
```

Properties:

* Construction is checked once
* Use sites do not re-check the invariant
* Inherits the underlying type's operators and methods after successful construction

Example:

```bestie
type Score as int32 in 0..=100

val s = try (userInput.toInt32() as Score)
val own text = s.toStr()
```

---

## 8.3 Optional types — `T ?`

`T ?` is **core syntax**. It is the type of a value that may be absent. It is not a second null; there is no implicit empty state on other types.

```bestie
fun find(id: int): ptr<const User> ?
fun connect(host: str, port: int ?)
val token: int ?
```

It is the only spelling: there is no `option<T>`. **`absence.md` is the full definition** — the `absent` value, the `?` family of operators (`?:`, `?.`, `if`-let, `while`-let), optional places, boundaries, and cost. In brief:

* A `T` is accepted wherever a `T ?` is expected; `absent` (or a bare `return`) is the empty case
* `x ?: fallback` gives the value or a fallback, or diverts with `?: return` / `?: break` / `?: panic(…)`
* `x?.member` accesses a member when present
* `if (val v = x)` and `while (val v = x)` bind when present

```bestie
class Session {
    userId: int
    own token: str ?

    init(userId: int) {
        this.userId = userId
        this.token = absent
    }

    fun authenticate(own tok: str) {
        if (val own old = move this.token) { old.free() }
        this.token = move tok   // a T value is accepted where T ? is expected
    }
}
```

`?` binds to the immediately preceding type: `List<int ?>` is a list of optional integers; `List<int> ?` is an optional list.

---

## 8.4 Error unions — `T ! E`

`T ! E` is **core syntax**. `E` is an error set (see `exceptions.md`). This is recoverable failure, not absence.

```bestie
fun parse(s: str): int ! ParseError
```

As with `T ?`, this is the only spelling — there is no named `result<T, E>` type.

**The complete surface:**

* Signatures spelled `T ! E`
* `try` / `catch` at the call site (`exceptions.md` §2.3–2.4)
* `return ErrorSet.Variant` to fail explicitly (`exceptions.md` §2.5)
* Type arguments that are “a value or an error” — `Channel<int ! WorkError>`

Matching on a failure matches the **error set** directly, inside a `catch` — there is no `Ok` / `Err` wrapper to destructure:

```bestie
connect() catch |e| switch (e) {
    case NetworkError.Timeout => retry()
    case NetworkError.Refused => giveUp()
}
```

Function signatures should use `T ! E`. Do not invent a second error API.

A function may not use `?` and `!` interchangeably for the same idea. Absence and failure are different: use `T ?` for “no value”, `T ! E` for “this failed”. Writing one where the other is meant — `parse(s: str): int ?`, hiding *why* it failed — is the mistake this rule exists to prevent.

#### Stacking `?` and `!`

`T ? ! E` is **legal**. `T ! E ?` is not.

A function returning `T ? ! E` has three outcomes: a value, a clean absence, and a failure. The value slot holds `T ?` and the error slot holds `E` — these are already separate registers in the `!` ABI (`exceptions.md` §3.6), so the form costs **nothing**: no third register, no extra branch, no allocation. The shape the ABI already has is exactly the shape this needs.

```bestie
fun next(): Path ? ! FsError        // an entry, end of directory, or a read error
fun lookup(k: Key): Row ? ! DbError // a row, a miss, or a query failure
```

**Binding.** `?` binds to the value and `!` is outermost, which follows from the existing rule that `?` binds to the immediately preceding type (§8.3). So `T ? ! E` reads as "*an optional `T`, or an error `E`*". The reverse — an optional error union — is meaningless and is a compile-time error:

```bestie
fun f(): int ? ! IoError    // ✅ a value, or nothing, or a failure
fun g(): int ! IoError ?    // ❌ 'T ! E ?' is not a type
```

**Unwrapping composes with no special case.** `try` handles the failure, `?:` handles the absence, and each keeps its ordinary meaning:

```bestie
val entry = try it.next() ?: break
```

`try` propagates the `FsError` to the caller; `?:` catches the clean end. A `try` on a `T ? ! E` yields `T ?`, which is then unwrapped like any other optional (`absence.md` §3).

**Why permit it.** The forcing case is a fallible iterator: `bestie.api.fs`'s `DirIterator.next()` must express the next entry, a clean end of directory, and a read error, and collapsing any two loses information. Every workaround under a strict reading is worse — an `End` error variant misrepresents normal termination as failure, a separate `hasNext()` needs lookahead and races, and a stateful `error()` checked after the loop is the `feof`/`ferror` model Bestie rejects elsewhere.

The deeper reason is that refusing the form does not remove the third state; it forces the author to *encode* it, badly. That is the same argument as the no-null guarantee (`fp.md` §4), one level up: absence should be in the type, not smuggled into a sentinel.

**Do not use it to dodge a decision.** `T ?` and `T ! E` remain different concepts, and the rule in this section still holds — `parse(s: str): int ?` is wrong because it hides *why* parsing failed. `T ? ! E` is for operations where absence and failure are **both genuinely possible and genuinely different**. A function whose absence case is really a failure should say so with `T ! E`.

For how `for/in` consumes a fallible iterator, see `lang.md` §13.

---

## 8.5 `void` — The Type with One Value

`void` is the result type of a function that returns nothing useful. It is an ordinary core type with **exactly one value**, also written `void`. One possible value carries no information, so it takes no storage: `sizeOf(void)` and `strideOf(void)` are `0`, and `alignOf(void)` is `1`.

A function that declares no return type returns `void`. In a function returning `void`, reaching the end of the body and a bare `return` both mean `return void`. In a function returning `void ! E` they mean success.

### Where `void` Is Allowed

`void` can be a type argument. It is refused in one situation: when a value of it would need an **address**. A `void` value has no storage, so there is nothing to point at.

**Built-in forms:**

| Form | | Why |
| ---- | --- | --- |
| `ptr<void>`, `ptr<const void>` | ❌ Compile-time error | There is no `void` in memory to point at. C's `void*` is `ptr<byte>` (`memory.md` §8.8) |
| `slice<void>`, `array<void>[N]`, `global<void>`, `Atomic<void>` | ❌ Compile-time error | Each is storage, or a view of storage |
| `range<void>` | ❌ Compile-time error | `void` has no order |
| `void ! E` | ✅ | Success with nothing to return, or an error |
| `void ?` | ✅ | Present or absent. In a signature that is not generic, write `bool` |
| `(int, void)`, a `void` field, a `void` enum payload | ✅ | Takes zero bytes |
| `fn() -> void` | ✅ | A callable that returns nothing |

**`enum`.** The keyword takes no type argument, so `enum<void>` is not a form of the language. A generic enum that a program declares is an ordinary generic type and accepts `void`:

```bestie
enum Status<T> {
    Active(T),
    Disabled(str)
}

val s = Status<void>.Active(void)       // ✅ the payload takes zero bytes
```

An `enum` that holds a `ptr<T>` refuses `void`, by the rule below.

### Generic Types and Functions — Reading the Declaration

**A type parameter accepts `void` unless the declaration rules it out.** Three things rule it out:

| In the declaration | Example | `void` |
| ------------------ | ------- | ------ |
| Nothing below | `class Task<R> { var result: R ? }` | ✅ Accepted |
| 1. `T` is used where `void` is refused: in a field, a parameter, or a return type | `class Buffer<T> { val data: ptr<T> }` | ❌ Refused |
| 2. A constraint on `T` | `class Cache<K impl Hashable>` | ❌ Refused |
| 3. `stored` before the name | `class Cell<stored T>` | ❌ Refused |

Fields count whether they are private or not, and so do the signatures of a type's methods. Rule 1 follows through other generic types: `List<T>` refuses `void` because it stores its elements, so a class with a `List<T>` field refuses it too. That is also why a function returning `List<R>` cannot be called with a callback that returns nothing. `Map<K, void>` is refused in the same way; use a `Set<K>`.

**To accept `void`, write nothing.** The same class then serves work that returns a value and work that does not:

```bestie
class Task<R> {
    var result: R ?

    fun finish(r: R) { this.result = r }
}

val own count = Task<int>.new(result: absent)
count.finish(42)

val own flush = Task<void>.new(result: absent)
flush.finish(void)                      // result is now present, and carries nothing
```

**To refuse `void`, write `stored T`.** It says that values of `T` must be something a program can store, which `void` is not. Every other type qualifies, including a class with no fields. Use it when `void` would make no sense for the type, or when only a function body needs the address:

```bestie
class Cell<stored T> {
    var value: T

    fun checksum(): uint32 = crc32(this.value.address().cast<byte>(), sizeOf(T))
}

Cell<int>.new(value: 1)                 // ✅
Cell<void>.new(value: void)             // ❌ compile-time error — Cell<stored T>
```

Without `stored`, the compiler rejects `Cell` itself, at its declaration, because `checksum` takes the address of a `T` that might be `void`. The author of the type sees that error; its users never do. An error about `void` always points at a type argument the user wrote and at the part of the declaration that refuses it, never at a line inside someone else's code.

**To support `void` differently, use `when`.** A type that normally stores its elements can choose another representation when they take no space. Code in the other branch may use addresses freely, and its fields do not count for rule 1:

```bestie
when (sizeOf(T) == 0) {
    // count the values — there is nothing to store
} else {
    // keep them in memory
}
```

`Channel<T>` does this, so `Channel<void>` is a signal with no data (`lib/concurrency.md` §4).

### `void` and Constraints — `impl` and `ext`

`void` is not a class and implements no protocol, and nothing can change that: extension functions do not add a protocol to a type (`fp.md` §11.5). So `void` never satisfies a constraint:

| Declaration | `T = void` | Why |
| ----------- | ---------- | --- |
| `<T>` | ✅ | No constraint |
| `<T impl P>` | ❌ | `void` implements no protocol, including `Equable`, `Hashable`, and `Copyable` |
| `<T ext C>` | ❌ | `void` extends no class |
| `<T ext C impl P>` | ❌ | Both must hold |
| `<F impl fn() -> R>`, for `F` | ❌ | `void` cannot be called |
| `<F impl fn() -> R>`, for `R` | ✅ | `R` is only the result type; it has no constraint of its own |
| `<F impl fn() -> void>` | — | Constrains `F` to callables that return nothing |
| `<C impl Iterable<T>, T>`, for `T` | ✅ | `T` has no constraint; but no collection stores `void`, so only a custom iterator gets here |
| `<T impl void>`, `<T ext void>` | ❌ Error in the declaration | `void` is neither a protocol nor a class |

A constrained parameter therefore needs no `stored`; writing both is a compile-time error, because the second says nothing new. Inside such a function, `T` is known not to be `void`, so `ptr<T>` and `.address()` are available.

The callable rows are the reason `void` is a type at all. One function serves callbacks that return a value and callbacks that do not:

```bestie
fun <R, F impl fn() -> R> timed(label: str, f: F): R {
    val start = monotonic()
    val result = f()                    // with R = void: 0 bytes, no store
    report(label, monotonic() - start)
    return result
}

val n = timed("count", countRows)       // R = int
timed("rebuild", rebuildIndex)          // R = void
```

A class can also implement a generic protocol **for** `void`. That gives `void` to the protocol as an argument, and the ordinary rule applies to the protocol's own parameter:

```bestie
protocol Job<R> {
    fun run(): R
}

class Cleanup impl Job<void> {          // ✅ Job<R> does not constrain R
    fun run() { removeTempFiles() }     // no return type: returns void
}
```

### Using `void` Values

* A parameter, field, or local may have type `void`; it takes no storage. This exists for generic code. Outside it, the compiler warns: `val x = flush()` binds nothing.
* `.address()` on a `void` binding or field is a compile-time error.
* A derived `==` skips a `void` field or payload, since two `void` values cannot differ: `Status<void>.Active(void) == Status<void>.Active(void)` is `true`.
* `own void` and `ref void` are compile-time errors: there is nothing to free or refer to.
* At the C boundary, `void` is a return type only (`api/foreign.md` §5.1).

`void` is not `never` (`exceptions.md` §4.4). `void` has one value: the function returns, with nothing to report. `never` has none: the function does not return. That is why `void` can be a type argument and `never` cannot, except as an error set: `Stream<int, never>` is a stream that cannot fail.

---

## 9. Summary

Bestie's core type surface is intentionally compact:

* Primitive numeric values behave like zero-cost value classes
* `bool`, `char`, and `str` expose explicit core operations only
* `tuple`, `array<T>`, `simd<T>`, `slice<T>`, `range<T>`, `T ?`, and `T ! E` are first-class core forms, each with exactly one spelling
* `void` is a zero-byte type with one value. A plain `<T>` accepts it; a `ptr<T>` or other storage of `T` in the declaration, an `impl` or `ext` constraint, or `stored T` refuses it. There is no `ptr<void>` (§8.5)
* `array<T>[N]` is a C array: static length in the type, always fully initialized, flat row-major in every dimension, no decay to a pointer, and `arr.length` rather than `size()`
* `simd<T>[N]` is an array that computes on all its elements at once. It has the layout of an array and the operators of its elements, and is the same program on every CPU (§5a)
* Indexing is uniform: `[i]` panics out of bounds, `[-i]` counts from the end, `[lo..hi]` slices — the same on `array<T>`, `str`, and (in lib) array-backed `List<T>`
* `slice<T>` is a borrowed, zero-copy view and the way to pass any-length data; owned copies are explicit (`.toList()` via `bestie.lib.collections`, or `copyFrom` into an array)
* Conversions are explicit, and one that can lose the value gives `T ! RangeError`. `truncateTo<T>()` keeps the low bits (§2.1)
* `ptr<T>` remains isolated in `memory.md`
* `List<T>` is a dynamic collection and lives in `bestie.lib.collections` — see `lib/collections.md`

This keeps the language small enough to reason about, while still making expressions like `5.toStr()`, `"x".isEmpty()`, `xs[-1]`, `xs[1..4]`, and `(0..10).contains(4)` feel natural and consistent.
