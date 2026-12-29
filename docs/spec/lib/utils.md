# Bestie Lib — Utilities (`bestie.lib.utils`)

This document defines the **utils package** of the Bestie library, `lib`. It holds the protocols that core cites by name — iteration, equality, ordering, hashing, and the operator protocols — together with the small concrete utilities that do not belong to any other package.

Every symbol core depends on lives here, which is what makes `core/lang.md` §27's citation table point at a single package.

Every library type is PascalCase — `Set<T>`, `Map<K,V>`, `StringBuilder` — because it needs an import; only core's built-in types are lowercase (`core/lang.md` §3.1.3a).

---

## 1. StringBuilder

`StringBuilder` is a **`class`** — the canonical utility for efficient string construction.

It is a `class` (not `value class` or `data class`) because:

* It has **mutable internal state** (a growable byte buffer and a write cursor)
* It has **identity** — two `StringBuilder` instances that produce the same string are still distinct objects
* It **owns its backing buffer**, which is heap-allocated and freed when the builder is freed

### Design

* Mutable
* Identity-based
* Explicit allocation behavior
* No implicit copies

`StringBuilder` is intended for performance-sensitive paths where repeated string concatenation would otherwise cause unnecessary allocations.

### Characteristics

* Backed by a contiguous buffer
* Growth strategy is deterministic
* Conversion to `str` is explicit

```bestie
val own sb = StringBuilder.new()
defer sb.free()
sb.append("Hello")
sb.append(" ")
sb.append("World")

val own s = sb.toStr()
```

`sb.view()` gives a `str` that looks at the text built so far, without a copy: use it to write the text to a file or a socket and then `clear()` the builder for the next one. As with every view, the builder cannot change while the view is in use.

`toStr()` (not `toString()`) is used deliberately — it matches the universal `toStr()` conversion convention used by every core type (`core/types.md` §2.1). There is exactly one spelling for "produce text that I own", and it returns an `own str`.

### Relationship to `bestie.lib.strings`

`StringBuilder` and `bestie.lib.strings` are complementary and do **not** overlap:

| Concern | Owner |
| ------- | ----- |
| Mutable, allocation-efficient **construction** (append in a loop) | `StringBuilder` (this section) |
| Immutable **queries / transforms** on an existing `str` (parse, substring, split, trim, case, search) | `bestie.lib.strings` |

`StringBuilder` operates on a mutable buffer and exposes `append` / `toStr`; `bestie.lib.strings` operates on immutable `str` values and returns views of them or, where new text is built, an `own str`. They share no method names and never compete for the same operation — build with `StringBuilder`, then query/transform the resulting `str` with `bestie.lib.strings`.

---

## 2. Iterator and Iterable

These two protocols are the ones `for/in` is defined against. `core/lang.md` §13 states the loop's desugaring in terms of `iterator()` and `next()`, and §27 lists both as **frozen**: they may not be renamed, nor have the shape core relies on changed, while the loop keyword exists. Everything else about them evolves under normal lib rules.

### 2.1 `Iterator<T>`

Explicit, pull-based iteration.

```bestie
protocol Iterator<T> {
    fun next(): T ?
}
```

Semantics:

* `next()` returns the next element, or **absent** when iteration is complete
* Iterators are **stateful**
* No implicit allocation, and no hidden invalidation rules

Rules:

* An iterator may own or borrow its data source
* Thread safety depends on the underlying object
* Iterators are not restartable unless explicitly documented

### 2.2 `Iterable<T>`

Things that can produce an iterator.

```bestie
protocol Iterable<T> {
    fun iterator(): Iterator<T>
}
```

Semantics:

* `iterator()` creates fresh iteration state
* No requirement for heap allocation
* Multiple iterators may coexist if the implementation allows it

A type does **not** have to implement this protocol to work with `for/in`: core requires only the *shape* — a `fun iterator()` whose result has a `fun next(): T ?`. Implementing `Iterable<T>` is the conventional way to have that shape, and is what core `array<T>`, `slice<T>`, `range<T>`, and every lib collection do.

### 2.3 Why this is the constraint for generic collection code

Collection variations are invariant (`lib/collections.md` §3.3), so a function that names `List<int>` accepts array-backed lists and nothing else. Generic code takes `Iterable<T>` instead:

```bestie
fun <C impl Iterable<int>> sum(xs: C): int {
    var t = 0
    for (x in xs) { t += x }
    return t
}
```

This is looser *and* more capable than a concrete parameter: it accepts every list variation plus `array<int>`, `slice<int>`, `Set<int>`, and `range<int>`. It is fully monomorphized, so each instantiation compiles to the same code a hand-written loop would.

**Passing a collection.** `xs: C` is a copy, and a collection is a `class`, which has no copy (`core/memory.md` §6.1). Pass a view of it, or point at it:

```bestie
sum(nums[..])          // an array or an array-backed List<int>, as a slice
sum(ids.address())     // any other collection, such as a Set<int>
sum(0..10)             // a range is a value
```

`ptr<C>` and `ptr<const C>` implement `Iterable<T>` whenever `C` does, so the second line needs no overload. The loop reads the collection in place, and nothing is copied in any of the three.

The same holds for the other protocols of a collection, such as `Ordered<T>`.

Name a concrete type only where the cost is part of the contract — `fun binarySearch(xs: slice<int>, target: int): int ?` says contiguous because O(log n) depends on it.

### 2.4 Reading an Element — `Read<T>`

A collection may hold numbers, text, or objects. Reading a number copies it. An object has no copy (`core/memory.md` §6.1), and copying text would allocate. One rule covers all of them: **reading never copies an object and never takes it away.** `Read<T>` is the type you get when you read an element that is stored as `T`:

| Stored as `T` | `Read<T>` | What reading does |
| ------------- | --------- | ----------------- |
| A copyable type: `int`, `Point`, `ptr<User>` | `T` | Copies the value |
| `own str` | `str` | Gives a view |
| `own User`, or any other type that owns something | `ptr<User>` | Gives the address |
| `ref User` | `ptr<User>` | Gives the address |

```bestie
val own users = List<own User>.new()
defer users.freeDeep()

users.add(User.new(id: 1, name: "ann"))               // stores it: the list is the owner now
if (val u = users.first()) { println(u.val.name) }    // reads: u is a ptr<User>
for (u in users) { println(u.name) }                  // in a loop, u names the object itself

val own names = map(users.address(), u => u.val.name.toStr())    // List<own str>
defer names.freeDeep()

val own last = users.removeLast() ?: return           // takes it out: last is ours now
last.freeDeep()
```

**Every method of a collection does one of three things with an element, and its signature says which:**

| The method | Uses | Examples |
| ---------- | ---- | -------- |
| Stores it | `T` | `add(value: T)`, `put(key: K, value: V)` — an `own` element is moved in |
| Looks at it | `Read<T>` | `first(): Read<T> ?`, `contains(value: Read<T>)`, `get(key: Read<K>): Read<V> ?` |
| Takes it out | `T` | `removeLast(): T ?`, `remove(index: int): T` — an `own` element is moved to the caller |

Rules:

* **A collection of `T` implements `Iterable<Read<T>>`.** A `List<own User>` is an `Iterable<ptr<User>>`, and a `Map<own str, int>` is an `Iterable<(str, int)>`. Generic code over `Iterable<T>` therefore needs nothing special: its `T` is always a value that can be copied. Core arrays and slices follow the same rule.
* **A `for` loop goes one step further and names the object**, so the body says `u.name`, not `u.val.name` (`core/memory.md` §6.6). This also holds for each part of a map entry: `for ((id, user) in usersById)`. A chain such as `users.asSequence().filter(…)` gives values, so there `u` is the `ptr<User>`.
* **The pointer is as writable as the collection.** Through an `immutable` collection or a `ptr<const …>` it is a `ptr<const User>`. The same is true of every method parameter that only looks, of the elements of a `Set` and a `PriorityQueue`, and of the keys of a `Map`: changing one of those could put it in the wrong place.
* The result is good for as long as the element stays where it is. The compiler checks this for a `str`, which is a view. For a pointer it is the rule of `at` (`core/lang.md` §15.3): use it at once, and do not keep it while the collection changes.
* **`Read<T>` is known to the compiler**, which replaces it with the type from the table when it compiles the generic code. It costs nothing at run time. A container that you write yourself may use it in the same way.

---

## 3. Equable Protocol

`Equable` defines **structural equality** between two values of the same type.

It is the foundational protocol behind `==` semantics in Bestie.

### Definition

```bestie
protocol Equable<T = Self> {
  fun equal(other: ptr<const T>): bool
}
```

### Semantics

* `equal` must be **reflexive**, **symmetric**, and **transitive**
* Equality is **value-based**, not identity-based
* The method must not mutate either operand. The other one arrives as a `ptr<const T>`, so a `class` can be compared as well as a value: comparing never copies and never takes ownership (`core/memory.md` §6.3)
* Resolution is static and compile-time driven

### Interaction with `==`

If a type uses `impl Equable`, the `==` operator is lowered to:

```bestie
lhs.equal(rhs.address())     // the compiler takes the address, also of a temporary
```

If `Equable` is not implemented, core supplies the default: structural comparison for value types, identity comparison for reference types. The full per-kind table is in `core/lang.md` §15.4 — equality is core semantics, so this protocol overrides a defined default rather than filling a gap.

No dynamic dispatch is introduced.

---

## 4. Comparable Protocol

`Comparable` defines a total ordering between values.

### Definition

```bestie
protocol Comparable<T = Self> {
  fun compareTo(other: ptr<const T>): int
}
```

### Rules

* Must be antisymmetric, transitive, and total. For floats, `compareTo` is total although `<` is not: NaN comes after every number (`core/types.md` §2.4)
* Used by sorting and ordering utilities
* Resolved at compile time

---

## 5. Hashable Protocol

`Hashable` defines a stable hash for a value and uses **`ext Equable`**.

### Definition

```bestie
protocol Hashable<T = Self> ext Equable<T> {
  fun hash(): int
}
```

### Rules

* If `a == b` is true, then `a.hash() == b.hash()` must be true
* Hash must be stable for the value’s lifetime
* `equal` defines equality semantics; `hash` must be consistent with it
* No runtime reflection

`Hashable` is used by hash-based collections and lookup structures.

---

---

## 6. Operator Overloading Protocols

Bestie supports operator overloading through **explicit protocols**. The compiler lowers operator expressions to protocol method calls at compile time — fully monomorphized, no runtime dispatch, no vtables.

All operator protocols are resolved at compile time. Using an operator on a type that does not implement the corresponding protocol is a **compile-time error**.

> **Core owns the lowering; this package owns the protocols.** The authoritative table of which operator lowers to which method is `core/lang.md` §15.3 — an operator's meaning is language syntax and cannot be redefined here. This package declares the protocols that supply those methods, and a type opts in by implementing one.
>
> Consequently the method names below — `add`, `sub`, `mul`, `div`, `mod`, `neg`, the `*Assign` forms, `get`, `set`, `at`, `equal`, `compareTo`, `hash` — are **cited symbols** (`core/lang.md` §27) and are frozen. New protocols and new members may be added here freely; these names may not be renamed or removed.

---

### 6.1 Arithmetic Operators

```bestie
protocol Addable<T = Self, R = Self>      { fun add(other: T): R }     // a + b
protocol Subtractable<T = Self, R = Self> { fun sub(other: T): R }     // a - b
protocol Multipliable<T = Self, R = Self> { fun mul(other: T): R }     // a * b
protocol Divisible<T = Self, R = Self>    { fun div(other: T): R }     // a / b
protocol Modulable<T = Self, R = Self>    { fun mod(other: T): R }     // a % b
protocol Negatable<R = Self>              { fun neg(): R }             // -a (unary)
```

`T` is the type of the right operand, and `R` is the type of the result. Both are the implementing type unless something else is written (`core/lang.md` §7.1), so the common case stays short:

| Declaration | Meaning |
| ----------- | ------- |
| `Vec2 impl Addable` | `Vec2 + Vec2` gives a `Vec2` |
| `Vec2 impl Multipliable<float64>` | `Vec2 * float64` gives a `Vec2` |
| `Instant impl Addable<Duration>` | `Instant + Duration` gives an `Instant` |
| `Matrix3 impl Multipliable<Vec3, Vec3>` | `Matrix3 * Vec3` gives a `Vec3` |

**A second operand type.** A type implements a protocol at most once (`core/lang.md` §7.1), but an operator lowers to a **method**, and methods can be overloaded. So a type with two kinds of `-` implements the protocol for one of them and declares the other as an ordinary method:

```bestie
value class Instant impl Addable<Duration>, Subtractable<Duration> {
    fun sub(other: Duration): Instant { … }    // instant - duration
    fun sub(other: Instant): Duration { … }    // instant - instant
}
```

**Compound assignment.** `a += b` means `a = a + b`, so every type with `+` has it, an immutable one included: `var t: Instant` can do `t += d`, because the variable changes and not the value. A mutable type that can do better, by changing itself in place, declares `addAssign`, `subAssign`, `mulAssign`, `divAssign`, or `modAssign`, and the compiler calls that instead. No protocol asks for them.

---

### 6.2 Index Operators

```bestie
protocol Indexable<I, T> {
    fun get(index: I): T        // a[i]
}

protocol IndexAssignable<I, T> {
    fun set(index: I, value: T) // a[i] = v
}

protocol IndexPlace<I, T> {
    fun at(index: I): ptr<T>    // a[i] as a place: a.at(i).val
}
```

A collection that keeps its elements in memory implements `IndexPlace`. `users[0].name`, `points[i].x = 4`, and `users[0].address()` then work without copying an element (`core/lang.md` §15.3). One whose `[]` is a lookup or a computation, such as `Map`, implements the first two.

---

### 6.3 Lowering Rules

The lowering table is **normative in `core/lang.md` §15.3**, which also covers the compound-assignment forms, the comparison lowering through `compareTo`, and the operators that are deliberately *not* overloadable (bitwise, logical, and the overflow-explicit `+%` / `+|` / `+!` family).

Summarized here for convenience:

| Syntax   | Lowered to          |
| -------- | ------------------- |
| `a + b`  | `a.add(b)`          |
| `a - b`  | `a.sub(b)`          |
| `a * b`  | `a.mul(b)`          |
| `a / b`  | `a.div(b)`          |
| `a % b`  | `a.mod(b)`          |
| `-a`     | `a.neg()`           |
| `a += b` | `a.addAssign(b)`, or `a = a.add(b)` when the type has no `addAssign` |
| `a[i]`   | `a.at(i).val`, or `a.get(i)` when the type has no `at` |
| `a[i]=v` | `a.at(i).val = v`, or `a.set(i, v)` when the type has no `at` |

`==` and `!=` lower via `Equable`; `<`, `>`, `<=`, `>=` lower via `Comparable`. When a type implements neither, core supplies a default: structural comparison for value types, identity for reference types (`core/lang.md` §15.4).

---

### 6.4 Example

```bestie
value class Vec2 impl Addable<Vec2> {
    var x: float64
    var y: float64
    fun add(other: Vec2): Vec2 = Vec2.new(x: x + other.x, y: y + other.y)
    fun addAssign(other: Vec2) { x += other.x; y += other.y }
}

val a = Vec2.new(x: 1.0, y: 2.0)
val b = Vec2.new(x: 3.0, y: 4.0)
val c = a + b    // compile-time lowered to a.add(b)
```

---

### 6.5 Rules

* Operator protocols are **opt-in** — no type is forced to implement them
* All dispatch is **static** — fully resolved at compile time
* **Arithmetic is for values.** `add` and the others take their operand by copy and return a new value, so a `class` cannot implement them for itself: `a + b` would have to allocate an object that nobody asked for. A `class` such as `BigInt` offers named methods instead (`math.md` §4b.2). `Equable` and `Comparable` only look at their operands, and work for a `class`
* An `addAssign` must give the same result as `add`. It needs a type with `var` fields
* `Self` is the implementing type

---

## 7. Copyable and DeepCopyable

Bestie distinguishes three separate operations. Conflating them is the source of most copy-related bugs in other languages, so they are kept explicit:

| Operation | Meaning |
| --------- | ------- |
| `val b = a` (binding) | Governed by the **type**: a **copy** for value types; for owning/reference types an explicit `move` or borrow is required (bare binding of an owning value is a compile error). **Never a hidden deep copy or implicit move.** |
| `a.copy()` | An explicit **shallow** independent duplicate |
| `a.deepCopy()` | An explicit **deep** duplicate of the entire owned subgraph |

### 7.1 Protocols

```bestie
protocol Copyable<T = Self> {
    fun copy(): T          // shallow independent duplicate
}

protocol DeepCopyable<T = Self> {
    fun deepCopy(): T      // deep independent duplicate of the owned subgraph
}
```

**They are methods, and only methods.** A method works on the object itself: `a.deepCopy()` reads `a` and leaves it where it is (`core/memory.md` §6.5). A free function `deepCopy(a)` could not do that. Its parameter would be a copy, so it would need a copy of `a` before it could make one.

* The result is a new value. When the type owns something, the caller owns the result and must discharge it: `val own b = a.deepCopy()`.
* Through a pointer, write `p.val.deepCopy()`.
* Generic code reads its argument through a pointer, like any generic code that only reads:

```bestie
fun <T impl DeepCopyable> duplicate(value: ptr<const T>): T = value.val.deepCopy()
```

**There is no separate `Cloneable` protocol, and there are no marker protocols in Bestie.** `Copyable` / `DeepCopyable` *are* Bestie's "clone" mechanism, and they are **method-bearing** contracts (`copy()` / `deepCopy()`) — not Java-style empty markers that rely on a magic `Object.clone()`. A type opts in by satisfying a real method (explicitly or by compiler derivation, §7.2); capability is expressed by the method that performs the work, never by a contentless tag. This keeps duplication explicit, statically resolved, and free of reflective or runtime cloning machinery.

### 7.2 Compiler Derivation

Like `Equable`, copy behavior is **compiler-derivable**, with no runtime reflection:

* **Value types** (`primitives`, `value class`, `data class`, `tuple`, `enum`) are trivially `Copyable` — a structural copy. For these, `copy` and `deepCopy` are identical because there is no owned subgraph. The exception is a `data class` with `own` fields or an `enum` with an `own` payload (`core/memory.md` §4.3, §4.4): it owns something, so it is only `DeepCopyable`, and `copy()` on it is an error (§7.3).
* A closed **`class` with no `own` fields** auto-derives `Copyable`: a new heap object with fields copied shallowly. Any `ref` or `ptr<T>` fields are copied as-is (the duplicate **aliases** the same borrowed/raw targets).
* `DeepCopyable` auto-derives for a closed `class` only when **every `own` field is itself `DeepCopyable`** — each owned field is recursively duplicated into a fresh allocation, producing a fully independent owning graph.
* **An `open` or `abstract class` derives neither.** The object may be a subclass with more fields, and a derived copy would silently leave them out. Declare the method in the base, and let each subclass make the whole copy:

```bestie
abstract class Shape {
    abstract fun deepCopy(): own Shape
}

class Circle ext Shape {
    radius: float64
    override fun deepCopy(): own Shape = Circle.new(radius: this.radius)
}
```

* A type may **`impl` either protocol manually** to override the default (e.g. to copy a cache lazily, or to deep-copy across a `ptr` boundary it knows the size of).

### 7.3 Shallow Copy and Ownership

A shallow `copy()` of a type that owns memory would duplicate the owning pointer — two owners, one allocation, an inevitable double free. Therefore:

* **`copy()` is forbidden on a type with `own` fields** — it is a compile-time error. Use `deepCopy()`, which clones the owned subgraph so each result owns its own copy.
* `copy()` **is** allowed when the only non-value fields are `ref` or `ptr<T>`, because those carry no ownership — the duplicate simply shares the same targets (explicit aliasing).

```bestie
class Cache {            // owns a buffer
    val own data: Buffer
}

val own c2 = c.copy()        // ❌ compile error: Cache has an own field — use deepCopy
val own c3 = c.deepCopy()    // ✅ new Cache owning a fresh copy of data
```

### 7.4 Raw Pointers Are Never Followed

Copying a `ptr<T>` duplicates the **address**, not the pointee. A raw pointer carries no ownership, so it is outside the managed graph by design. This holds for a pointer on its own and for a pointer field inside an object that is copied, with `copy` and `deepCopy` alike:

```bestie
val q = p                        // the same address (aliasing)
val own u = p.val.deepCopy()     // the object p points at, duplicated because you asked for it
```

When a pointer field points at raw memory of a size that only the programmer knows, implement `DeepCopyable` by hand.

### 7.5 Containers

| Element type | `copy()` | `deepCopy()` |
| ------------ | -------- | ------------ |
| `List<value T>` | new container, elements copied (independent) | identical to `copy()` |
| `List<own T>` | ❌ forbidden — would duplicate ownership | new container, **each element deep-copied** |
| `List<ref T>` | new container, **same handles** (aliased; list does not own) | identical (handles aren't owned) |
| `List<ptr<T>>` | new container, **same addresses** (aliased) | identical (raw pointers not followed) |

This is consistent with §7.3–7.4: ownership is duplicated only by `deepCopy`, never silently.

### 7.6 Immutable Values

For an immutable value type that owns nothing, such as `int` or a `data class` of numbers, `val b = a`, `a.copy()`, and `a.deepCopy()` are **observably identical**. The distinction becomes observable for **mutable** or **owning** types.

**Text.** `val b = a` on a `str` copies the view, two words. `a.deepCopy()` on an `own str`, or on a `data class` that holds one, copies the text; constant text is not copied, because it is never freed (`core/types.md` §3). For a single text, `a.toStr()` is the usual spelling.

### 7.7 Copy Operates on Fields, Never Accessors

The derived `copy()` and `deepCopy()` duplicate **stored fields directly**. The only method they call is the `deepCopy()` of an `own` field or element — no `get()`, no resolver, no lazy-initialization trigger. This guarantees:

* **Laziness is preserved.** Copying an object that has not yet computed a cached or lazily-initialized field copies the *uncomputed* state; it does not force materialization.
* **No surprise side effects.** Duplication cannot run arbitrary user code through accessor methods.

This matters for any hand-written indirection type — a lazy handle, a cache entry, a wrapper around a `ptr<T>`. Copying one copies its stored state per the field rules above; it does **not** call an accessor and does **not** resolve whatever the indirection points at. Whether the target is duplicated depends solely on how the field is qualified:

* target held as an `own` field → `deepCopy` duplicates it; `copy` is forbidden
* target held as `ref` / `ptr<T>` → both `copy` and `deepCopy` alias the same target (its lifetime remains the programmer's responsibility)

A type that genuinely needs copy to resolve or transform a field must `impl Copyable` / `DeepCopyable` **manually** and do so explicitly.

---

## Summary

The utility package provides:

* Canonical utility for efficient string construction (`StringBuilder`)
* Iteration contracts (`Iterator`, `Iterable`) — cited by core's `for/in`
* Structural equality (`Equable`)
* Ordering contracts (`Comparable`)
* Hash-based identity (`Hashable`)
* Operator overloading (`Addable`, `Subtractable`, `Multipliable`, `Divisible`, `Modulable`, `Negatable`, `Indexable`, `IndexAssignable`, `IndexPlace`)
* Explicit duplication (`Copyable` with `x.copy()`, `DeepCopyable` with `x.deepCopy()`)

These utilities establish the rhythm of Bestie’s library: **explicit, orthogonal, and compiler-verifiable**.
