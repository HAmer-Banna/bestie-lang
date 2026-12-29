# bestie.lib.regex — Regular Expressions

This document defines **`bestie.lib.regex`**, Bestie's regular-expression library: `Regex`, its counterpart `BytesRegex` for input that is not text (§6), and the small set of types their matches return.

```bestie
import bestie.lib.regex
```

It sits beside `bestie.lib.strings` (`strings.md`) and deliberately does not repeat it. Section 7 draws the line between them.

---

## 1. Design Principles

1. **Linear time, always.** Matching takes time proportional to the pattern size times the input length, for every pattern and every input. There is no backtracking engine, so there is no catastrophic backtracking and no ReDoS. A gateway can match a user-supplied pattern against a user-supplied body without a timeout. This rules out backreferences and lookaround (§3.3).
2. **Compile once, at compile time when possible.** A pattern in a `const` is parsed, checked, and compiled to an automaton by the compiler. A bad pattern is a compile-time error, and the program carries the finished tables in read-only memory (§2.1). This is `vision.md` Rule 2: the convenience comes from the compiler.
3. **Matches are views, not copies.** A match refers to the input it was found in. Getting the matched text allocates nothing (§4). You own something new only where text or a list is built, and those calls say so in their name. A runtime `Regex` also keeps bounded memory of its own (§2.2).
4. **One spelling per idea.** Flags are written inline in the pattern (`(?i)`). Replacement is a literal `str` or a lambda, never a template language with its own escape rules (§5). Regex operations are methods on `Regex`, never overloads of the `str` operations in `strings.md` (§7).
5. **Freestanding.** The library uses no OS. A `const` regex matches with no allocator at all, so it works in a kernel or on a microcontroller.

---

## 2. Creating a `Regex`

`Regex` is a `class`. A compiled pattern has a size that depends on the pattern, so it is not a value type.

### 2.1 Compile-Time Patterns — `const`

```bestie
const DATE  = Regex.compile("""(\d{4})-(\d{2})-(\d{2})""")
const IDENT = Regex.compile("""[A-Za-z_][A-Za-z0-9_]*""")
```

`Regex.compile` is a named constructor (`core/oop.md` §11.12) marked `@pure`, so a call whose argument is a constant is evaluated by the compiler (`core/lang.md` §4.1). The result is a constant object in `.rodata`, as a `const` collection is (`collections.md` §5.2):

* A syntax error, or a feature outside §3, is a **compile-time error** at the declaration.
* The pattern is compiled to a **full DFA** and stored in `.rodata`. Matching is a table walk with no allocation and no warm-up.
* If the full DFA would exceed the compiler's size limit (the pattern is too large to precompute), the declaration is a compile-time error that names the limit. Make that pattern a runtime `Regex` instead (§2.2).
* Finding the groups of a match needs working memory (§4.3). The compiler knows how much, so it is on the stack. A pattern that needs more than the compiler's limit is a compile-time error as well.
* A `const` regex is immutable and may be shared across threads with no lock.

Write patterns as raw strings (`"""…"""`, `lang.md` §3.1.6). Raw strings process no escapes and no interpolation, so `\d` reaches the regex engine as written, with no doubled backslashes.

### 2.2 Runtime Patterns

```bestie
class Regex {
    @pure public init compile(pattern: str): ! RegexError
    @pure public init compile(pattern: str, limits: RegexLimits): ! RegexError
}
```

A pattern known only at run time, from configuration or a user, is compiled when the program reaches it:

```bestie
val own filter = Regex.compile(userPattern) catch |e| { return badPattern(userPattern) }    // §2.3
defer filter.free()

if (filter.isMatch(line)) { emit(line) }
```

A runtime `Regex` matches with a **lazy DFA**. It builds DFA states as the input needs them and keeps them in a cache owned by the `Regex`. The cache size is bounded by `RegexLimits`, and memory comes from the current allocator (`allocators.md`). In freestanding code with no allocator registered, `Regex.compile` with a non-constant argument is a compile-time error (`core/freestanding.md` B2), and only `const` regexes are available.

```bestie
value class RegexLimits {
    val patternSize: int = 64 * 1024     // compiled program, in bytes
    val cacheSize:   int = 2 * 1024 * 1024     // DFA states and working memory (§4.3), in bytes
}
```

A pattern whose compiled program exceeds `patternSize`, or whose working memory does not fit in `cacheSize`, fails with `RegexError.TooLarge`. Set the limits low for patterns that come from untrusted input. When the cache fills, the engine clears the states and continues. Matching slows down but stays correct and linear.

**One runtime `Regex` may be used by many threads.** Compile it once and share its address:

* Every matching method works through a `ptr<const Regex>`. Building states changes the cache and nothing that a caller can see.
* Finding the next state is one atomic load, so threads that match input of a kind seen before do not wait for each other.
* Building a new state takes a lock inside the `Regex`. This happens often at the start and rarely later. If a program matches very different input on many threads, give each thread its own `Regex`.
* Threads that look for groups at the same time each use a working area of their own (§4.3).

### 2.3 Errors

```bestie
errors RegexError {
    Syntax,          // malformed pattern
    Unsupported,     // a feature excluded by §3.3, such as a backreference
    TooLarge,        // over a limit in RegexLimits
    TooManyGroups,   // more than 15 capture groups (§3.4)
}
```

Matching itself never fails.

An error is only a number (`core/exceptions.md`), so it cannot say where the mistake is. When a person needs to know, ask for the explanation:

```bestie
fun explain(pattern: str): RegexProblem ?       // absent when the pattern is correct

value class RegexProblem {
    error: RegexError
    byteOffset: int                             // where in the pattern

    fun message(): own str                      // "missing ) for the group that starts at byte 4"
}

fun badPattern(pattern: str): own Response {
    val problem = explain(pattern) ?: return Response.badRequest("invalid pattern")
    val own text = problem.message()
    defer text.free()
    return Response.badRequest(text)
}
```

`explain` reads the pattern a second time. Only a program that shows the message pays for it, and only after a failure. For a `const` pattern the compiler prints the same message.

---

## 3. Pattern Syntax

The syntax is the common core of RE2, Rust `regex`, and Go `regexp`, so patterns move between those ecosystems unchanged.

### 3.1 Supported

| Form | Meaning |
| ---- | ------- |
| `.` | Any scalar except `\n` (with `(?s)`: any scalar) |
| `[abc]` `[^abc]` `[a-z]` | Character classes |
| `\d` `\w` `\s` | ASCII digit, ASCII word character (`[A-Za-z0-9_]`), ASCII whitespace |
| `\D` `\W` `\S` | Their negations |
| `\p{L}` `\p{Greek}` `\P{…}` | Unicode general category or script, and its negation |
| `^` `$` | Start and end of input (with `(?m)`: of each line) |
| `\b` `\B` | ASCII word boundary, and its negation |
| `*` `+` `?` `{n}` `{n,}` `{n,m}` | Greedy repetition |
| `*?` `+?` `??` `{n,m}?` | Lazy repetition |
| `a\|b` | Alternation |
| `(…)` | Capture group |
| `(?<name>…)` | Named capture group |
| `(?:…)` | Non-capturing group |
| `(?i)` `(?m)` `(?s)` `(?x)` | Flags: case-insensitive, multi-line, dot-matches-newline, verbose (whitespace and `#` comments ignored) |
| `(?i:…)` | Flags scoped to a group |
| `\` + punctuation, `\n` `\t` `\u{…}` | Escapes |

`\d`, `\w`, `\s`, and `\b` are **ASCII**, matching `char.isDigit()` in `strings.md` §8a. A backend parsing a port number or an HTTP header almost never wants `\d` to accept Arabic-Indic digits. For Unicode, ask by name: `\p{Nd}` for any decimal digit, `\p{L}` for any letter.

### 3.2 Matching Semantics

* Input is UTF-8 `str`. The engine matches **Unicode scalars**: `.` never matches half of a multi-byte character.
* Leftmost-first semantics: among matches starting at the same position, the one the pattern prefers wins (as in Perl, RE2, and Rust). Greedy and lazy repetition behave as programmers expect.
* `(?i)` uses Unicode simple case folding, with no locale (`strings.md` §7).

### 3.3 Excluded — and Why

| Feature | Why it is excluded |
| ------- | ------------------ |
| Backreferences (`\1`) | No linear-time algorithm exists. They are the main source of catastrophic backtracking |
| Lookahead / lookbehind (`(?=…)`, `(?<=…)`) | Same reason. Use a capture group and check the context in code |
| Possessive quantifiers, atomic groups | Only meaningful in a backtracking engine |
| Recursion, conditionals | Not regular; a parser is the right tool |
| A literal syntax (`/…/`, `re"…"`) | A `const` with a raw string already gives compile-time checking, so core needs no new syntax |

An excluded feature in a `const` pattern is a compile-time error. In a runtime pattern it is `RegexError.Unsupported`. It is never silently treated as a literal.

### 3.4 At Most 15 Capture Groups

A pattern may have up to **15 capture groups**, `(…)` and `(?<name>…)` together. With the whole match as group 0, that makes 16. More are a compile-time error in a `const` pattern and `RegexError.TooManyGroups` in a runtime one.

The limit gives `Captures` a fixed size, so it is a plain value that is never allocated and never freed (§4.2).

* `(?:…)` does not capture and does not count. Use it for every group whose text you do not read.
* The limit holds for every pattern, also for one that is used only with `isMatch`. So the mistake is found where the pattern is compiled, and matching never fails.
* To tell many kinds of token apart, use one pattern for each kind, or a hand-written scanner.

---

## 4. Matching

### 4.1 Operations

| Method | Returns | Allocates |
| ------ | ------- | --------- |
| `re.isMatch(s: str)` | `bool` | ❌ |
| `re.find(s: str)` | `Match ?` — the leftmost match | ❌ |
| `re.findAll(s: str)` | `Sequence<Match>`, non-overlapping | ❌ |
| `re.captures(s: str)` | `Captures ?` — the leftmost match with its groups | ❌ |
| `re.capturesAll(s: str)` | `Sequence<Captures>` | ❌ |
| `re.matchesWhole(s: str)` | `bool` — the pattern matches the entire input, as if anchored | ❌ |
| `re.split(s: str)` | `Sequence<str>`, the pieces between matches | ❌ |
| `re.replaceFirst(s, …)` / `re.replaceAll(s, …)` | `own str` (§5) | ✅ the result |

❌ means that a call gives you nothing to free. With a `const` regex, it also means that nothing is allocated at all. A runtime `Regex` grows its own bounded memory while it learns new input (§2.2) or is used by more threads (§4.3), and after that these calls allocate nothing.

`isMatch` is the fastest form: it stops at the first match, and it skips capture tracking entirely. Use it when you need only yes or no.

The sequences (`functional.md`) are lazy and store no results: each match is found when the loop asks for it. Walk them with `for/in`, or chain them. To keep the results after the input is freed, copy the text: `re.split(s).map(p => p.toStr()).toList()`. The cost is visible at the call site (`vision.md` Rule 3).

```bestie
for (m in IDENT.findAll(source)) {
    symbols.add(m.text.toStr())        // symbols: List<own str>
}
```

### 4.2 `Match` and `Captures`

`Match` and `Captures` are plain values that are never allocated. Their text is a `str`, a view of the input, so both types are views themselves (`core/types.md` §6): they cannot outlive the input, and the compiler checks it. To keep the text longer, write `m.text.toStr()`.

```bestie
value class Match {
    val text:      str     // the matched text — a view of the input, no copy
    val byteStart: int     // byte offset of the first matched byte
    val byteEnd:   int     // byte offset one past the last matched byte
}
```

Offsets are **byte** offsets, and the names say so. Every regex engine works in bytes, and a byte offset converts to a core slice in O(1): `s[m.byteStart..m.byteEnd]`. The codepoint indices used by `strings.md` would cost O(n) for every match. When you need text, use `m.text`, which is already a `str`.

`Captures` holds the input and room for 16 groups (§3.4), about 280 bytes on a 64-bit target. Only the entries of groups that the pattern has are written. To hand one on to another function, pass `c.address()` to a `ptr<const Captures>`.

| `Captures` member | Returns | Notes |
| ----------------- | ------- | ----- |
| `c[i]` | `str ?` | Group `i`; absent if the group did not take part in the match. Group 0 is the whole match. Panics if the pattern has no group `i` |
| `c["name"]` | `str ?` | Named group. Panics if the pattern has no group with that name |
| `c.text(i)` / `c.text(name)` | `str` | The same text when you know that the group took part; **panics** if it did not |
| `c.group(i)` / `c.group(name)` | `Match ?` | The group with its byte offsets |
| `c.count` | `int` | Number of groups in the pattern, including group 0: 1 to 16 |

A group that did not participate is `absent`, never `""`. An empty match and no match are different results.

```bestie
if (val c = DATE.captures(line)) {
    log("${c.text(1)}/${c.text(2)}")      // DATE cannot match without its three groups
}
```

Use `text` for a group that is part of every match, as all three are in `DATE`. Use `c[i]` for a group that may be missing, such as one followed by `?` or one side of an `|`.

Named groups read the same way:

```bestie
const KV = Regex.compile("""(?<key>\w+)=(?<value>\S*)""")

if (val c = KV.captures(line)) {
    settings.put(c.text("key").toStr(), c.text("value").toStr())    // Map<own str, own str>
}
```

### 4.3 Working Memory

`isMatch` and `find` need no memory besides the DFA. To find the **groups**, the engine passes over the matched text a second time and keeps notes for each state of the pattern. The size of these notes depends on the pattern and never on the input.

| `Regex` | Where the working memory is |
| ------- | --------------------------- |
| `const` | On the stack, for the time of the call. The compiler counts it in the stack size of the function (`core/freestanding.md` §8) |
| Runtime | In the `Regex`. `compile` allocates one area, so a program that uses the `Regex` from one thread at a time never allocates another |

When several threads look for groups with one runtime `Regex` at the same time, it allocates further areas and keeps them for the next calls. They count towards `cacheSize`. When that is full, or no memory can be had, a thread waits until another one has finished with its area. Matching therefore never fails, and the memory of a `Regex` stays within its limits.

`free()` on the `Regex` releases all areas.

---

## 5. Replacement

```bestie
fun Regex.replaceFirst(s: str, with: str): own str
fun Regex.replaceAll(s: str, with: str): own str
fun <F impl fn(Captures) -> own str> Regex.replaceFirst(s: str, with: F): own str
fun <F impl fn(Captures) -> own str> Regex.replaceAll(s: str, with: F): own str
```

* A `str` replacement is **literal**. `$1` in it is a dollar sign and a one, nothing more.
* To use the groups, pass a lambda and build the text with core string interpolation. Each piece of text it returns is copied into the result and freed:

```bestie
// 2026-11-01 → 01/11/2026
val own us = DATE.replaceAll(text, c => "${c.text(3)}/${c.text(2)}/${c.text(1)}")

// mask all but the last four digits of every card-like number
const CARD = Regex.compile("""\d{12}(\d{4})""")
val own masked = CARD.replaceAll(log, c => "************${c.text(1)}")
```

Other libraries have a replacement template language (`$1`, `${name}`, `\1`) with its own escaping rules, and it clashes with Bestie's `${…}` interpolation. Interpolation already exists in core, a lambda is inlined because it is a generic `F` (`fp.md`), and so there is nothing for a template language to add. If the regex never matches, the result is a copy of the input. When that is common, ask `isMatch` first.

---

## 6. Matching Bytes

Protocol parsers, log scanners, and binary formats often hold bytes that are not valid UTF-8. A `BytesRegex` matches a `slice<byte>`:

```bestie
const STATUS = BytesRegex.compile("""^HTTP/1\.[01] (\d{3}) """)

if (val c = STATUS.captures(buf[..n])) { … }
```

In a `BytesRegex`, `.` and negated classes match **any byte**, Unicode classes (`\p{…}`) are an error, and matches return `slice<byte>` instead of `str`. Everything else — linear time, `const` compilation, views not copies, the limit of 15 groups — is the same. `BytesRegex` and `Regex` are different types, so passing a `str` to one built for bytes is a compile-time error.

---

## 7. Overlap with `bestie.lib.strings`

Both libraries search, split, and replace. The rule is simple: **a `str` argument is always literal, and a `Regex` is always a pattern.** Nothing in Bestie interprets a `str` as a regex.

That rules out Java's best-known trap — `"a.b".split(".")` returns an empty array, because Java's `split` reads its argument as a regex. In Bestie, `"a.b".split(".")` gives `"a"` and `"b"`, and splitting on a pattern means writing a `Regex`.

| Task | Use | Why |
| ---- | --- | --- |
| Does `s` contain `"error"`? | `s.contains("error")` | A literal search is a vectorized `memchr`-style scan. It is faster than any regex and allocates no automaton |
| Split on `","` | `s.split(",")` | Literal separator |
| Split on runs of whitespace | `s.splitWhitespace()` | Common enough to have its own name |
| Split on `,` or `;` with optional spaces | `SEP.split(s)` with `const SEP = Regex.compile("""\s*[,;]\s*""")` | A pattern |
| Replace `"\r\n"` with `"\n"` | `s.replace("\r\n", "\n")` | Literal |
| Rewrite dates from one format to another | `DATE.replaceAll(s, c => …)` | Structure plus groups |
| Is `s` a number? | `s.toInt()` (`strings.md` §2) | Parses and range-checks in one step; `\d+` does neither |
| Is `c` a digit? | `c.isDigit()` (`strings.md` §8a) | One comparison |
| Validate an identifier or a token shape | `IDENT.matchesWhole(s)` | A pattern |
| Extract fields from a log line | `LINE.captures(s)` | Groups |

Rules for the two libraries:

* `bestie.lib.strings` never gains a regex overload. Its functions take `str` needles and stay literal.
* `bestie.lib.regex` never duplicates a literal operation. Where a literal is enough, the table above points to `strings.md`.
* Internally, the regex engine uses literal search for patterns that start with, or consist of, a literal. `Regex.compile("""error""")` is as fast as `contains("error")`. The choice between the two is about meaning, not speed.
* `strings.md` uses **codepoint** indices; this library returns **byte** offsets, named `byteStart`/`byteEnd` (§4.2). Use `m.text` to get from one to the other without counting.

---

## 8. Performance

| Operation | Cost |
| --------- | ---- |
| `const` compilation | Compile time only. Zero at run time |
| `Regex.compile` at run time | O(pattern size), once. Allocates the program, a bounded cache, and one working area (§4.3) |
| `isMatch`, `find` | O(input length). No allocation, except for new states of a runtime `Regex` |
| `captures` | O(input length × groups) in the worst case. The DFA finds the match, then a second pass over only the matched text recovers the groups, with working memory that does not depend on the input (§4.3) |
| `findAll`, `split` | O(input length) total, lazy; allocation as for `find` |
| `replaceAll` | O(input length) plus one allocation for the result |

---

## 9. Intentional Non-Features

* No backtracking engine, backreferences, or lookaround (§3.3)
* No regex interpretation of `str` arguments anywhere in `lib` (§7)
* No replacement template language (§5)
* No global or implicit regex cache: a pattern is compiled where it is written, once
* No literal syntax in core: `const` plus a raw string is the literal
* No locale-dependent matching

---

## 10. Summary

* `Regex` is linear-time for every pattern and every input, so it is safe on untrusted data.
* A `const` regex is checked and compiled by the compiler, stored in `.rodata`, and matched with no allocation — usable in freestanding code.
* Matches are views with byte offsets; text comes out as a `str`, a view of the input.
* Replacement uses a literal `str` or a lambda with core interpolation.
* `strings.md` handles literals, `regex.md` handles patterns, and no `str` is ever silently treated as a pattern.
