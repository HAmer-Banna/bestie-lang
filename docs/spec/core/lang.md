# Bestie Core — Language Syntax

## 1. Overview

Bestie is a native, compiled programming language designed from first principles for **systems programming and backend engineering**.

Bestie is not built around a single paradigm.
Object-oriented programming, functional programming, and low-level control are treated as **explicit tools**, not ideologies.

Systems and backend engineers share **one language and one memory model** — there is no "safe subset" and no walled-off `unsafe` mode. Raw pointers, manual memory, and FFI are first-class citizens, expressed through explicit, searchable constructs (`ptr<T>`, `@trusted`, manual `free`) rather than a block that implies you've left the language. Both audiences are meant to feel at home in the same core.

Bestie prioritizes:

* Compile-time resolution
* Deterministic execution
* Predictable memory layout
* Zero-cost abstractions
* Long-term stability

### First program

```bestie
import bestie.api.io.println

fun main() {
    println("Hello, Bestie")
}
```

A first program is a function, not a class. Console output talks to the outside world, so it lives in `bestie.api.io` — not in core. Interpolation (`"Hello ${name}"`) is core syntax. See §10 and §11, and `api/io.md`.

---

## 2. Core Design Principles

The Bestie compiler resolves **everything that is resolvable** at compile time, including:

* Type inference
* Generic specialization (monomorphization)
* Memory layout, padding, and alignment
* Protocol dispatch
* Inline expansion
* Ownership accounting (`own` discharged exactly once)
* `defer` / destructor placement
* Builder chains
* Error handling paths
* Loop lowering and unrolling opportunities
* Devirtualization
* Concurrency safety for ownership/sharing rules (`own` cannot be implicitly shared; `ptr` sharing is programmer-owned)

The runtime is intentionally minimal.

**Golden Rule**

> If something can be resolved at compile time, it must be.

---

## 3. Language Structure

A Bestie program consists of:

* Packages
* Modules
* Types
* Functions
* Protocols
* Annotations

The core language is **small and sealed**.

Higher-level abstractions live in:

* `lib`
* `api`
* packages that users publish

The core defines **semantic guarantees**.
Higher layers provide **convenience and extensibility**.

---

### 3.1 Lexical Structure

This section defines how source text becomes tokens. Everything here is fixed for the life of the language.

#### 3.1.1 Source Files

* A source file is **UTF-8** encoded, with no byte-order mark. A BOM is a compile-time error, not silently skipped.
* The extension is `.bst` (`modules-and-packaging.md` §2).
* Line endings may be `LF` or `CRLF`; both are read as one line terminator. Emitted diagnostics always count lines the same way.

#### 3.1.2 Comments

| Form | Meaning |
| ---- | ------- |
| `// text` | Line comment — runs to the end of the line |
| `/* text */` | Block comment — **nests**, so `/* a /* b */ c */` is one complete comment |
| `/// text` | Documentation comment on the following declaration |
| `/** text */` | Block documentation comment on the following declaration |

```bestie
// a line comment

/// The number of retries before the connection is abandoned.
/// Applies per host, not per request.
const MAX_RETRIES: int = 3

/*  Block comments nest, so this
    /* including this inner one */
    is a single comment and code below stays commented out.  */
```

Block comments nest so that commenting out a region containing comments works. An unterminated block comment is a compile-time error.

Documentation comments attach to the **immediately following** declaration; one that precedes no declaration is a compile-time error. They are consumed by `bestie doc` and are not otherwise part of program semantics. Comments are never tokens: they cannot appear inside a string literal, and a `//` inside a string is ordinary text.

#### 3.1.3 Identifiers

An identifier starts with a Unicode letter or `_`, followed by any number of Unicode letters, digits, or `_`.

* Identifiers are **case-sensitive**.
* A bare `_` is not an identifier — it is the discard pattern (§4.6).
* Identifiers are compared by exact code points. Bestie does **not** apply Unicode normalization, so two identifiers that render identically but differ in code points are different identifiers; the compiler warns when a file contains such a pair.
* There is no length limit and no sigil or prefix convention carrying meaning.

#### 3.1.3a Naming Conventions

Case in Bestie carries facts a reader can check at a glance. For a type, it says **where the name comes from**: a lowercase type is built into core and needs no import; a PascalCase type was imported or declared. For a module-level value, it says **when the value is known**: an UPPER_SNAKE_CASE name is a compile-time constant (`const`); a camelCase name is a `val`. The conventions are the same in every layer and in user code, and the compiler warns on a violation.

| Kind | Convention | Examples |
| ---- | ---------- | -------- |
| Core built-in types — no import | `lowercase` | `int`, `uint128`, `float16`, `bool`, `char`, `str`, `byte`, `array<T>`, `simd<T>`, `slice<T>`, `range<T>`, `tuple`, `ptr<T>`, `fn`, `thread`, `global<T>`, `void`, `never` |
| Every other type — lib, api, user code; classes, protocols, enums, error sets, newtypes, unions, bitfields | `PascalCase` | `List<T>`, `Map<K,V>`, `PriorityQueue<T>`, `Atomic<T>`, `Fiber`, `Decimal128`, `Heap`, `Comparable`, `Ordering`, `IoError`, `Port` |
| Functions, methods, named constructors, fields, properties, parameters, module-level `val`, local bindings (including a local `const`) | `camelCase` | `toStr`, `createSlice`, `readUnaligned`, `count`, `heap`, `shutdown` |
| Module-level `const`, and constants on a type | `UPPER_SNAKE_CASE` | `UART_BASE`, `MAX_RETRIES`, `int32.MAX`, `float64.NAN` |
| Enum variants and error-set members | `PascalCase` | `Ordering.Relaxed`, `IoError.NotFound` |
| Type parameters | One capital letter, or `PascalCase` when one letter is unclear; compile-time value parameters in `UPPER_SNAKE_CASE` | `T`, `K`, `V`, `E`, `F`, `N`, `BITS` |
| Variations of a type family | `lowercase` | `List<T>.linked`, `PriorityQueue<T>.max`, `.immutable` |
| Annotations the compiler defines (core, `annotations.md`) | `@camelCase` | `@trusted`, `@repr`, `@noInline`, `@globalAllocator` |
| Annotations a library or framework declares | `@PascalCase` | `@Test`, `@Transient`, `@Get`, `@Scheduled` |
| Packages and modules | `lowercase`, dot-separated | `bestie.lib.collections`, `bestie.api.foreign.c` |

Rules:

* **Acronyms are words.** `HttpClient`, `IpAddress`, `IoError`, `toUInt8` — never `HTTPClient` or `IOError`.
* **A value takes its own case, not its type's.** `val own ls = List<int>.new()` is camelCase, and so is the module-level `heap` (`lib/allocators.md` §4a.3); its type `Heap` is PascalCase.
* **A module-level `val` is camelCase like any other `val`.** It is a binding with storage, and it may hold state that changes, such as an `Atomic<T>` or a `global<T>`. Only a `const` is a fixed value the compiler can substitute at each use (§4.1), and only a `const` is written in capitals.
* **Promotion keeps the name stable.** A type that moves between layers keeps its spelling except for this one rule; that is why lib types are PascalCase even when used everywhere — they need an import, and the case says so.

#### 3.1.4 Reserved Words

Reserved in every position. None may be used as an identifier:

```
and         as          break       case        catch       class
const       continue    defer       deinit      else        enum
errdefer    ext         false       for         fun         if
impl        import      in          init        is          move
not         or          own         package     permits     private
protected   public      protocol    ref         return      sealed
super       switch      this        threadlocal true        try
val         var         when        while       _
```

**Contextual keywords** have meaning only in one position and remain usable as identifiers elsewhere:

| Keyword | Position | Defined in |
| ------- | -------- | ---------- |
| `get` / `set` | property accessors | `oop.md` §10 |
| `internal` | visibility modifier | `oop.md` §7 |
| `fn` | function-type prefix (`fn`, `fn[]`, `foreign fn`) | `fp.md` §6.1 |
| `type` | newtype declaration, `type X as Y` | §6.1 |
| `errors` | error-set declaration, `errors X { … }` or `errors X = A \| B` | `exceptions.md` §2.1, §3.1 |
| `foreign` | before `fun`, `val`, `var`, `class`, or `fn`, with an optional ABI tag | `api/foreign.md` §4, `freestanding.md` §6.2, `fp.md` §6.6 |
| `data` · `value` | before `class` | `oop.md` §3.1, §3.2 |
| `open` · `abstract` | before `class` | `oop.md` §3.5, §3.6 |
| `immutable` | before `class`; collection variation | `immutability.md` §2 |
| `virtual` | before `fun` in a class body | `oop.md` §2.3 |
| `override` | before `fun` in a class body | `oop.md` §6 |
| `absent` | expression position where a `T ?` is expected | `absence.md` §2 |
| `processor` | before `fun` | `metaprogramming.md` §3 |
| `export` | before `fun` or a module-level `val`, with an ABI tag | `api/foreign.md` §4.3, `freestanding.md` §5 |
| `asm` | expression, or module-level declaration | `freestanding.md` §4 |
| `stored` | before a type parameter, `<stored T>` | §7.1 |
| `union` | type declaration | `freestanding.md` §7.1 |
| `bitfield` · `at` | type declaration · bit position inside one | `freestanding.md` §7.2 |

Each carries meaning only in the position listed, so `val override = 1`, `var value: int`, `own data: Data`, `fun open(p: Path)`, and a field named `errors` are all legal, as are the member access `target.type` and the package name `bestie.api.foreign`.

`immutable`, `virtual`, and `override` are keywords rather than annotations because each changes what a declaration *is* — its layout, its dispatch, or which methods it has — and annotations in Bestie never do (`annotations.md`).

`absent` is the absent value of a `T ?`, needed because bare `return` only reaches return position and a field initializer needs a value to assign. It is **not** a null literal: it has no type of its own, is valid only where a `T ?` is expected, and cannot be compared with `==`, stored in a `T`, or dereferenced. Presence needs no counterpart — a `T` is accepted wherever a `T ?` is expected.

Built-in **type names** — `int`, `uint`, `float`, `bool`, `char`, `str`, `byte`, `array`, `simd`, `slice`, `range`, `tuple`, `ptr`, `thread`, `void`, `never` — are ordinary identifiers bound by the prelude, not reserved words. Shadowing one is legal and warned about, in exactly the way shadowing any prelude name is (§4.8.3).

#### 3.1.5 Statement Termination

A statement ends at a **newline**. The semicolon `;` is an optional separator for writing more than one statement on a single line:

```bestie
val a = 1
val b = 2

if (ready) { start(); log("started") }    // ; separates, does not terminate
```

A trailing `;` at the end of a line is legal but not idiomatic, and `bestie fmt` removes it. A statement continues onto the next line in two cases, so an expression may be wrapped freely:

* **The line cannot end there.** It ends with an open delimiter (`(`, `[`, `{`), a comma, or a binary operator.
* **The next line cannot begin a statement.** It starts with `.`, `?.`, `?:`, `catch`, `else`, `and`, or `or`. Comments and blank lines may stand between.

```bestie
val own names = users.asSequence()
    .filter(u => u.active)
    .map(u => u.name.toStr())
    .toList()

val port = parsePort(text)
    catch 8080
```

No statement begins with one of those tokens, so the rule never joins two statements by accident. A line that starts with `-`, `(`, or `[` **does** begin a new statement: put a binary `-` at the end of the line before it.

#### 3.1.6 String Literals

A `str` literal is enclosed in double quotes and is UTF-8 (`types.md` §3).

| Escape | Meaning |
| ------ | ------- |
| `\n` `\r` `\t` `\0` | Newline, carriage return, tab, NUL |
| `\\` | Backslash |
| `\"` | Double quote |
| `\'` | Single quote |
| `\$` | A literal `$` — suppresses interpolation |
| `\u{...}` | Unicode scalar by hex code point, 1–6 digits (`\u{41}`, `\u{1F600}`) |

Any other `\x` sequence is a compile-time error — there are no silently-ignored escapes.

```bestie
val path = "C:\\config\\app.toml"
val own money = "\$${amount}"       // literal $, then an interpolated value
```

**Raw strings** are delimited by `"""`. They span lines, process **no** escapes, and perform **no** interpolation — the text between the delimiters is exactly the value:

```bestie
val pattern = """\d+\.\d+"""        // backslashes are literal
val help = """
Usage: app [options]
  -v   verbose ${not interpolated}
"""
```

A raw string cannot contain `"""`. When the opening delimiter is followed immediately by a newline, that first newline is not part of the value; the closing delimiter's own line and its leading indentation are likewise excluded, and that indentation is stripped from every line.

#### 3.1.7 Character Literals

A `char` literal is enclosed in single quotes and holds exactly **one Unicode scalar** (`types.md` §2.6):

```bestie
val a = 'A'
val nl = '\n'
val emoji = '\u{1F600}'
```

The same escape table applies, except `\$` which is meaningless outside interpolation. A literal containing zero scalars, more than one scalar, or a surrogate code point is a compile-time error. `'ab'` is an error, not a truncation.

Numeric literal forms are in §8; interpolation is in §10.

---

## 4. Variables and Bindings

Bestie provides three binding forms.

### 4.1 `const` — Compile-Time Constant

`const` defines a binding whose value is resolved **entirely at compile time** — both the binding and the value are permanently immutable.

```bestie
const PI: float64 = 3.14159265358979323846
const MAX_CONNECTIONS: int = 1024
const APP_NAME: str = "bestie-server"
const BUFFER_SIZE: int = MAX_CONNECTIONS * 64   // other consts allowed
```

**Valid right-hand-side expressions:**

* Literals (`42`, `3.14`, `"hello"`, `true`)
* Other `const` values
* Arithmetic on `const` values — evaluated at compile time
* `ptr<T>.fromAddr(u)` with a `const` address — a pointer to a fixed location (`memory.md` §8.7)
* `@pure` function calls where all arguments are `const` — the call is evaluated at compile time and the result becomes the constant's value. A constructor marked `@pure`, named or not, counts as such a function (`oop.md` §11.12)
* When such a call can fail, a failure is a **compile-time error** at the declaration. The constant therefore has the plain type `T`, not `T ! E`, and no `try` is written

**Which types may be `const`.** Any type whose whole value can be computed by the compiler and stored in read-only memory:

* Primitives, `str` and `own str`, tuples, `range<T>`, `enum`, `value class`, `data class`, `array<T>[N]`, and `T ?`, when every part is such a type too
* A collection written as a literal (`lib/collections.md` §5.2)
* An object of a `class` made by a `@pure` constructor, when everything it owns is constant as well: `const DATE = Regex.compile("…")`
* `ptr<T>` at a fixed address

A `const` object lives in `.rodata` for the whole program. It has no owner, so it is written without `own` and is never moved or freed. Its `.address()` is a `ptr<const T>`, and calling a method that writes the object, or anything the object owns, is a compile-time error. A type that exists to be changed (`Atomic<T>`, `global<T>`) and a type that holds a `ref` cannot be `const`.

**Valid scopes:**

| Scope | Behavior |
| ----- | -------- |
| Module level | Placed in `.rodata`. If never addressed (no `ptr` to it), inlined as an immediate operand everywhere — zero memory access. |
| Class / protocol body | Same as module level; scoped to the type namespace. |
| Function body (local const) | Same as module level; the name is local. No stack slot in either case, so a pointer to it stays valid after the function returns. |

**Invalid:**

* `const` whose RHS contains a runtime value (`val`, `var`, function return, I/O) — compile error
* `const` function parameter — parameters are always runtime values; use a compile-time value parameter (`fun <const N: int>`, §7.2) instead

**Object file behavior:**

A `const` that is never taken by address compiles to **zero bytes of data** — the value is substituted as an immediate operand at every use site. When its address is taken, it occupies a single slot in `.rodata` shared across the entire binary. `MAX_CONNECTIONS.address()` is a `ptr<const int>`: a constant can be handed to any function that takes a `ptr<const T>`, C functions included, without first copying it into a variable.

```bestie
// function-level const: inline into every use, no stack frame impact
fun circleArea(r: float64): float64 {
    const TAU: float64 = 6.28318530717958647692
    return TAU * r * r / 2.0     // TAU is an immediate in the generated instruction
}
```

---

### 4.2 `val` — Immutable Binding (Default)

`val` defines an immutable binding to a value.

The **binding is immutable**.
The **value mutability depends on its type**.

Properties:

* Runtime values allowed
* Preferred default
* Encourages value-oriented programming

**File-level `val` must have an immutable type** — a naturally immutable type (`immutability.md` §3; a `str` there must be constant text), an `immutable class`, or an `immutable` collection variation. The built-in storage types `Atomic<T>` and `global<T>` are allowed too, because every access to them is explicit, and so is a `ptr<T>`, whose address is fixed. `var` is forbidden at file scope entirely (§4.3), so this closes the remaining path to shared mutable module state: a file-level `val List<int>` would be a rebinding-proof name pointing at a freely mutable object visible to every function in the file.

```bestie
val limits : List<int>.immutable = ...   // ✅ mutation API unavailable
val cache  : List<int>           = ...   // ❌ file-level val must be immutable
```

**No code runs to initialize a file-level `val`.** Its initializer must be one of these:

* a constant expression (§4.1), which includes `Atomic<T>.new(…)` and `global<T>.new(…)` with constant arguments, and a memberwise `init` whose arguments are constant
* the address of a function or of another module-level `val`, which the linker fills in (`freestanding.md` §6.2)

The value is therefore complete before the first instruction of the program. There is no initialization order between files or modules, no initializer that can fail, and nothing to tear down at the end. Two tables may hold each other's address; two values that need each other's *value* are a compile-time error that shows the cycle. What is known only at run time, such as a configuration or a connection, is created in `main` and passed down. Being static data, a file-level `val` has no owner and is written without `own`.

> **Two axes of `val` — binding vs. field.** The `val` keyword is used in two distinct positions, and they mean different things:
> * **`val` binding** (`val x = ...`) — the *binding* cannot be rebound. For a value type the binding *is* the value, so the value is frozen as well, and `.address()` gives a `ptr<const T>`. For a `class` the binding only names the object: the object can still change, and `.address()` gives a `ptr<T>` (`core/memory.md` §8.3).
> * **`val` field** (`val own name: str` in a class / `data class` body) — the *field* itself cannot be mutated after construction. Field-level immutability is defined in `core/oop.md` (field declarations and accessors) and summarized per type in `core/immutability.md`.
>
> In short: a `val` binding means "this name cannot be rebound"; a `val` field means "this field cannot be mutated." The keyword is the same; the axis is different. Neither can be bypassed by taking an address.

> For a complete per-type breakdown of what `val`, `immutable`, and `const` each prevent, see `core/immutability.md`.

---

### 4.3 `var` — Mutable Binding (Restricted)

`var` defines a mutable binding and is deliberately restricted.

Allowed only:

* Local variables, and parameters that the function changes for itself (`memory.md` §6.1)
* Fields and properties of a `class` or a `value class`. A `val` of a `value class` freezes its `var` fields too (`immutability.md` §4)
* `threadlocal var` (`concurrency.md` §7) and `foreign var` (`freestanding.md` §6.2), which are the only two forms at file scope

Disallowed:

* File scope in any other form
* Protocols
* `data class`, `immutable class`, and `enum` declarations

---

### 4.4 One Declaration Form

There is no comma-separated multiple-declaration form. `val x, y, z = 5, 6, 3` is not Bestie — declare each binding on its own line, or destructure a tuple (§4.5):

```bestie
val x = 5
val y = 6
val z = 3

val (a, b, c) = (5, 6, 'c')     // ✅ destructuring — heterogeneous, one value
```

The comma form was a second spelling for destructuring with an arbitrary extra restriction (all values had to share one type), and it read as if a tuple were being built when none was. Tuple destructuring already covers the case, without the restriction.

---

### 4.5 Tuples and Destructuring

Tuples are **first-class heterogeneous value types**.

```bestie
val (x, y, z) = (5, 6, 'c')
val (own name, age) = readPerson()      // (own str, int): we own the text now
```

Properties:

* Heterogeneous allowed
* Compile-time layout known
* No implicit allocation
* Explicit tuple semantics via parentheses

---

### 4.6 Ignoring Values with `_`

`_` explicitly discards values without creating bindings.

Properties:

* No lifetime
* No storage
* Compile-time only
* Suppresses unused diagnostics

---

### 4.7 Definite Assignment

Bestie enforces **definite assignment** for all local bindings.
A `val` or `var` must be assigned before it is read. Reading an uninitialized local is a **compile-time error**.

```bestie
val x: int
print(x)       // ❌ compile-time error: 'x' used before initialization

val y: int = 5
print(y)       // ✅
```

The compiler tracks every reachable control-flow path. A binding that may be uninitialized on **any** path is rejected:

```bestie
val result: int

if (cond) {
    result = 42
}
print(result)   // ❌ compile-time error: 'result' may not be initialized on the false branch
```

Correct forms:

```bestie
val result: int = if (cond) 42 else 0   // ✅ always initialized

fun maybeAnswer(): int ? {
    if (cond) { return 42 }
    return                          // ✅ absence is explicit
}
val result = maybeAnswer()
```

Rules:

* No implicit zero-initialization of locals — the programmer is always in control
* Conditional initialization requires either a guaranteed `else` branch or `T ?`
* The same rule applies inside loops — a binding declared before a loop must be assigned before the loop can read it
* `val` bindings assigned exactly once satisfy definite assignment; assigning a second time is a compile-time error

---

### 4.8 Blocks, Scopes, and Shadowing

Bestie uses **lexical (static) scoping**. Every name is resolved at compile time against the textually enclosing scopes — never at runtime.

#### 4.8.1 Blocks

A block is a brace-delimited group of statements `{ ... }`. Every block introduces a **new nested scope**.

```bestie
fun example(): void {
    val a = 1
    {
        val b = a + 1     // inner block can see `a`
        print(b)
    }
    // `b` is not visible here — its scope ended with the inner block
}
```

Properties:

* A block scope begins at `{` and ends at the matching `}`
* Bindings declared in a block are destroyed (and `defer`s run, see section 23) when the block exits
* Inner scopes can read names from enclosing scopes; enclosing scopes cannot see names declared in inner scopes
* The bodies of `if`, `switch`, loops, and function literals are blocks and follow the same rules

#### 4.8.2 Scope Kinds

| Scope | Introduced by | Notes |
| ----- | ------------- | ----- |
| Module / file | top of a file | `var` is forbidden here except as `threadlocal var` or `foreign var` (§4.3); file-level `val` must have an immutable type (§4.2) |
| Type body | `class` / `data class` / `protocol` / `enum` | members and `const`s live in the type namespace |
| Function | `fun` parameter list + body | parameters live in the function's top scope |
| Block | `{ ... }` | including `if`/`switch`/loop bodies and function-literal bodies |

Name resolution proceeds **innermost-out**: the compiler searches the current scope first, then each enclosing scope, stopping at the first match.

#### 4.8.3 Shadowing

A binding may **shadow** a binding of the same name from an **enclosing** scope. The inner name hides the outer one for the remainder of the inner scope; the outer binding is untouched and becomes visible again once the inner scope ends.

```bestie
val x = 10

fun f(): void {
    print(x)          // 10 — the outer `x`
    val x = 20        // shadows the outer `x` within this function body
    print(x)          // 20
    {
        val x = 30    // shadows again in this block
        print(x)      // 30
    }
    print(x)          // 20 — inner block ended
}
```

Rules:

* Shadowing is allowed **only across nested scopes**. The inner declaration must live in a strictly more nested scope than the binding it shadows.
* **Redeclaring a name in the same scope is a compile-time error** — there is no same-scope shadowing or rebinding via re-declaration. (Mutating an existing `var` with `=` is assignment, not shadowing.)
* A local binding may shadow a function parameter (the body block is nested relative to the parameter scope); two parameters may **not** share a name.
* Shadowing never changes the type or mutability of the outer binding — each binding is independent.
* Shadowing is purely lexical and resolved at compile time. It involves no dispatch and no runtime cost.

The compiler may emit a **lint warning** for shadowing that is likely unintentional, but shadowing across scopes is legal.

#### 4.8.4 Shadowing vs. Overriding

Shadowing and overriding are unrelated mechanisms and must not be confused:

| | Shadowing | Overriding |
| --- | --------- | ---------- |
| Applies to | local bindings / variables | `virtual` methods in a class hierarchy |
| Mechanism | a name in an inner scope hides one in an outer scope | a subclass replaces a base method's implementation |
| Resolution | lexical, **compile time** | dynamic dispatch, **runtime** (vtable or sealed tag) |
| Requires | nothing — just a nested declaration | `virtual` on the base, `override` on the subclass |
| Cost | zero | one dynamic dispatch |

Crucially, Bestie has **no member hiding**. A subclass cannot silently redeclare a base field or non-`virtual` method to shadow it:

* Redeclaring an inherited **field** is a compile-time error.
* Redeclaring a non-`virtual` **method** is a compile-time error — there is no static "method hiding" as in some languages.
* The only legal way for a subclass to provide a new implementation of an inherited method is to **override** a `virtual` method with `override`.

This keeps method resolution unambiguous: a call either dispatches statically to a single definition or dynamically to a `virtual` override. See `core/oop.md` §6 (Inheritance & Override Rules) for the full override semantics.

---

## 5. Types

### 5.1 Primitive Types

Primitive value types map directly to machine types:

| Type                              | Width         | Notes                                    |
| --------------------------------- | ------------- | ---------------------------------------- |
| `int8`, `int16`, `int32`, `int64`, `int128` | Fixed | Signed integers, explicit width          |
| `uint8`, `uint16`, `uint32`, `uint64`, `uint128` | Fixed | Unsigned integers, explicit width   |
| `byte`                            | 8-bit         | Alias for `uint8`. Used for raw memory.  |
| `int`                             | Pointer-sized | Signed. Equivalent to C `intptr_t`. Use for indices, sizes, offsets. |
| `uint`                            | Pointer-sized | Unsigned. Equivalent to C `uintptr_t` / `size_t`. |
| `float16`, `float32`, `float64`   | 16 / 32 / 64-bit | IEEE 754 binary16 / binary32 / binary64 |
| `bfloat16`                        | 16-bit        | Storage format, converted to `float32` for computing |
| `float`                           | Target-default | The platform's natural IEEE-754 float (`float64` on all current mainstream targets). Use when you want "a float" without committing to a width. |
| `bool`                            | 1-bit logical | `true` / `false`                         |
| `char`                            | 32-bit        | Unicode scalar value (valid codepoint)   |

`double` does not exist. Use `float64`.

**There are no width modifiers.** Bestie has no `long`, `short`, `long long`, `unsigned`, or `long double`: every name states its width, so it means the same thing on every target. C's `long` is 64 bits on Linux and 32 on Windows; `int64` is 64 bits everywhere. C's platform-dependent types exist only at the C boundary, as `c.long` and its relatives (`api/foreign.md` §5.4).

**`int` and `uint` — pointer-sized by design:**

`int` and `uint` are not ambiguous — their width is the pointer width of the target platform. They exist specifically for indices, sizes, counts, and pointer arithmetic. Using `int32` or `int64` is correct when the bit width matters independently of the platform.

Mixing `int` with fixed-width types (`int32`, `int64`, etc.) requires an explicit cast. No silent narrowing or widening.

**`float` — target-default by design:**

Like `int` and `uint`, `float` is resolved at compile time to the platform's natural floating-point type — `float64` on every current mainstream target. It is the backend-friendly default for general-purpose math when you do not want to commit to a width; reach for `float32` or `float64` explicitly when the bit width matters (storage layout, SIMD, wire formats, GPU interop).

Mixing `float` with fixed-width float types (`float16`, `float32`, `float64`) requires an explicit cast. No silent narrowing or widening.

**`int128` / `uint128`, `float16`, and `bfloat16`** are specified with the other numeric types in `types.md` §2.2–§2.4.

**`byte` and `uint8`:**

`byte` is an alias for `uint8`. They are the same type — no cast required between them. `byte` is the idiomatic name when working with raw memory, buffers, and binary data. `uint8` is idiomatic when the numeric value matters.

All primitives:

* No headers
* Stack-friendly
* No deallocation
* Deterministic layout

---

### 5.2 Core Value Types

Includes:

* `str` (immutable, UTF-8) — a view of text; `own str` is its owner (`types.md` §3)
* `tuple`
* `ptr<T>`

**`str` and `char` indexing:**

`str` is UTF-8 encoded. Two indexing modes exist to separate speed from correctness:

| Operation        | Returns | Meaning                                      |
| ---------------- | ------- | -------------------------------------------- |
| `s[i]`           | `byte`  | Raw UTF-8 byte at byte offset `i`. C-speed.  |
| `s.char(i)`      | `char`  | Unicode scalar at codepoint index `i`.       |
| `s.chars()`      | iterator over `char` | Full Unicode iteration.         |

`s[i]` is direct memory access — fast, no validation. Use it when you are working with bytes.
`s.char(i)` is the human-readable path — validates and decodes. Use it when you care about characters.

`s[i]` returns `byte` (not `char`) because UTF-8 is variable-width: byte indexing is O(1), whereas codepoint indexing would be O(n) on a UTF-8 buffer. Bestie keeps `[]` as the O(1) byte path rather than hiding a decode behind it. See `core/types.md` §3 for the full rationale.

No hidden cost. The fast path stays fast. The correct path is explicit.

Properties:

* Binding immutability defaults to `val`/`const`
* Value mutability depends on type qualifiers
* Efficient copy semantics
* No hidden allocation

---

### 5.3 Core Collections

Bestie includes exactly one collection in the core language: `array<T>`.

`array<T>` is built-in and available without `import`.
It is a C array: a length fixed at compile time and part of the type, contiguous storage with C's layout, and index-based access (`types.md` §5).

`{1, 2, 3}` is an **array**, not a Python/Java `List`. A growable sequence is `List<T>` in `bestie.lib.collections` — write `val xs: List<int> = {1, 2, 3}`. That annotation is how a newcomer opts into growth; the default stays the cheap form.

Core `array<T>` supports:

* `array<T>[] = {v1, v2, ...}` — length inferred from a literal
* `array<T>[N].fill(v)` / `array<T>[N].from(f)` — length `N`, every element initialized
* Always full: no uninitialized element, no `add`, no capacity
* `arr.length` — the element count, a compile-time constant
* Indexing via `arr[i]` and assignment via `arr[i] = value` on a `var` array — panics on out-of-bounds access, compile error for an out-of-range constant index
* Multi-dimensional `array<T>[R][C]` — one flat row-major block, identical to C

All dynamic and higher-level collections live in `bestie.lib.collections`, including:

* `List<T>` — dynamic, resizable, with `linked` and future sequence variations
* `Set<T>`
* `Map<K,V>`
* `Deque<T>`
* `PriorityQueue<T>` — `max` or `min` ordering

Example:

```bestie
var arr : array<int>[5] = array<int>[5].fill(0)

// Direct bracket syntax works for both reads and writes —
// equivalent to calling arr.get(i) and arr.set(i, value)
arr[0] = 10          // assign directly by index
val x = arr[2]       // read directly by index
val first = arr.get(0)   // method form also valid
val n = arr.length   // 5
```

---

### 5.4 Literal Type Inference and Disambiguation

Bestie uses the **binding's declared type** to resolve what a `{...}` or `{k: v, ...}` literal means. When no type is declared, the compiler applies a **default inference rule**.

#### Default inference rules (no type annotation)

| Literal form | Inferred type | Example |
| ------------ | ------------- | ------- |
| `{v, v, ...}` | `array<T>` | `val s = {1, 2, 3}` → `array<int>` |
| `{k: v, k: v, ...}` | the default `Map<K,V>` | `val own m = {1: "a", 2: "b"}` → `Map<int, own str>` |

`{1, 2, 3}` without a type annotation is always an `array<int>`, never a `List` or `Set`. This is intentional: the default is the most efficient, lowest-overhead form.

A key-value literal infers `Map<K,V>` in its **default representation**. Core fixes that the type is `Map<K,V>` and that `K` must satisfy the cited `hash()` (§27); *which* representation is the default, and what other representations exist, is `bestie.lib.collections`' decision — see `lib/collections.md` §3.1. Core does not name the variation menu, so lib can extend it without a language change.

#### Explicit disambiguation

When the desired type differs from the default, an explicit type annotation on the binding overrides inference:

```bestie
val a = {1, 2, 3}                       // array<int>   — default
val own b : List<int>    = {1, 2, 3}    // List<int>    — explicit
val own c : Set<int>     = {1, 2, 3}    // Set<int>     — explicit
val own d : Deque<int>   = {1, 2, 3}    // Deque<int>   — explicit

val own e = {1: "a", 2: "b"}            // Map<int, own str> — default representation
val own f : Map<int, own str>.linked = {1: "a"} // explicit variation (see lib/collections.md)
```

An `array` is a value. Every other type here is a `class`, so the binding owns the new object and says `own` (`memory.md` §5.1).

The annotation drives the entire resolution — no ambiguity, no implicit coercion between types.

#### Compiler hints for partial annotation

When only a variation needs to change (not the full type), the annotation can target just the variation:

```bestie
val own g : Map<own str, int>.tree = {"x": 1, "y": 2}   // tree-backed map from literal
val own h : List<int>.linked  = {1, 2, 3}               // linked list from literal
```

#### Rules

* Without a type annotation, `{v, ...}` **always** resolves to `array<T>` — never `List`, `Set`, or `Deque`
* Without a type annotation, `{k: v, ...}` **always** resolves to `Map<K,V>` in its default representation
* `{}` is an empty collection of the annotated type. With no type to go by, it is a compile-time error
* The compiler never silently picks a different collection type from a literal — it either uses the annotation or the default
* A mismatched annotation is a compile-time error: `val x : Set<int> = {1: 2}` is rejected because a map literal cannot satisfy a `Set<int>` type
* A string literal in a collection literal is an `own str` element, with no copy, because constant text can be owned for free (`types.md` §3). In an `array` it is a `str`: `{"a", "b"}` is an `array<str>`
* Multi-dimensional array literals follow the same rule: `{{1,2},{3,4}}` without annotation infers `array<int>[2][2]`. The literal must be rectangular

---

## 6. Casting and Type Rules

Bestie requires **explicit casting**.

No implicit numeric promotion or narrowing is allowed.

---

### 6.1 Type Aliases — Newtypes (`type X as Y`)

`type X as Y` declares a **newtype**: a distinct type with the same underlying representation as `Y`.

```bestie
type Meters as float64
type Seconds as float64
```

**Properties:**

* `X` is a distinct type from `Y` — they cannot be used interchangeably
* No implicit conversion in either direction
* Zero runtime overhead — same memory layout as `Y`. A type with a range may be stored in fewer bytes (§6.2)
* `X` automatically inherits all methods and operators of `Y`. An operator that gives a `Y` for two `Y`s gives an `X` for two `X`s; a method keeps the signature it was declared with. A type with a range is different (§6.2, *Arithmetic*)
* `X` may implement additional protocols

**Casting:**

```bestie
val m: Meters  = 10.0 as Meters    // wrap
val raw: float64 = m as float64    // unwrap
```

**Type safety:**

```bestie
val m: Meters  = 10.0 as Meters
val s: Seconds = 5.0 as Seconds

val bad = m + s    // ❌ compile error: Meters and Seconds are distinct types
val good = m + m   // ✅ Meters inherits float64's + operator
```

**If full interchangeability is needed**, use the original type directly. `type X as Y` is always a newtype — there is no alias-without-distinction form.

---

### 6.2 Value Range Constraints (`in`)

A type may carry a **compile-time value range** using the `in` keyword. The range becomes part of the type's invariant — the compiler treats it as a guaranteed fact at every use site.

```bestie
type Score       as int32   in 0..=100
type Port        as uint16  in 1..=65535
type Probability as float64 in 0.0..=1.0
type AsciiChar   as uint8   in 0..=127
```

Range constraints work on **any numeric type** — integers, unsigned integers, and floats.

---

#### Construction

A constrained value must be constructed explicitly. The compiler validates at the construction point — never at use sites.

**From a compile-time constant** — validated at compile time, zero runtime cost:

```bestie
const MAX: Score = 100 as Score   // ✅ 100 is in 0..=100 — compile-time verified
const BAD: Score = 200 as Score   // ❌ compile error: 200 out of range 0..=100
```

**From a runtime value** — validated at runtime, returns an error on failure:

```bestie
val s = try (userInput as Score)   // ✅ returns ! RangeError if out of range
```

The check is a single compare + conditional branch at the construction site. After that, the value is trusted everywhere.

**Unchecked construction** — for performance-critical paths where the programmer can guarantee the value is in range:

```bestie
@trusted val s = (userInput as Score)   // no runtime check — programmer's responsibility
```

`@trusted` suppresses the check. It is visible in code review and searchable. It carries the same responsibility as `ptr<T>` — correctness is on the programmer. Out-of-range values in a `@trusted` cast produce undefined behavior.

---

#### Inline Constraints on Parameters

Range constraints can be applied inline on function parameters without declaring a named type:

```bestie
fun setVolume(level: int32 in 0..=100): void { ... }
fun lerp(t: float64 in 0.0..=1.0, a: float64, b: float64): float64 { ... }
```

An inline constraint is an anonymous constrained type. The same construction and validation rules apply at the call site.

---

#### Arithmetic

**The result of arithmetic on a constrained type is the underlying type**, because the result may be outside the range:

```bestie
type Port as uint16 in 1..=65535

val port = 8080 as Port
val next = port + 1                       // uint16, not Port
val ok: Port = try ((port + 1) as Port)   // checked once, where the range matters again

port < 1024                               // comparisons work as before
```

* Both operands have the same constrained type, or one is a literal, which takes the underlying type.
* `var p: Port` has no `p += 1`: the sum is a `uint16`. Write the conversion.
* The compiler still knows the ranges of the operands. The sum of two `int32 in 0..=100` cannot overflow, so no overflow check is emitted.

---

After construction, the range is a fact the compiler uses: one check at the construction site, then no repeated checks, possible bounds-check elimination, niche tags, and overflow proofs. That is a compiler obligation, not something you write. See `docs/compiler/compiler-architecture.md` (layout compaction).

#### Rules

* The `in` range uses the same `..` (exclusive) / `..=` (inclusive) syntax as range literals
* Both bounds must be **compile-time constants**
* The range must be a valid subrange of the underlying type's full range — `uint8 in -1..=100` is a compile error
* `const` construction is always compile-time validated — no runtime check, no code emitted
* Runtime construction via `try (x as T)` emits one check at the construction site only
* Range information propagates through `type X as Y in range` — the newtype inherits the constraint
* Two constrained types with different ranges are distinct types even if they share the underlying type
* In memory, a constrained integer takes the narrowest width that holds its range: `sizeOf(Score)` is 1, although `int32` has 4 bytes (`memory-layout.md` §4.3). A `ptr<Score>` therefore does not point at an `int32`

---

### 6.3 Compact Representation Guarantee

The compiler is **obligated** to use a compact representation for every type — enum tags, niches, sealed-class tags, `bool`, `char`, and packed class fields. You do not opt in. There is no `@layout` / `@stable` escape hatch in core; FFI that must match a C header uses `bestie.api.foreign` (`@repr(C)`).

The layout rules themselves — field placement, size vs. stride, type words, tags, niches, and the header-free allocator — are specified in `memory-layout.md`. How the compiler implements them: `docs/compiler/compiler-architecture.md` (layout compaction).

---

## 7. Generics

Generics are **compile-time only**.

Properties:

* Full monomorphization
* No runtime type information
* No type erasure
* Predictable layout and performance

---

### 7.1 Generic Constraints

Generic type parameters may be constrained using `ext` and `impl`, consistent with the rest of the type system.

**Protocol constraint:**

```bestie
fun <T impl Comparable> sort(data: slice<var T>): void
fun <T impl Hashable> dedupe(xs: slice<T>): own List<T>
```

**Class constraint:**

```bestie
fun <T ext Shape> render(t: ptr<const T>): void
```

**Multiple constraints of the same kind** — comma-separated, no need to repeat the keyword:

```bestie
fun <T impl Comparable, Hashable> index(t: ptr<const T>): int
```

**Mixed constraints** — restart with the new keyword:

```bestie
fun <T ext Animal impl Printable, Serializable> describe(t: ptr<const T>): own str
```

**Multiple type parameters:**

```bestie
fun <K impl Hashable, V> lookup(m: ptr<const Map<K, V>>, key: Read<K>): Read<V> ?    // Read: lib/utils.md §2.4
```

**Constraints on types and protocols:**

```bestie
data class Pair<T impl Equable> {
    first: T
    second: T
}

protocol Container<T impl Hashable> {
    fun contains(item: T): bool
}
```

Rules:

* `T ext X` — `T` must be a subclass of `X` (`X` must be `open` or `abstract`)
* `T impl P` — `T` must implement protocol `P`
* Comma continues the current `impl` or `ext` group
* A new `impl` / `ext` keyword starts a new group
* All constraints are AND semantics — every constraint must be satisfied
* **A type parameter may have a default**, written after `=`: `protocol Addable<T = Self, R = Self>`. Parameters with a default come last, and a use may leave them out. `Self` is the type that implements the protocol. So `T impl Comparable` means `T impl Comparable<T>`, and `T impl Addable` means that adding two `T`s gives a `T`. A default is used only for an argument that nobody wrote in a **type**; for a function call, the arguments are inferred as below, and a parameter that cannot be inferred is still an error
* Violations are **compile-time errors**
* A plain parameter `x: T` is a copy, so the function accepts only copyable types there. `x: ptr<const T>` accepts every type, and is the form for code that only reads (`memory.md` §6.1)
* No runtime dispatch introduced — still fully monomorphized. For this reason a `virtual` or `abstract` method has no type or value parameters of its own (`oop.md` §6.1)
* `stored T` — `T` may be any type except `void`. `stored` goes before the name, as `const` does for a value parameter (§7.2), and applies to that one parameter: `<K impl Hashable, stored V>`. A parameter with an `impl` or `ext` constraint does not take it, because `void` satisfies neither

**`void` as a type argument.** A plain `<T>` accepts `void`, so one generic function covers callables that return a value and callables that return nothing. `void` is refused when the declaration stores or points at `T` (`ptr<T>`, `slice<T>`, `List<T>`, …), when `T` has an `impl` or `ext` constraint, or when it is declared `stored T`:

```bestie
fun <R, F impl fn() -> R> timed(label: str, f: F): R    // R may be void
class Task<R> { var result: R ? }                       // R may be void
class Buffer<T> { val data: ptr<T> }                    // T may not: ptr<void> does not exist
fun <T impl Comparable> max(a: T, b: T): T              // T may not: void implements no protocol
class Cell<stored T> { var value: T }                   // T may not: the author says so
```

The full rules, including `enum`, `ptr`, and constraints, are in `types.md` §8.5.

#### Parameters that appear only in a constraint

A type parameter may be named nowhere in the signature except inside another parameter's constraint. It is then **inferred from the constraint**, once the constrained parameter is known:

```bestie
fun <C impl Iterable<T>, T, R, F impl fn(T) -> R> map(xs: C, f: F): own List<R>

val own ys = map(nums[..], x => x * 2)     // nums: List<int>
// C = slice<int> — from the argument
// T = int        — from slice<int> impl Iterable<int>
// F = the lambda's own type; its parameter x is typed int from fn(T)
// R = int        — from the lambda's return type
```

Here `T` appears only in `C`'s constraint. Resolution runs in dependency order: `C` is fixed by the argument, then `Iterable<T>` is matched against `C`'s implementation to yield `T`, then the lambda is checked against `fn(T) -> R` — which types its untyped parameter (`fp.md` §7.2) — and `R` follows from its body.

Rules:

* A type may implement a given protocol **at most once** — `impl Iterable<int>` and `impl Iterable<str>` on one type is a compile-time error. Without that rule the match above would be ambiguous, and the rule is worth having on its own: two iteration orders behind one `for/in` is exactly the surprise Bestie avoids.
* Inference is a single pass in dependency order. There is no unification across the whole signature and no backtracking — that is what keeps it linear, per `platform.md` §1.
* A cycle among constraints (`<A impl P<B>, B impl Q<A>>`) is a compile-time error, not a fixpoint search.
* An argument-less call site that leaves a parameter unconstrained requires an explicit type argument; the compiler never guesses a default.

This is the mechanism that makes generic collection code practical. Because collection variations are invariant (`lib/collections.md` §3.3), `fun sum(xs: ptr<const List<int>>)` accepts array-backed lists only; `fun <C impl Iterable<int>> sum(xs: C)` accepts every variation, passed as `ids.address()`, plus `array<int>`, `slice<int>`, and `range<int>` (`lib/utils.md` §2.3).

### 7.2 Compile-Time Value Parameters — `const N: int`

A generic parameter may be a **compile-time value** instead of a type. Its main use is the length of an array, so that one function or type serves every length and is still compiled for each one exactly:

```bestie
fun <T impl Addable, const N: int> sum(xs: array<T>[N]): T {
    var total = xs[0]
    for (i in 1..N) { total += xs[i] }
    return total
}

val a : array<int>[] = {1, 2, 3}
val b : array<int>[] = {1, 2, 3, 4, 5, 6, 7, 8}
sum(a)        // N = 3 — inferred from the argument's type
sum(b)        // N = 8 — a second instantiation
```

Each instantiation knows `N` as a constant, so the bounds checks fold away and a small loop may be fully unrolled. This is what a C++ template over `std::array<T, N>` or a Rust `const N: usize` parameter produces — and what Go cannot express at all.

Generic types take value parameters the same way:

```bestie
value class Vec<T, const N: int> {
    e: array<T>[N]
}

type Vec3 as Vec<float32, 3>
type Mat4 as Vec<float32, 16>
```

Rules:

* A value parameter is written `const NAME: Type`. `Type` is an integer type, `bool`, or `char` — values with exact equality, so two instantiations are the same type exactly when their arguments are equal.
* Inside the generic body a value parameter is a `const`: it may size an array, appear in a `when` condition, and be used anywhere a `const` is valid (§4.1).
* A value parameter is **inferred** only from a bare occurrence in a parameter's type — `array<T>[N]` infers `N`; `array<T>[N * 2]` does not. Otherwise it is given explicitly: `zeros<float32, 16>()`. This keeps inference the single linear pass of §7.1.
* Arithmetic on value parameters is allowed in types and bodies — `fun <const N: int> halve(xs: array<int>[N]): array<int>[N / 2]` — and is evaluated per instantiation. A result that is not a valid length (negative, overflowing) is a compile-time error at that instantiation.
* A value parameter may carry a range, with the same `in` syntax as range-constrained types (§6.2): `fun <T impl Addable, const N: int in 1..=4096> sum(...)`. An instantiation outside the range is a compile-time error at the call site — `sum` of an empty array is rejected before it can read `xs[0]`.
* Each distinct value is a separate instantiation. When a function would be instantiated for many lengths and gains nothing from knowing `N`, take a `slice<T>` instead — one instantiation, one extra length word.

---

## 8. Numeric Literals

Bestie supports explicit numeric literal forms for systems-level clarity.

### 8.1 Integer Literals

| Form              | Example        | Notes                              |
| ----------------- | -------------- | ---------------------------------- |
| Decimal           | `1000000`      | Standard                           |
| Decimal separated | `1_000_000`    | Underscore separator, any position after first digit |
| Hexadecimal       | `0xFF`         | Case-insensitive (`0xFF` = `0XFF`) |
| Binary            | `0b1010_1100`  | Separators allowed                 |
| Octal             | `0o777`        | Explicit prefix — no bare `077`    |

```bestie
val mask: uint32  = 0xFF00_FF00
val flags: uint8  = 0b0000_1111
val perms: uint16 = 0o755
val million: int  = 1_000_000
```

### 8.2 Float Literals

| Form                | Example       |
| ------------------- | ------------- |
| Standard            | `3.14`        |
| Scientific notation | `1.5e10`      |
| Negative exponent   | `2.0e-4`      |
| Separated           | `1_234.567_8` |

```bestie
val pi:    float64 = 3.141_592_653
val small: float32 = 1.0e-9
```

### 8.3 Type Suffixes

Literal type is inferred from context. When explicit typing is needed, use `as`:

```bestie
val x = 255 as uint8
val y = 3.14 as float32
```

No implicit promotion. No suffix syntax — `as` keeps it consistent with the rest of casting.

**A minus sign written directly before a number is part of the literal**, wherever a value may begin. So `-128 as int8`, `val x: int8 = -128`, `case -1`, and `-5.abs()` (which is `5`) mean what they look like. After an operand, `-` is subtraction: `n -1` is `n - 1`.

A literal must fit the type it takes; one that does not is a compile-time error, never a truncation. A literal wider than 64 bits therefore needs a 128-bit context:

```bestie
val k: uint128 = 0x9E37_79B9_7F4A_7C15_F39C_C060_5CED_C834     // ✅
val n = 0x1_0000_0000_0000_0000                                 // ❌ no context — does not fit int
```

---

## 9. Range Type

`range<T>` is a **core type** representing a contiguous sequence of values. Ranges are compile-time resolved when bounds are constants.

### 9.1 Syntax

| Operator | Meaning       | Example   |
| -------- | ------------- | --------- |
| `..`     | Exclusive end | `0..10`   → 0 to 9  |
| `..=`    | Inclusive end | `0..=10`  → 0 to 10 |

```bestie
val r1 = 0..10          // range<int>, exclusive: 0–9
val r2 = 0..=10         // range<int>, inclusive: 0–10
val r3 = 'a'..='z'      // range<char>
```

### 9.2 Compile-Time Resolution

When bounds are compile-time constants, the range is **fully resolved at compile time** — no runtime object created:

```bestie
for (i in 0..10) { ... }    // compile-time: unrolled or lowered to a counter
```

When bounds are runtime values, a lightweight `range<T>` value is created on the stack — no heap allocation.

### 9.3 Stored Ranges

Ranges are first-class values and can be stored:

```bestie
val r: range<int> = 0..100
val mid = r.mid()        // 50
val n = r.length         // 100
val has = r.contains(42) // true
```

### 9.4 Rules

* `range<T>` requires `T impl Comparable`
* Only a range of integers or of `char` can be looped over and has a `length`. A `range<float64>` can be tested, `(0.0..1.0).contains(x)`, matched in a `case`, and used as a constraint (§6.2)
* `0..=uint8.MAX` visits all 256 values and stops: the end of an inclusive range is never passed, so nothing overflows
* Ranges are value types — copied on assignment, no allocation
* Empty ranges are valid: `5..5` (exclusive) is empty
* Reversed ranges (`10..0`) are empty, not an error
* Ranges of integers and of `char` implement `Iterable<T>`; a `char` range skips the surrogate gap

---

## 10. String Interpolation

Embed expressions in string literals with `${}`:

```bestie
val name = "Alice"
val age  = 30
val own msg = "Hello ${name}, you are ${age} years old"    // new text: we own it
defer msg.free()

println("Hello ${name}")                                   // used once: the compiler frees it
```

* Each expression is converted to text and written into the result
* The result is an `own str`. When every part is a compile-time constant, it is a constant and nothing is allocated
* Compile-time constant expressions are resolved at compile time
* One interpolation makes at most one allocation, whatever the number of parts. Text that is only used inside a call needs no name and no `free` (`types.md` §3)

Hosted console I/O (`print`, `println`, `input`, `printf`) lives in `bestie.api.io`. Structured data codecs live in `bestie.lib.format`.

---

## 11. Program Entry Point

### 11.1 `main` Signature

`main` is the program entry point. It implicitly returns `void` — no return type annotation needed.

```bestie
import bestie.api.io.println

fun main() {
    println("Hello, Bestie")
}
```

With command-line arguments — a read-only view, because the count is known only at run time:

```bestie
fun main(args: slice<str>) {
    println(args[0])
}
```

Both forms are valid. Structured argument parsing lives in `bestie.lib.cli`.

### 11.2 Rules

* `main` always returns `void` — writing the return type is unnecessary and not idiomatic
* `main` may declare `args: slice<str>` as its only parameter — omitting it is the beginner form
* `main` may be fallible (`! ErrorSet`) for startup errors:

```bestie
fun main(args: slice<str>): void ! StartupError {
    val cfg = try loadConfig(args)
    run(cfg)
}
```

* When `main` returns an error, its `defer`s have run, one line that names the error is written to standard error, and the process ends with exit code `1`:

```
error: StartupError.PortInUse
```

* A `main` that returns normally ends with exit code `0`. Threads that are still running end with the process
* To end with another code, call `exit(code)` (`api/os.md`)
* Only the names of the errors `main` can return are kept in the binary, and `panic-info = "none"` (`tools/package-manager.md` §4.7) removes those too
* `main` is the sole entry point — no `static void main` ceremony
* `main` executes on the process entry OS thread with `thread` semantics

---

## 12. Control Flow

### `if`

`if` is both a **statement** and an **expression**.

As a **statement**, `else` is optional. A missing `else` does not change the function's type. A function that can miss a `return` on some path is a compile-time error (incomplete), not silently `T ?`.

```bestie
fun f(cond: bool): int {
    if (cond) {
        return 1
    }
    return 0
}
```

As an **expression**, every branch must yield a value of the same type:

```bestie
val x: int = if (cond) 4 else 0
```

If you need “maybe no value”, use a `T ?` function or `if-let` — not a missing `else` that secretly changes the function type. See `fp.md` for partial functions.

Properties:

* Statement: `else` optional; missing `return` paths are errors
* Expression: all branches produce a value
* No implicit “this function is now partial” from a bare `if`

### `switch`

`switch` is both a **statement** and an **expression**.

Properties:

* No fallthrough
* **Always exhaustive** (statement or expression) — missing cases are a compile-time error; `_` covers the rest
* Fully compile-time analyzable

```bestie
val x = switch (v) {
  case 1 => 10
  case 2 => 20
  case _ => 0
}
```

`switch` decides at **runtime**. When the value being matched is a compile-time constant (e.g. `target.os`), prefer `when` (§25) — it resolves the choice at compile time and eliminates the unused branches instead of emitting them. The compiler warns when a `switch` branches only on compile-time constants.

---

## 13. Loops

Bestie has three loop forms: `for`, `for in`, and `while`. All three are **statements** — a loop is never an expression and never produces a value.

```bestie
for (i = 0; i < 10; i += 1) {
    work(i)
}

for (item in items) {
    process(item)
}

var i = 0
while (i < 10) {
    work(i)
    i += 1
}
```

**The variable of a counting `for`** is declared by the loop, so it needs no `var`:

* Its type is the type of the first value, `int` for `i = 0`. Another type is written out: `for (i: uint8 = 0; i < n; i += 1)`.
* It exists in the header and the body only. If an outer `i` exists, this one shadows it (§4.8.3).
* **Only the header changes it.** In the body it is a `val`, so the compiler can prove an index in range once for the whole loop, and a reader finds every step in one place. A loop whose body decides the next step is a `while` with a `var`.
* A lambda that captures `[i]` gets a copy, as with any value. `i.address()` is a `ptr<const int>`.

In `for (x in xs)`, `x` is a `val` as well: a copy of a copyable element, or a second name for an object (`memory.md` §6.6).

`while` also takes the `if`-let binding form. `while (val x = expr)` evaluates `expr` before every pass and stops at the first absent value, so a loop over a chain or a queue needs no sentinel and no separate test (`absence.md` §3.4):

```bestie
while (val job = queue.poll()) {
    run(job)
}
```

#### What `for/in` requires

`for (x in xs)` is core syntax, so core defines what `xs` must provide. The loop compiles when `xs` satisfies **one** of the following, checked in this order:

1. **A compiler-known core sequence** — `array<T>`, `slice<T>`, `range<T>`, or a `str` iteration method (`chars()`, `bytes()`). The loop lowers to a direct index or pointer walk with no call. This is the zero-cost path and needs no protocol.
2. **A type exposing `iterator()`** — any type with a method

   ```bestie
   fun iterator(): I
   ```

   where `I` has

   ```bestie
   fun next(): T ?
   ```

   The loop desugars to:

   ```bestie
   // for (x in xs) { body }   ⇒
   val it = xs.iterator()
   while (true) {
       val x = it.next() ?: break
       body
   }
   ```

   **When the collection stores objects**, `next()` gives the address of each one, and `x` names the object at that address (`memory.md` §6.6): the body says `u.name`. This is the case when the type is declared as an `Iterable<Read<T>>` and `T` is an object (`lib/utils.md` §2.4), as every lib collection is. A `List<ptr<User>>` stores pointers, so there `x` is the pointer.

   `next()` returning absent (`T ?`, §21) ends the loop, via `?:` (`absence.md` §3.1). Because the desugaring is a static call on a concrete type, it is monomorphized and inlined like any other method — there is no dynamic dispatch and no allocation. This is the specified lowering, not a form you write by hand.

3. **A type whose `next()` is fallible** — `fun next(): T ? ! E` (`types.md` §8.4). The loop must then be written **`try for`**, and the enclosing function must accept `E`:

   ```bestie
   try for (entry in dir) {
       process(entry)
   }
   ```

   The desugaring is form 2 with `try` inserted, and nothing else changes:

   ```bestie
   // try for (x in xs) { body }   ⇒
   val it = xs.iterator()
   while (true) {
       val x = try it.next() ?: break
       body
   }
   ```

   `try` propagates the error out of the loop and out of the enclosing function; `?:` catches the clean end. Plain `for` over a fallible iterator is a compile-time error, and `try for` over an infallible one is too — the marker is required exactly when it means something:

   ```
   error: 'DirIterator.next' returns 'Path ? ! FsError' — use 'try for' so the
          error path is visible at the loop
   ```

   The `try` is mandatory rather than inferred because a loop that can exit early with an error is exactly the control flow `try` exists to make visible (`exceptions.md` §1). Letting plain `for` propagate silently would be the one place in Bestie where an error leaves a function unmarked.

**A type that has `next()` itself** and no `iterator()` is walked directly: the loop calls `xs.next()`. This is the case for an object that is used up by reading it, such as a `DirIterator` or a database cursor, and for any iterator. A second loop over it goes on where the first one stopped.

Anything else is a compile-time error:

```
error: 'Foo' is not iterable — 'for/in' requires 'fun next(): T ?' or 'fun next(): T ? ! E',
       on the type itself or on the result of its 'fun iterator()'
```

**Where the protocols live.** The named protocols `Iterable<T>` and `Iterator<T>` are declared in `bestie.lib.utils`, and every lib collection implements them. Core does not need that import to compile a `for` loop — it requires the *shape* above, and a lib protocol is one way to have it. But because core names `iterator()` and `next()` here, **those two method names are frozen** (in both the infallible and fallible shapes): they are part of the language contract and cannot be renamed or removed while the loop keyword exists (see §27). Everything else about `Iterable` / `Iterator` remains lib's to evolve.

This is the general rule for core: core defines what its syntax *means*, lib supplies types that satisfy it.

### 13.1 `break` — Leave the Loop

`break` ends the innermost enclosing loop immediately. Execution resumes at the first statement after that loop.

```bestie
for (item in items) {
    if (item.isPoisoned()) {
        break            // stop scanning entirely
    }
    process(item)
}
```

### 13.2 `continue` — Next Iteration

`continue` skips the rest of the current iteration and advances the innermost enclosing loop.

| Loop form | `continue` jumps to |
| --------- | ------------------- |
| `for (init; cond; update)` | the **update** clause, then the condition |
| `for (x in xs)` | the next element |
| `while (cond)` | the condition |

In a C-style `for`, the update clause **always** runs — `continue` cannot skip `i += 1` and cannot produce an accidental infinite loop.

```bestie
for (i = 0; i < 10; i += 1) {
    if (i % 2 == 0) {
        continue         // i += 1 still runs
    }
    work(i)
}
```

### 13.3 Labeled Loops

A loop may carry a **label** so that `break` / `continue` can target an enclosing loop instead of the innermost one.

```bestie
outer: for (row in rows) {
    for (cell in row) {
        if (cell.isEmpty()) {
            continue outer     // next row
        }
        if (cell.isFatal()) {
            break outer        // leave both loops
        }
        process(cell)
    }
}
```

Rules:

* A label is written `name:` immediately before `for`, `for in`, or `while`
* Labels attach **only to loops**. Labeling a bare block, an `if`, or a `switch` is a compile-time error — Bestie has no `goto` and no forward jump
* Label names live in their own namespace; a label never collides with a binding, type, or function of the same name
* `break name` / `continue name` must appear lexically inside the loop labeled `name`
* A label may not shadow an enclosing label of the same name
* An unused label is a compile-time error

The alternative to labels is a flag variable or an extracted function. Both read worse and neither is cheaper: `break outer` lowers to the same single jump.

### 13.4 `break` Is Not a `switch` Terminator

Bestie's `switch` has **no fallthrough** (§12), so `break` is never needed to end a case. Inside a loop, a `break` written in a `switch` case therefore targets the **loop**:

```bestie
for (msg in queue) {
    switch (msg.kind) {
        case Kind.Data  => handle(msg)
        case Kind.Close => break      // exits the for loop, not the switch
    }
}
```

This differs deliberately from C, Java, and C#, where the same code would only leave the `switch`. `break` has exactly one meaning in Bestie: leave a loop.

### 13.5 Interaction with `defer` and Ownership

`break` and `continue` are ordinary scope exits. Everything that happens on a normal exit still happens:

* Pending `defer` statements execute in LIFO order (§23) for every scope being left — `continue` runs the current iteration's defers; `break` runs the defers of every block it exits, innermost first
* Ownership accounting (`memory.md` §7) treats the `break` / `continue` path exactly like a `return` path: an `own` value that is still live when control leaves its scope must already have been discharged, or the compiler reports a leak

```bestie
for (path in paths) {
    val own f = try openFile(path)
    defer f.close()          // runs on the continue path too
    if (f.isEmpty()) {
        continue
    }
    process(f.address())
}
```

### 13.6 Rules

* `break` and `continue` are **statements**, never expressions — they carry no value, and no loop yields one
* `break` / `continue` outside any loop is a compile-time error
* The unlabeled forms bind to the **innermost enclosing loop**
* Neither crosses a function boundary: a local `fun` or a lambda body declared inside a loop cannot `break` or `continue` that loop
* Neither may appear in a `defer` body (§23.4)
* Statements following `break` / `continue` in the same block are unreachable and are a **compile-time error**
* Both lower to a single direct jump — no runtime cost, no allocation

---

## 14. Syntax Rules

* Parentheses required for control flow
* Braces required for multi-line bodies
* Formatting enforced by tool, not compiler

The complete syntax is in one place in `grammar.md`, with a list of the spots that are still open.

---

## 15. Operators

Logical operators are words. Bitwise operators are symbols. One spelling each — the same choice as `ptr` / `.address()` over `&` / `*`.

Core owns the operator **inventory**, **precedence**, and **lowering**. Which types opt in to an overloadable operator is a library concern (§15.3).

### 15.1 Inventory

| Group | Operators | Notes |
| ----- | --------- | ----- |
| Arithmetic | `+` `-` `*` `/` `%` | `%` on integers only |
| Unary | `-x` `~x` `not x` | Negate, bitwise complement, boolean not |
| Overflow-explicit | `+%` `-%` `*%` · `+\|` `-\|` `*\|` · `+!` `-!` `*!` | Wrap / saturate / trap — §22.3 |
| Comparison | `<` `<=` `>` `>=` | Numbers, `char`, `str`, `ptr<T>`, and types with `compareTo` (§15.3). For floats and NaN see `types.md` §2.4 |
| Equality | `==` `!=` | §15.4 |
| Logical | `and` `or` `not` | Words, not symbols. Short-circuiting |
| Bitwise | `&` `\|` `^` `~` `<<` `>>` | Integers, and `simd` values (`types.md` §5a.3); **not** overloadable |
| Assignment | `=` · `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` | Statement, never an expression |
| Range | `..` `..=` | §9 |
| Access | `.` `[]` `()` `::` · `?.` | Member, index, call, method reference · member if present (`absence.md` §3.2) |
| Type | `as` `is` · `is T as name` | Cast (§6), test for a type or an enum variant (§24.9) · test and name the result (`oop.md` §5.5) |
| Error | `try` `catch` | §21, `exceptions.md` |
| Absence | `?:` | Value or fallback — `absence.md` §3.1 |

`not` is boolean negation. `!` is **not** boolean not: it is the error-union operator (`T ! E`) and the overflow-trap suffix (`+!`). `&&` and `||` are not in the language.

```bestie
if (ready and not failed) { ... }
```

**Assignment is a statement.** `a = b` yields no value, so `if (x = 5)` is a compile-time error rather than a classic C bug. Compound assignment follows the same rule.

### 15.2 Precedence and Associativity

Highest binding first. Operators in the same row have equal precedence.

| # | Operators | Associativity |
| - | --------- | ------------- |
| 1 | `.` `[]` `()` `::` `?.` | left |
| 2 | `as` | left |
| 3 | `-x` `~x` · `try` | right (prefix) |
| 4 | `*` `/` `%` `*%` `*\|` `*!` | left |
| 5 | `+` `-` `+%` `-%` `+\|` `-\|` `+!` `-!` | left |
| 6 | `<<` `>>` | left |
| 7 | `&` | left |
| 8 | `^` | left |
| 9 | `\|` | left |
| 10 | `..` `..=` | none (non-associative) |
| 11 | `<` `<=` `>` `>=` · `is` | none (non-associative) |
| 12 | `==` `!=` | none (non-associative) |
| 13 | `not x` | right (prefix) |
| 14 | `and` | left |
| 15 | `or` | left |
| 16 | `catch` · `?:` | left · right |
| 17 | `=` `+=` `-=` … | right (statement) |

Notes:

* **Comparison and equality are non-associative.** `a < b < c` is a compile-time error, not a silently wrong `(a < b) < c`. The same applies to `a == b == c` and `0..5..10`.
* **`as` binds tighter than arithmetic**, so `x + 10.0 as Meters` is `x + (10.0 as Meters)`.
* **In `x is T as c`, the `as c` belongs to `is`.** What follows `is` is a type, so there is nothing to cast, and `s is Circle as c and c.radius > 10.0` is `(s is Circle as c) and (c.radius > 10.0)`.
* **`not` binds looser than a test and tighter than `and`**, so it reads like the sentence: `not s is Circle` is `not (s is Circle)`, `not a == b` is `not (a == b)`, and `not ready and open` is `(not ready) and open`.
* **`try` and `catch` are never used on the same call.** `try` binds first and has already sent the error to the caller, so `try f() catch …` has nothing left to catch and is a compile-time error. Write `f() catch …`.
* **`try` binds to the following postfix expression**, so `try f(x) + 1` is `(try f(x)) + 1`, and `try it.next() ?: break` is `(try it.next()) ?: break`.
* **`?:` is right-associative and nearly the loosest operator**, so `a ?: b ?: c` tries each in turn and `a ?: b + 1` is `a ?: (b + 1)`.
* **`?.` short-circuits the rest of the postfix chain**: in `x?.a.b()`, nothing after `?.` runs when `x` is absent.
* **Bitwise operators bind tighter than comparison** — unlike C, where `a & b == c` means `a & (b == c)`. In Bestie it means `(a & b) == c`, which is what the code looks like it says.
* Parentheses always override. The formatter (`bestie fmt`) does not insert or remove them.

### 15.3 Operator Lowering

An operator on a user-defined type lowers to a **method call**, resolved statically at compile time. There is no dynamic dispatch, no vtable, and no boxing — the call is monomorphized and inlined like any other.

| Expression | Lowers to |
| ---------- | --------- |
| `a + b` | `a.add(b)` |
| `a - b` | `a.sub(b)` |
| `a * b` | `a.mul(b)` |
| `a / b` | `a.div(b)` |
| `a % b` | `a.mod(b)` |
| `-a` | `a.neg()` |
| `a += b` | `a.addAssign(b)` — or `a = a.add(b)` when the type has no `addAssign` |
| `a -= b` | `a.subAssign(b)` — or `a = a.sub(b)` |
| `a *= b` | `a.mulAssign(b)` — or `a = a.mul(b)` |
| `a /= b` | `a.divAssign(b)` — or `a = a.div(b)` |
| `a %= b` | `a.modAssign(b)` — or `a = a.mod(b)` |
| `a[i]` as a **place** | `a.at(i).val` — when the type has `at` |
| `a[i]` | `a.get(i)` — when it does not |
| `a[i] = v` | `a.set(i, v)` — when it does not |
| `a == b` | `a.equal(b.address())` |
| `a != b` | `not a.equal(b.address())` |
| `a < b` | `a.compareTo(b.address()) < 0` |
| `a <= b` | `a.compareTo(b.address()) <= 0` |
| `a > b` | `a.compareTo(b.address()) > 0` |
| `a >= b` | `a.compareTo(b.address()) >= 0` |
| `f(a, b)` | `f.call(a, b)` — only when `f`'s type declares `impl fn(…)` (`fp.md` §6.7) |

Rules:

* **Comparing never copies.** The right operand of a comparison is passed by address, as a `ptr<const T>`, so `==` and `<` work for a `class` that implements them. When that operand is a value with no name, such as `a == b + c`, the compiler points at its temporary. Arithmetic takes its operand by copy, so it is for copyable types only.
* **Primitives never lower.** On `int`, `float64`, `char`, `bool`, `str`, and `simd<T>[N]`, every operator in §15.1 that the type supports is emitted directly as machine instructions. The table applies only to user-defined types.
* **`ptr<T>` supports only `==`, `!=`, and the ordering operators**, emitted directly as address comparisons (`memory.md` §8.7). It has no arithmetic operators: moving a pointer is `p.offset(n)` and measuring between two is `p.distanceFrom(q)` (`memory.md` §8.5.1 explains why).
* **Bitwise and logical operators are not overloadable.** The bitwise set is defined on machine integers and `simd` values; `and` / `or` / `not` are boolean control flow whose short-circuiting a method call cannot express. There is no lowering row for them and no protocol to implement.
* **Overflow-explicit operators are not overloadable.** `+%` / `+\|` / `+!` describe machine-integer behavior; on a user-defined type they are a compile-time error.
* Using an operator on a type that provides no matching method is a compile-time error. The only choice the compiler makes is the one in the table for a compound assignment, and both forms mean the same.
* Newtypes (`type X as Y`, §6.1) inherit `Y`'s operators, including whatever `Y` lowers to.

**Where the protocols live.** The protocols that declare these methods — `Addable`, `Subtractable`, `Multipliable`, `Divisible`, `Modulable`, `Negatable`, `Indexable`, `IndexAssignable`, `IndexPlace`, `Equable`, `Comparable` — are in `bestie.lib.utils`, and a type opts in by implementing them. Core defines only the mapping above. Because core names these methods, **`add`, `sub`, `mul`, `div`, `mod`, `neg`, the `*Assign` forms, `get`, `set`, `at`, `equal`, and `compareTo` are frozen** (§27); the protocols themselves stay lib's to extend.

#### An element is a place

An element of an `array` or a `slice` is a **place**: it can be read, assigned, pointed at, and used without copying it out. A collection gives its elements the same standing by declaring one method, `at`, which returns the address of an element:

```bestie
class List<T> {
    fun at(index: int): ptr<T> { … }        // panics when index is out of bounds
}

users[0].name                  // reads one field; the User is not copied or moved
users[0].address()             // ptr<User>
points[i].x = 4                // writes one field in place
counts[i] += 1                 // finds the element once
```

* `a[i]` stands for `a.at(i).val`, so everything a place allows is allowed, under the usual rules: a `val x = a[i]` copies a copyable element and is an error for a `class` (`memory.md` §6.6), assigning over an element that owns something is a leak error, and `move a[i]` needs an `own T ?` element (`memory.md` §5.2.1).
* **The place is as writable as the collection.** When `a` cannot be changed, because it is `immutable`, a `const`, or reached through a `ptr<const …>`, the address is a `ptr<const T>`, also when `at` is called by name.
* The address is used at once and not kept. Code that keeps it, with `.address()`, takes on the rule of every `ptr<T>`: a list that grows moves its elements.
* **A type without `at` has no places**, only values: `a[i]` calls `get`, and `a[i] = v` calls `set`. That is right for a `Map`, where a key may be missing, for a bit set, whose elements have no address, and for a collection that locks on each access. `a[i] += v` is then one `get` and one `set`.
* **Counting from the end**, `a[-i]`, works on an `array`, a `slice`, a `str`, and a type that has both `at(index: int)` and `size(): int`. It is `a[a.size() - i]` (`types.md` §5.4). On any other type `-i` is an ordinary index: `m[-1]` on a `Map<int, V>` looks up the key `-1`.

### 15.4 Equality

`==` compares **values**. What that means depends on the kind of type, and core fixes it:

| Kind | `a == b` means |
| ---- | -------------- |
| Primitives (`int`, `float64`, `char`, `bool`, …) | Numeric / bit equality. `float64.NAN == float64.NAN` is `false` — use `.isNaN()` |
| `str` | Byte-for-byte content equality |
| `tuple` | Field-by-field, in order |
| `value class`, `data class` | **Structural** — compiler-generated, field by field, recursively |
| `enum` | Same variant, and payloads equal structurally |
| `class`, `open class`, `abstract class` | **Identity** — the same object, i.e. the same address |
| `ptr<T>` | Address equality; the pointee is never read (`memory.md` §8.7) |
| Any type with `impl Equable` | `a.equal(b.address())` — the manual implementation wins |

This is what backs the claim in `oop.md` §3.1 that a `data class` has structural equality: the compiler derives it, and no import is required.

```bestie
data class Point { x: int, y: int }
class Node { val id: int }

Point.new(x: 1, y: 2) == Point.new(x: 1, y: 2)   // true  — structural
Node.new(id: 1)       == Node.new(id: 1)         // false — two distinct objects
```

There is **no separate identity operator** (`===`). The kind of the type already decides which comparison you get, and a `class` is exactly the kind that has identity. To compare two `class` values by content, implement `Equable` and say so in the type.

A derived structural `==` requires every field to be comparable; a field whose type is a `class` compares by identity, and that propagates outward. Deriving `==` on a type holding a `ptr<T>` compares addresses.

### 15.5 Introspection and Identity

* `is` — runtime type test (instanceof-equivalent): `x is T` yields `bool`, and `x is T as c` also names the value as a `T` where the test succeeded. `x is E.Variant(val v)` tests for one enum variant (§24.9). Meaningful for `virtual` and sealed hierarchies; statically resolved (and warned as redundant) when the type is known at compile time. See `core/oop.md` §5.5.
* `typeOf(x)` — compile-time type query
* `sizeOf(T)` — compile-time size in bytes
* `alignOf(T)` — compile-time alignment requirement in bytes
* `strideOf(T)` — compile-time distance between consecutive `T` elements in an array: `sizeOf(T)` rounded up to `alignOf(T)`. `sizeOf` excludes tail padding, so the two differ for aggregates (`memory-layout.md` §3)
* `offsetOf(T, field)` — compile-time byte offset of a field within `T`'s packed layout (`memory-layout.md` §4)
* `reflect<T>()` — compile-time description of `T`'s fields, methods, and annotations, for generic code and processors (`metaprogramming.md` §2)

All of them are resolved by the compiler and emit no code, except `is`, which reads the object's type or tag when it is not known at compile time. `sizeOf`, `alignOf`, `strideOf`, and `offsetOf` are valid in `const` initializers and `when` conditions (§25.2).

`offsetOf` reports the **compiler-chosen** offset, not the source declaration index — fields are reordered and packed (`memory-layout.md` §4). It is the supported way to compute a field address without hand-arithmetic, and it is what allocators, MMIO regions, and `@repr(C)` interop need.

No hidden operator behavior.

### 15.6 Evaluation Order

**Everything is evaluated from left to right, in the order it is written.** C leaves this open, and the result can then differ between compilers. In Bestie a program has one meaning:

| Form | Order |
| ---- | ----- |
| `a + b`, `a == b`, any binary operator | `a`, then `b`, then the operation |
| `x.f(a, b)` | `x`, then `a`, then `b`, then the call |
| `f(second: b(), first: a())` | `b()`, then `a()`: the order at the call, not in the declaration |
| `(a, b)`, `{a, b}`, `{k: v}`, `"${a}${b}"` | Each part in turn |
| `x[i] = v` | `x`, then `i`, then `v`. Then the element is found, its bounds are checked, and it is written |
| `x[i] += v` | `x` and `i` **once**, then `v`. Then the element is found once, read, and written |
| `a and b`, `a or b`, `a ?: b`, `f() catch b`, `x?.f(a)` | The left side; the rest only when it is needed |

* The value of a variable is taken when it is reached: in `n + bump(n.address())`, the left `n` is the value before the call.
* When a part does not complete, because a `try` fails or it panics, nothing to its right is evaluated. After a failed `try`, owned values that the parts to its left produced are freed (`memory.md` §7.4).
* Because `v` is evaluated before the element is found, `xs[0] = grow(xs.address())` never writes to a buffer that the call has replaced.
* The compiler may still run things in another order, or at the same time, when the program cannot tell the difference. This costs nothing in practice: arithmetic on locals has no effects to observe.

---

## 16. Functions (Overview)

* Static dispatch by default
* No hidden allocation
* Compile-time resolvable
* Local (nested) functions for scoped helpers — no implicit capture
* Lambdas may capture only with explicit `[...]` lists (no environment closures)
* One callable form per job: `fn` (function pointer), generic `F impl fn`, `fn[]` (view), `foreign fn` (C)

See `fp.md`.

---

## 17. OOP (Overview)

* Closed classes by default
* Explicit inheritance
* Protocol-driven polymorphism

See `oop.md`.

---

## 18. Memory Model (Overview)

Manual, deterministic memory model:

* On a **stored slot** (field or collection element): `own` = we free, `ref` = we do not
* On a **call**: copy a value (`T`), move (`own T`), or point (`ptr<T>`). `class` is not copyable
* A local that owns an object says so: `val own u = User.new()`
* `move` out of an `own T ?` field or element leaves it `absent`; `swap(a, b)` exchanges two places without creating or discharging an ownership obligation (`memory.md` §5.2.1)
* `slice<T>`, `str`, and `fn[]` are the three fat views — none can be stored in an object on the heap or outlive what it views. `own str` owns its text (`types.md` §3)
* First-class explicit low-level operations (`ptr`, FFI, manual free) — no `unsafe` block, just visible intent

See `memory.md`.

---

## 19. Concurrency (Overview)

* Explicit
* Compile-time validated
* No hidden sharing
* Core primitive: `thread` (1:1 OS thread)
* Fibers and coordination: `bestie.lib.concurrency`

See `concurrency.md`.

---

## 20. Annotations

Compile-time only, zero runtime cost. Declared annotations are inert data until compile-time reflection reads them or a processor turns them into generated declarations — the mechanism third-party frameworks are built on.

See `annotations.md` and `metaprogramming.md`.

---

## 21. Error Handling

Bestie avoids hidden null-like states and hidden exception flow.

Mechanisms:

* `T ?` — absence (core syntax), handled with `?:`, `?.`, and `if`-let — `absence.md`
* `T ! E` — recoverable failure (core syntax), handled with `try` and `catch` — `exceptions.md`. `errdefer` cleans up when a function fails (§23.5)

There is no second, named spelling. `T ?` and `T ! E` are the only forms — Bestie does not also ship `option<T>` / `result<T,E>` types, because two vocabularies for one representation is exactly the duplication the syntax exists to avoid.

See `absence.md`, `exceptions.md`, `types.md` §8.3–8.4, and `lib/utils.md`.

---

## 22. Integer Overflow

Overflow behavior in Bestie is **defined, deterministic, and zero-cost in release builds**.

### 22.1 Unsigned Integers — Always Wrap

Unsigned overflow always wraps, unconditionally:

```bestie
val x: uint8 = 255
val y = x + 1   // y = 0, always
```

### 22.2 Signed Integers — Wrap in Release, Trap in Debug and Safe

In `release` builds, signed overflow wraps (two's complement). No cost, no surprise.
In `debug` and `safe` builds, signed overflow traps at run time: `debug` to surface bugs early, `safe` for programs that ship with the checks.

```bestie
val x: int8 = 127
val y = x + 1   // release:     y = -128
                // debug, safe: runtime trap
```

Build mode is one of `debug`, `release`, or `safe` (`exceptions.md` §4.2). Core defines what each mode means; the toolchain decides which one is active for a given build — see `tools/package-manager.md` §4.7 for how a project selects it. No per-expression overhead in release.

### 22.3 Explicit Overflow Operators

When wrapping, saturating, or checked behavior is intentionally required, use explicit operators:

| Operator | Behavior                              | Use case                          |
| -------- | ------------------------------------- | --------------------------------- |
| `+%`     | Always wraps (unsigned semantics)     | Hash functions, ring buffers      |
| `-%`     | Always wraps                          | Modular arithmetic                |
| `*%`     | Always wraps                          | Fixed-width math                  |
| `+\|`    | Saturates at type max/min             | DSP, graphics, clamped counters   |
| `-\|`    | Saturates at type max/min             | Audio, signal processing          |
| `*\|`    | Saturates at type max/min             | Image pixel math                  |
| `+!`     | Always traps on overflow              | Safety-critical paths             |
| `-!`     | Always traps on overflow              | Checked arithmetic                |
| `*!`     | Always traps on overflow              | Checked arithmetic                |

```bestie
val a = x +% y    // wraps
val b = x +| y    // saturates
val c = x +! y    // traps
```

Rules:

* Explicit operators override build-mode behavior
* No hidden branching in release for `+%` and `+|`
* `+!` compiles to a checked instruction; cost is explicit and local

### 22.4 Division, Remainder, and Shifts

These have edge cases that C leaves undefined. In Bestie each has one result, on every target:

| Expression | Result |
| ---------- | ------ |
| `a / b` on integers | Rounds toward zero: `-7 / 2` is `-3` |
| `a % b` | Has the sign of `a`: `-7 % 2` is `-1`. `(a / b) * b + a % b == a` always holds |
| `a / 0`, `a % 0` on integers | **Panics**. A constant `0` is a compile-time error |
| `int32.MIN / -1`, `-int32.MIN` | An overflow, by §22.2: `int32.MIN` in release, a trap in debug and safe |
| `int32.MIN % -1` | `0` |
| `a / 0.0` on floats | IEEE 754: an infinity or NaN. Never a panic |
| `a << n` | Moves the bits up and drops those that leave the type. Never an overflow |
| `a >> n` | Fills with the sign bit on a signed type and with zero on an unsigned one |
| `a << n`, `a >> n` with `n` negative or at least the width of `a` | **Panics**. A constant `n` out of range is a compile-time error |

* A shift gives the type of its left operand. The count may be any integer type.
* **A check is emitted only where it is needed.** A constant divisor or count needs none. Nor does a count whose range is known: `x << (n & 31)` on a `uint32` is a single shift instruction, and so is a count of type `uint8 in 0..=31`. A division tests for `-1` only when the operands are signed and the divisor is not a constant.
* For a remainder that is never negative, as in clock arithmetic, use `a.floorMod(n)` from `bestie.lib.math` (`lib/math.md` §4a.1).

---

## 23. `defer`

`defer` schedules a statement to execute at the **end of the enclosing scope**, regardless of how the scope exits — normal return, early return, or error propagation through `try`.

It is compile-time lowered. There is no runtime mechanism, no allocation, and no overhead.

### 23.1 Basic Usage

```bestie
fun readConfig(path: str): own str ! IoError {
    val own f = try openFile(path)
    defer f.close()              // runs on every exit path

    return try f.readAll()
}
```

### 23.2 Multiple Defers — LIFO Order

Multiple `defer` statements in the same scope run in **reverse declaration order**:

```bestie
val own src = try openFile(from)
defer src.close()         // runs second

val own dst = try openFile(to)
defer dst.close()         // runs first
```

### 23.3 Defer Inside Loops

`defer` inside a loop fires at the **end of each iteration**, not the end of the function:

```bestie
for (item in items) {
    val own f = try openFile(item.path)
    defer f.close()       // closes after each iteration
    process(f.address())
}
```

This includes iterations cut short by `continue`, and the final iteration when a `break` leaves the loop (§13.5).

### 23.4 Rules

* `defer` executes at the end of its **enclosing scope block**, not the function
* `defer` body cannot use `return`, `try`, `break`, or `continue` — a deferred statement runs *during* a scope exit and may not start another one
* `defer` captures the variables it references **by binding** at declaration time
* A deferred statement must handle its own error: `defer log.flush() catch |e| { }`
* A deferred `x.free()`, `x.freeDeep()`, or consuming method (`oop.md` §9.1.1) is the discharge of `x`. Moving or freeing `x` anywhere else in the scope is a double-free error. If `x` is handed on when all goes well, use `errdefer`
* Multiple defers in one scope execute **LIFO**
* Compile-time lowered — no runtime mechanism

### 23.5 `errdefer` — Clean Up Only on Failure

Often an object is built in steps and then handed on. If a step fails, the object must be freed; if all succeed, it must not be. `defer` runs in both cases, so there is `errdefer`, which runs **only when the scope is left with an error**:

```bestie
fun loadUser(db: ptr<Database>, id: int): own User ! DbError {
    val own user = User.new(id: id)
    errdefer user.freeDeep()               // runs if a step below fails

    try db.val.readProfile(user.address())
    try db.val.readRoles(user.address())
    return user                            // success: the caller owns it
}
```

Without it, each `try` would need its own `catch` block that frees `user` and returns the error again, and a later step would be easy to forget.

**It runs** when a `try` in the scope fails, and when `return` gives an error, as `return DbError.NotFound` and `return e` in a `catch` do. It does not run on a normal `return`, on an absent result, on `break` or `continue`, or on a panic.

**Rules:**

* `defer` and `errdefer` of one scope run together, in reverse order of declaration.
* For ownership, `errdefer x.freeDeep()` discharges `x` on the error paths only. On every other path `x` must still be returned, moved, or freed, and the compiler checks it.
* **Once `x` has been moved, freed, or ended by a consuming method, its `errdefer` no longer applies**, because there is nothing left to clean up. So `errdefer tx.rollback() …` and a later `try tx.commit()` go together, also when `commit` itself fails. The compiler knows this at each exit, so there is no flag at run time. When `x` may or may not have been moved at an exit, that is a compile-time error, like any other use of it.
* The other rules of §23.4 hold: no `return`, `try`, `break`, or `continue` inside, and an error of its own must be handled. The first error is the one that is returned.
* It is allowed only in a function that can return an error.

---

## 24. Pattern Matching

Pattern matching in Bestie is an **extended `switch`** — exhaustive, compile-time verified, and zero-overhead.

Every `switch` must be exhaustive. Missing cases are a **compile-time error**.

### 24.1 Matching Primitives

```bestie
switch (status) {
    case 200 => println("OK")
    case 404 => println("Not Found")
    case 500 => println("Server Error")
    case _   => println("Other")
}
```

`_` is the wildcard — matches anything, must come last.

A value pattern is a literal (a number, `char`, `str`, or `bool`) or the name of a `const`. A name in a pattern is always compared; only `val` makes a new one. So `case MAX_SIZE =>` tests for `MAX_SIZE`, and cannot capture the subject by mistake.

**Several patterns may share one case**, separated by commas:

```bestie
switch (c) {
    case ' ', '\t', '\n'     => skip()
    case '0'..='9', '_'      => number()
    case 'a'..='z', 'A'..='Z' => name()
    case _                   => fail()
}
```

* The case runs when any of its patterns matches. A guard (§24.6) comes after the last one and applies to all of them.
* When a pattern binds names, every pattern of that case must bind the same names with the same types: `case Shape.Square(val w), Shape.Row(val w) => …`.
* For exhaustiveness, each pattern counts as if it had its own case.

---

### 24.2 Matching Enums (with Payloads)

Enum variants with payloads are destructured inline:

```bestie
enum Message {
    Text(str),
    Resize(int, int),
    Close
}

switch (msg) {
    case Message.Text(val body)   => render(body)
    case Message.Resize(val w, val h) => layout(w, h)
    case Message.Close            => shutdown()
}
```

Variants without payloads match directly, as `Message.Close` does above.

Exhaustiveness is enforced — all variants must be covered or a wildcard must be present.

**Absence and failure are not matched this way.** `T ?` and `T ! E` are core syntax, not enums with constructors you name: unwrap `T ?` with `?:`, `?.`, or `if`-let (`absence.md` §3), and handle `T ! E` with `try` / `catch` (`exceptions.md` §2). Matching an *error set* with `switch` inside a `catch` is the exception, and that matches the error enum directly (`exceptions.md` §3.4).

---

### 24.3 Matching Data Classes (Destructuring)

```bestie
data class Point { x: int, y: int }

switch (pt) {
    case Point(x: 0, y: 0) => println("origin")
    case Point(val x, y: 0) => println("on x-axis at ${x}")
    case Point(x: 0, val y) => println("on y-axis at ${y}")
    case Point(val x, val y) => println("at ${x}, ${y}")
}
```

Fields not mentioned in a pattern are not bound and are ignored.

---

### 24.4 Matching Ranges

```bestie
switch (score) {
    case 90..=100 => println("A")
    case 80..=89  => println("B")
    case 70..=79  => println("C")
    case _        => println("F")
}
```

Range patterns use the same `..` / `..=` syntax as range literals.

---

### 24.5 Matching Tuples

```bestie
switch ((x, y)) {
    case (0, 0)       => println("origin")
    case (val a, 0)   => println("x-axis: ${a}")
    case (0, val b)   => println("y-axis: ${b}")
    case (val a, val b) => println("${a}, ${b}")
}
```

---

### 24.6 Guards

A `case` may include a guard condition with `if`. The guard is evaluated only when the pattern matches:

```bestie
switch (msg) {
    case Message.Resize(val w, val h) if w > 4096 => reject()
    case Message.Resize(val w, val h)             => layout(w, h)
    case _                                        => ignore()
}
```

Guards do not affect exhaustiveness analysis — the compiler treats guarded cases as partial.

---

### 24.7 Binding Captures

`val` inside a pattern binds the matched value as a local immutable:

```bestie
case Message.Text(val body) => render(body)
```

An `own` payload, or an object of a `class`, is **borrowed**, as in `if`-let (`absence.md` §5): the value that is matched still owns it.

`var` binds a mutable copy, so the payload must be copyable:

```bestie
case Message.Text(var body) => { body = body.trim(); render(body) }
```

#### Moving an `own` payload out — `val own`

To take ownership of a payload, **move the value into the `switch`** and bind the payload with `val own`:

```bestie
enum Job {
    Send(own Request),
    Log(own str),
    Stop
}

fun handle(own job: Job, outbox: ptr<Outbox>) {
    switch (move job) {
        case Job.Send(val own req) => outbox.val.add(move req)   // req is ours: store it, return it, or free it
        case Job.Log(val own line) => { println(line); line.free() }
        case Job.Stop              => shutdown()
    }
}
```

This is the same spelling as `if (val own n = move this.top)` (`absence.md` §5): `move` gives the value up, and `val own` takes the payload.

* After `switch (move job)`, `job` is invalid, as after any `move`. Each payload bound with `val own` is an ordinary owned local, and must be discharged in its arm (`memory.md` §5.1).
* **Nothing is dropped silently.** Once the value is moved in, every `own` payload has to be taken. A `case` that leaves one behind is a leak error, whether it binds the payload with plain `val`, ignores it with `_`, or covers its variant with `case _`. The error names the variant.
* Without `move`, `val own` in a pattern is a compile-time error, because the matched value still owns the payload.
* A value that comes straight from a call has no other owner, so the `switch` already owns it and no `move` is written: `switch (nextJob()) { … }`. The other rules are the same.
* In a guard, the payload is still a borrow. It is moved only when the guard is true and the case is chosen: `case Job.Send(val own req) if req.isUrgent() => …`.
* A field cannot be left without a value, so `switch (move this.job)` is an error for a field of type `Job` (`memory.md` §5.2.1). Put another value in its place first:

```bestie
var current = Job.Stop
swap(this.job, current)          // this.job is now Stop
switch (move current) { … }
```

**Cost:** the payload is one reference, read out of the enum. Nothing is allocated, copied, or freed.

---

### 24.8 Matching Types

A `case` may name a class or a protocol. It matches when `x is T` would be true, and `as name` gives the object a name of that type, exactly as in `if (x is T as name)` (`oop.md` §5.5):

```bestie
sealed Shape permits Circle, Rectangle, Triangle

abstract class Shape
class Circle ext Shape { radius: float64 }
class Rectangle ext Shape { width: float64; height: float64 }
class Triangle ext Shape

fun describe(s: ptr<const Shape>): own str = switch (s.val) {
    case Circle as c if c.radius > 100.0 => "large circle"
    case Circle as c                     => "circle r=${c.radius}"
    case Rectangle as r                  => "rect ${r.width}x${r.height}"
    case Triangle                        => "triangle"
}
```

The `switch` is on the object, `s.val`. Each name is the same object, read-only here because `s` is a `ptr<const Shape>` (`memory.md` §6.6, §6.7).

* **Sealed hierarchies and sealed protocols** need no `_`: covering every permitted type is exhaustive, and adding a type to the `permits` list turns every `switch` that misses it into a compile-time error. A `case` for a type covers all its subtypes. A base that is not `abstract` can have objects of its own, so it needs a case too.
* **Open hierarchies** need `case _`, because another module may add a subclass.
* Cases are tried in order. A case that can never run, because an earlier one without a guard covers it, is a compile-time error: `case Shape` before `case Circle`, for example.
* `x is T` rules apply: a type that `x` can never have is a compile-time error.

**Cost.** On a sealed hierarchy this is a `switch` on the type tag, as an expert would write over a tagged union in C. On an open one, the type is read once and each case is a range check (`memory-layout.md` §7).

---

### 24.9 One Case Without a `switch` — `is`

When only one variant of an `enum` matters, `is` tests for it and binds its payload. What follows `is` is the same pattern that would follow `case`:

```bestie
if (msg is Message.Text(val body)) {
    render(body)
}

if (msg is Message.Resize(val w, val h) and w > 4096) { reject() }

val closing = msg is Message.Close                      // a plain bool

if (try proc.wait() is ExitStatus.Exited(0)) { … }      // the payload is compared with 0
```

* **Payload names follow the rule for `is T as name`** (`oop.md` §5.5): they exist in the block, and to the right of the test in an `and` chain. Binding one under `or` or `not` is a compile-time error.
* `is` takes a type (§24.8) or an enum variant. To compare with a value, use `==`; to match a range, or the fields of a `data class` or a tuple, use `switch`.
* `is` never moves: an `own` payload is borrowed, and `val own` after `is` is a compile-time error. If the test failed, a moved value would be lost with whatever it owned. `switch (move x)` has a case for every variant, so use it to take the payload (§24.7). For the same reason, a value that may own something is given a name before it is tested; testing the result of a call directly would leak it.
* `as name` is for types only. A variant is not a type, so its payload is named instead.
* A `T ?` is unwrapped first, as everywhere else: `if (val m = parser.next()) { if (m is Message.Close) { … } }`.
* **Cost:** one comparison of the tag, plus one for each payload value that is compared.

`is` does not check that the other variants are handled. When two or more matter, use `switch`, so that the compiler reports a variant that is added later.

---

### 24.10 Rules

* Every `switch` must be exhaustive — missing cases are a **compile-time error**
* `_` wildcard satisfies exhaustiveness and must be the last case
* Pattern matching is **compile-time lowered** to comparisons, branches, and sealed-tag tests where needed — no reflection and no runtime dispatch tables
* Guards do not affect exhaustiveness; a guarded case does not count as covering its pattern
* Matching is **structural** for `data class` and `enum` with payloads
* Nested patterns are supported

---

## 25. Compile-Time Conditionals (`when`)

`when` is Bestie's **compile-time conditional** — a branch resolved entirely by the compiler. The condition must be a compile-time-evaluable expression; the losing branch is **erased before code generation** and never appears in the binary. There is no runtime branching.

```bestie
when (target.os == "linux") {
    val path = "/etc/config"
} else when (target.os == "windows") {
    val path = "C:\\config"
}
```

Conditional compilation (selecting code per platform or build) is the most familiar use, but `when` is **not limited to it** — it is the general "decide this at compile time" construct (see §25.3 for the full range of uses).

### 25.1 Why Bestie Has Both `switch` and `when`

Bestie treats **systems programming as its first audience**, and systems code lives or dies by what it can resolve *before* the program runs. So Bestie promotes the compile-time branch to a first-class control construct alongside the runtime one. They are not two ways to do the same thing — they operate at different times and obey different rules:

* **`switch` (and `if`) — runtime, data-directed.** Branch on a value the program computes while running. Every arm is compiled, type-checked, and present in the binary. This is ordinary program logic.
* **`when` — compile-time, configuration-directed.** Branch on facts fixed before execution (target, build mode, flags, `const` values, `sizeOf`/`typeOf`). The losing arm is erased — not compiled, not type-checked, not in the binary.

The decisive difference — and the reason one keyword cannot cover both — is that **a `when` branch may contain code that does not even compile on the other target** (a Windows-only call inside a Linux build, an intrinsic that exists only on `arm64`). A runtime `switch` can never do this: it must compile every arm. Merging the two into one keyword would force an implicit rule ("if the condition happens to be constant, silently switch to erase-and-don't-type-check semantics"), which is exactly the kind of hidden behavior Bestie rejects. Two names, two clearly separated semantics.

> **Note for Java and Kotlin users.** The keywords do not map the way you expect:
> * **Java** has `switch` (runtime) and no `when` — Bestie's `switch` behaves as you'd expect; `when` is new.
> * **Kotlin** uses `when` as its *runtime* multi-way branch. **Bestie's `when` is the opposite — it is compile-time.** Bestie's *runtime* multi-way branch is `switch` (§12, §24). Kotlin does conditional compilation through build tooling, not a language keyword, so it is not a precedent for a compile-time `when`.
>
> In Bestie: **`switch`/`if` = runtime, `when` = compile-time.** Always.

---

### 25.2 Compile-Time Conditions

`when` conditions branch on any **compile-time-evaluable expression**, including:

* the `target` object — `target.os`, `target.arch`, `target.bits`, `target.endian`
* the `build` object — `build.mode`, `build.debug`
* CPU features and vector width — `target.has("avx2")`, `target.lanes<float32>()` (`constants.md` §1.2, §1.3)
* custom build flags — `target.flag("NAME")`
* any `const` value or `@pure` call over constants (§2)
* compile-time type queries — `sizeOf(T)`, `typeOf(x)` (§15)

```bestie
when (target.flag("ENABLE_TRACING")) {
    // tracing code — compiled only when the flag is set
}

when (build.debug) {
    logInvariants()      // present only in debug builds
}
```

A runtime expression as the condition is a **compile-time error**. See `core/constants.md` for the authoritative list of predefined constants.

---

### 25.3 Beyond Platform Selection — Where `when` Earns Its Keyword

`when` is a general compile-time tool, not just an OS switch. It is used to:

* **select platform/target code** — OS, architecture, word size, endianness
* **gate build-mode code** — debug-only assertions, logging, and instrumentation that vanish from release binaries at zero cost
* **toggle features** — build flags with no runtime check and no linker symbol
* **specialize generics with zero cost** — choose an implementation from a compile-time property of a type parameter, with no runtime branch:

```bestie
fun <T> store(x: T) {
    when (sizeOf(T) <= 16) {
        inlineSmall(x)      // small values: pass/keep by value
    } else {
        boxLarge(x)         // large values: heap-back
    }
}
```

* **validate configuration at compile time** — combine with `const` to reject impossible build configurations before a binary is ever produced.

This breadth — spanning platform, build, features, and generic specialization — is why `when` is a core keyword rather than a niche directive: it is the single, uniform way to express *any* decision the compiler can settle, and every such decision it settles is a runtime branch that never has to exist.

---

### 25.4 `when` as Expression

`when` can be used as an expression when both branches produce the same type:

```bestie
val pageSize: int = when (target.os == "windows") { 4096 } else { 8192 }
```

The unchosen branch is completely eliminated. The result is a compile-time constant when both sides are constant. This mirrors `if` and `switch`, which are also expressions (§12) — the difference is purely *when* the choice is made: `when` at compile time, `if`/`switch` at runtime.

---

### 25.5 `when`/`else when`/`else`

```bestie
when (target.arch == "x86_64") {
    useAvx()
} else when (target.arch == "arm64") {
    useNeon()
} else {
    useGeneric()
}
```

---

### 25.6 `when` vs runtime `if` / `switch`

`when` is **compile-time**; `if` and `switch` (§12) are **runtime**. They are not interchangeable:

| | `when` | `if` / `switch` |
| --- | --- | --- |
| Evaluated | Compile time | Runtime |
| Condition | Must be compile-time constant | Any runtime expression |
| Losing branch | Erased — never compiled or type-checked | Compiled, type-checked, present in binary |
| Runtime cost | Zero — nothing emitted | A branch / jump instruction |

Use `switch`/`if` for decisions on runtime values. Use `when` for decisions fixed at compile time — it is faster (no branch) and it can guard code that would not compile on other targets.

**Compiler diagnostic.** When a runtime `switch` or `if` branches solely on compile-time constants (e.g. `switch (target.os) { ... }`), the compiler emits a **warning** recommending `when`, because the decision is knowable at compile time and the runtime form needlessly compiles every branch and emits a live branch instruction:

```
warning: 'switch' branches only on compile-time constants (target.os) —
         use 'when' to resolve this at compile time and eliminate dead branches
```

The warning is advisory, not an error: a runtime `switch` over `target.os` is still valid, it is simply never the intended tool for a compile-time decision.

---

### 25.7 Rules

* `when` conditions must be **compile-time evaluable** — runtime expressions are a compile-time error
* The rejected branch is **completely eliminated** — it is not type-checked as dead code
* `when` is not a runtime `if` — it does not produce branches in the binary
* `when` may appear at module level (top-level declarations), inside functions, as expressions, and around class members and function definitions
* Nesting is allowed
* A runtime `switch`/`if` that branches only on compile-time constants triggers the advisory "use `when`" warning (§25.6)

---

## 26. Stability

* Core is sealed
* Backward compatibility is mandatory
* Experimental features require flags
* Higher layers evolve independently

---

## 27. Cited Symbols (Frozen Names)

Core may **name** a type or method that is declared in `bestie.lib` or `bestie.api` — the same way C's `sizeof` yields a `size_t` that is declared in `stddef.h`. Doing so does not move that symbol into core, and it does not make the package part of core.

What it does do is **freeze the name**. A symbol that a normative core rule depends on cannot be renamed or removed while that rule exists, because renaming it would change what a keyword or an operator means. This is the mechanism behind `platform.md` §12: citation is what separates the parts of lib that are permanent from the parts that are freely deprecatable.

### 27.1 The list

| Cited symbol | Cited by | Declared in |
| ------------ | -------- | ----------- |
| `iterator()` | §13 — `for/in` desugaring | `bestie.lib.utils` (`Iterable<T>`) |
| `next(): T ?` · `next(): T ? ! E` | §13 — `for/in` and `try for` desugaring | `bestie.lib.utils` (`Iterator<T>`) |
| `add` `sub` `mul` `div` `mod` `neg` | §15.3 — operator lowering | `bestie.lib.utils` |
| `addAssign` `subAssign` `mulAssign` `divAssign` `modAssign` | §15.3 — compound assignment lowering | `bestie.lib.utils` |
| `get(index)` / `set(index, value)` | §15.3 — `a[i]` and `a[i] = v` | `bestie.lib.utils` |
| `at(index): ptr<T>` | §15.3 — `a[i]` as a place | `bestie.lib.utils` (`IndexPlace<I, T>`) |
| `size(): int` | §15.3 — `a[-i]` on a type with `at` | `bestie.lib.collections` |
| `equal(other: ptr<const T>): bool` | §15.3, §15.4 — `==` and `!=` | `bestie.lib.utils` (`Equable<T>`) |
| `compareTo(other: ptr<const T>): int` | §15.3 — `<` `<=` `>` `>=`; §9.4 — `range<T>` bounds | `bestie.lib.utils` (`Comparable<T>`) |
| `hash(): int` | §5.4 — default `Map` literal inference | `bestie.lib.utils` (`Hashable<T>`) |
| `Read<T>` | §13 — a loop over objects | `bestie.lib.utils` |
| `List<T>` | §5.3, §5.4 — literal type annotation | `bestie.lib.collections` |
| `Map<K,V>` | §5.3, §5.4 — default inference for `{k: v}` literals | `bestie.lib.collections` |

### 27.2 What freezing does and does not mean

**Frozen:**

* The symbol's **name** and the **shape core relies on** — a parameter list, a return type, a method's meaning.
* Removing it, renaming it, or changing that shape is a **language break**, subject to §6 versioning in `platform.md`, not to the owning package's evolution rules.

**Not frozen:**

* Everything else about the declaring protocol or type. `Iterable<T>` may gain methods; `List<T>` may gain variations and operations; `Comparable<T>` may grow helpers. Additive change is always allowed.
* Any symbol **not** on this list. `Arena`, `FixedBuffer`, `Matrix<T>`, `StringBuilder`, `Channel<T>`, every algorithm and every codec — none is cited by a core rule, so all of them may be deprecated and removed under the ordinary lib policy.

That asymmetry is the point. `ptr<T>` and `Iterator.next()` are permanent because core depends on them by name. `Arena` is not, and can be dropped in a later release without touching the language.

### 27.3 Changing the list

* **Adding a citation** is a core change: it converts a previously deprecatable symbol into a permanent one, and requires a `lang` version bump.
* **Removing a citation** is also a core change, but it *un-freezes* the symbol — after which the owning package may deprecate it normally.
* An **illustrative mention** is not a citation. A protocol that appears only in an example (`fun <T impl Serializable> …`) is not frozen; only symbols this table lists are. When a core rule starts depending on a symbol, it must be added here in the same change.

### 27.4 Compiler obligation

The compiler resolves every cited symbol from the declaring package with no import required at the use site: `for (x in xs)` compiles without `import bestie.lib.utils`, and `a + b` compiles without `import bestie.lib.utils`. The import is needed only to name the protocol yourself — for example to write `impl Addable<Vec2>`.

A cited symbol that is missing or has the wrong shape is a **toolchain error**, not a user error:

```
error: bestie.lib is incompatible — 'Iterator.next' not found or has an unexpected signature
```
