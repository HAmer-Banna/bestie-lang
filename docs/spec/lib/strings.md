# bestie.lib.strings — String Parsing and Text Operations

This document defines the **Bestie Standard String Library (`bestie.lib.strings`)**.

Core `str` (see `core/types.md` §3) is intentionally minimal — it exposes only raw byte access, codepoint access, length, and iteration. Everything higher-level — **parsing**, **substrings**, **search**, **splitting**, **trimming**, and **case conversion** — lives here.

`bestie.lib.strings` is delivered entirely as **extension functions** on `str` (and `join`, on sequences of `str`). An `own str` has them all, because it is accepted wherever a `str` is (`core/types.md` §3). This means:

* Core stays small; `str` gains no new fields or built-in methods.
* The operations still read as methods (`s.toInt()`, `s.trim()`) because extension functions are called with method syntax (`fp.md` §11).
* Every function is statically resolved and monomorphized — no dynamic dispatch, no runtime cost beyond the work itself.

```bestie
import bestie.lib.strings
```

---

## 1. Design Principles

1. **Text never changes, and the return type names the cost.** A function that selects part of the text returns a **`str`**: a view, with no copy and no allocation. A function that builds text returns an **`own str`**, which the caller owns.
2. **Codepoint-aware by default** — indices in this module are **Unicode scalar (codepoint)** indices, not byte offsets. Finding a codepoint index means counting from the start, which is O(n). Code that scans long text uses the functions whose names begin with `byte` (§4.1), which are O(1) at a known offset.
3. **Parsing is explicit and fallible** — string→value conversions return `T ! ParseError`; there is no silent default.
4. **No implicit locale** — case conversion uses Unicode default case mapping. Locale-sensitive behavior is out of scope for this module.
5. **No hidden allocation** — only the functions that return `own str` allocate, once each.

---

## 2. Parsing

String→value parsing is provided as fallible extension functions, with the shared `ParseError` (§10).

```bestie
fun str.toInt():     int     ! ParseError
fun str.toInt8():    int8    ! ParseError
fun str.toInt16():   int16   ! ParseError
fun str.toInt32():   int32   ! ParseError
fun str.toInt64():   int64   ! ParseError
fun str.toInt128():  int128  ! ParseError
fun str.toUInt():    uint    ! ParseError
fun str.toUInt8():   uint8   ! ParseError
fun str.toUInt16():  uint16  ! ParseError
fun str.toUInt32():  uint32  ! ParseError
fun str.toUInt64():  uint64  ! ParseError
fun str.toUInt128(): uint128 ! ParseError
fun str.toFloat32(): float32 ! ParseError
fun str.toFloat64(): float64 ! ParseError
fun str.toBool():    bool    ! ParseError   // "true" / "false"
```

Rules:

* Surrounding whitespace is **not** trimmed implicitly — call `.trim()` first if needed.
* Out-of-range values (e.g. an integer too large for the target type) yield `ParseError.Overflow`.
* Malformed input yields `ParseError.SyntaxError`.
* A radix-aware variant is available for integers: `fun str.toIntRadix(radix: int): int ! ParseError` (radix `2..=36`).

```bestie
import bestie.lib.strings

val port = "8080".toInt() catch |e| { 0 }
val mask = "ff".toIntRadix(16) catch |e| { 0 }   // 255
```

These mirror the total, infallible numeric `n.toStr()` from core — the inverse direction is fallible, so it is explicit here rather than in core.

---

## 3. Substrings and Slicing

`substring` is **codepoint-aware** and returns a view. Bounds are half-open, matching the `..` convention.

```bestie
fun str.substring(start: int, end: int): str   // [start, end) in codepoints
fun str.substringFrom(start: int): str          // [start, end-of-string)
fun str.take(n: int): str                        // first n codepoints
fun str.drop(n: int): str                        // all but the first n codepoints
```

Rules:

* Indices are **Unicode scalar** positions, so a substring never splits a multi-byte codepoint.
* Out-of-range indices (or `start > end`) **panic** — a violated invariant, consistent with core indexing.
* The result is a view of the same text: nothing is copied, and it cannot outlive the text it came from. To keep it longer, copy it: `s.take(8).toStr()`.

> For zero-copy **byte-level** windows, use core slicing `s[lo..hi] -> slice<byte>` (`core/types.md` §6). `substring` is the codepoint-correct counterpart, and is a view as well.

---

## 4. Search

```bestie
fun str.contains(needle: str):    bool
fun str.startsWith(prefix: str):  bool
fun str.endsWith(suffix: str):    bool
fun str.indexOf(needle: str):     int ?   // codepoint index of first match, or absent
fun str.lastIndexOf(needle: str): int ?
fun str.count(needle: str):       int     // non-overlapping occurrences
```

`indexOf` / `lastIndexOf` return `int ?` — absence is explicit, never a `-1` sentinel.

Every needle and separator in this module is a **literal** `str`. Nothing here interprets its argument as a pattern; pattern search is `bestie.lib.regex` (`regex.md` §7).

```bestie
if (val i = path.indexOf("/")) {
    val head = path.substring(0, i)
}
```

### 4.1 Searching by Byte Offset

`indexOf` counts codepoints, and `substring` counts them again. In a tokenizer that walks a large file this makes every step slower than the one before. The byte forms do the same work without counting:

```bestie
fun str.byteIndexOf(needle: str, from: int = 0): int ?    // byte offset of the first match at or after `from`
fun str.byteLastIndexOf(needle: str): int ?
fun str.byteSubstring(start: int, end: int): str          // O(1): the text between two byte offsets
```

```bestie
var start = 0
while (val end = text.byteIndexOf(";", from: start)) {
    run(text.byteSubstring(start, end))
    start = end + 1
}
run(text.byteSubstring(start, text.byteSize()))
```

* An offset from `byteIndexOf`, or from a `Match` of `regex.md` §4.2, is always on a character boundary.
* `byteSubstring` **panics** when an offset is out of range or falls inside a character, so the result is always valid text. The check looks at one byte at each end.
* The word `byte` in the name keeps the two kinds of index apart. Do not pass one where the other is expected.

---

## 5. Splitting and Joining

```bestie
fun str.split(sep: str):     SplitSequence       // each is a Sequence<str>
fun str.splitLines():        LineSequence        // splits on \n / \r\n
fun str.splitWhitespace():   WordSequence        // splits on runs of whitespace
fun str.splitOnce(sep: str): (str, str) ?        // before and after the first `sep`; absent when there is none
fun <S impl Iterable<str>> S.join(sep: str): own str    // inverse of split
```

Rules:

* `split`, `splitLines`, and `splitWhitespace` return a `Sequence<str>` (`functional.md`): each piece is found when the loop asks for it, and is a view of the original text. **Splitting allocates nothing.**
* To keep the pieces, copy them, and the cost is written out: `s.split(",").map(p => p.toStr()).toList()` is an `own List<own str>`.
* `split` on an empty separator is a **compile-time error** (ambiguous) — use `chars()` from core to iterate scalars instead.
* `split` never drops empty fields silently; `"a,,b".split(",")` yields `"a"`, `""`, `"b"`.
* `join` works on anything that gives `str` values — a split, an `array<str>`, a `List<own str>` — and allocates once:

```bestie
for (field in line.split(",")) { … }        // field: str, a view of line

val (key, value) = line.splitOnce("=") ?: return    // "path=/a=b" gives "path" and "/a=b"

val own back = "a,b,c".split(",").join("-")  // "a-b-c"
defer back.free()
```

---

## 6. Trimming and Padding

```bestie
fun str.trim():       str          // both ends
fun str.trimStart():  str
fun str.trimEnd():    str
fun str.padStart(width: int, pad: char): own str
fun str.padEnd(width: int, pad: char):   own str
```

Trimming removes leading/trailing Unicode whitespace. Padding adds `pad` until the string reaches `width` codepoints; a string already at or above `width` is copied unchanged. The `trim` functions return views.

---

## 7. Case Conversion

```bestie
fun str.toUpper(): own str
fun str.toLower(): own str
```

Rules:

* Uses **Unicode default case mapping** — no locale parameter.
* Locale-sensitive casing (e.g. Turkish dotless-i) is **not** provided here; it belongs in a dedicated internationalization library if/when one exists.

---

## 8. Other Transformations

```bestie
fun str.replace(old: str, new: str): own str   // all non-overlapping occurrences
fun str.repeat(times: int): own str            // times >= 0; 0 yields ""
fun str.reverse(): own str                      // reverses by codepoint, not byte
fun str.isBlank(): bool                     // empty or only whitespace
fun str.charCount(): int                    // number of Unicode scalars (O(n))
```

`charCount()` is the codepoint count and is **O(n)** over UTF-8 — distinct from core's O(1) `byteSize()`. This is exactly why core exposes only `byteSize()` and defers a "length" with ambiguous units to this module.

---

## 8a. `char` Classification

Core `char` keeps only conversions — `toStr()` and `toInt32()` (`core/types.md` §2.6). Classification predicates are extensions declared here, for the same reason `str` parsing is: the set grows, and none of it is knowledge a programmer must have to know what Bestie is.

| Extension | Returns | Notes |
| --------- | ------- | ----- |
| `isAscii()` | `bool` | Scalar value in `0..=127` |
| `isDigit()` | `bool` | ASCII `0`–`9` |
| `isLetter()` | `bool` | Unicode letter category |
| `isAlphanumeric()` | `bool` | Letter or digit |
| `isWhitespace()` | `bool` | Unicode whitespace property |
| `isUpper()` / `isLower()` | `bool` | Unicode case category |
| `toUpper()` / `toLower()` | `char` | Unicode default case mapping (§7); no locale |

```bestie
import bestie.lib.strings

val c: char = 'A'
val ok = c.isAscii()
```

---

## 9. Relationship to Core and `StringBuilder`

| Concern | Where |
| ------- | ----- |
| Raw byte access, codepoint access, iteration, byte slicing | core `str` (`core/types.md` §3, §6) |
| Parsing, substring, search, split, trim, case, transforms | `bestie.lib.strings` (this document) |
| Efficient repeated concatenation | `StringBuilder` (`lib/utils.md` §1) |
| Pattern matching, pattern split and replace | `Regex` (`lib/regex.md`) — a `str` argument is always literal, a `Regex` always a pattern |

For building strings in a loop, prefer `StringBuilder` over repeated `+` or `join` to avoid intermediate allocations:

```bestie
import bestie.lib.utils

val own sb = StringBuilder.new()
defer sb.free()
for (part in parts) { sb.append(part) }
val own result = sb.toStr()
```

---

## 10. Error Model

`ParseError` is declared here, in `bestie.lib.strings`. The parsers of `math.md` and `format.md` return the same one:

```bestie
errors ParseError {
    SyntaxError,
    MissingField,
    InvalidType,
    Overflow
}
```

Non-parsing operations do not fail: out-of-range substring indices **panic** (invariant violation), and search returns `int ?` rather than erroring.

---

## 11. Intentional Non-Features

* No implicit locale or culture
* No regular expressions, and no `str` argument ever read as a pattern — that is `bestie.lib.regex` (`regex.md`)
* No implicit trimming inside parse functions
* No mutation of `str` (it is immutable by definition)
* No `-1` sentinels — absence is always `T ?`

---

## 12. Summary

`bestie.lib.strings` is:

* **Extension-based** — keeps core `str` minimal while offering method-style ergonomics
* **Immutable** — a result is a view (`str`) or new text (`own str`), and the signature says which
* **Codepoint-correct** — indices are Unicode scalars, never byte offsets that split characters
* **Explicit** — parsing is fallible and visible; absence is `T ?`; allocation is at the call site

It is the practical text-processing layer on top of Bestie's deliberately small core string type.
