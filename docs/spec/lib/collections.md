# Bestie Lib — Collections

This document defines the **Bestie collections** provided by the Bestie library, `lib`.
Collections are **generic, type-safe, deterministic, and ownership-aware**, with **explicit construction rules** and **compile-time guarantees**.

Core Bestie provides `array<T>[N]` — a static, C-layout array whose length is part of its type, defined in `core/types.md` §5.
This document covers the standard-library collection layer: `List<T>`, `Set<T>`, `Map<K,V>`, `Deque<T>`, and `PriorityQueue<T>`.

---

## 0. Class Kind and Ownership Rationale

### Class kind

All five standard-library collection types — `List<T>`, `Set<T>`, `Map<K,V>`, `Deque<T>`, `PriorityQueue<T>` — are **`class`**.

They are not `value class` or `data class` because:

* They have **mutable internal state** by default (element count, backing buffer, tree/bucket structure)
* They have **identity** — two collections containing the same elements are equal in content but are distinct objects in memory
* They **own their backing storage** — the internal buffer or node pool is heap-allocated and freed when the collection is freed

The `.immutable` modifier produces a variant that exposes no mutation API, but the underlying type is still a `class`.

The one exception is **`Bounded<T, N>`** (§2b), a `value class` with inline storage and no heap allocation. It is a separate type rather than a `List` variation because it is copied on assignment, and a variation may change cost, never semantics (§3.1).

### Field-level ownership for element types

A collection's ownership of its elements is determined by the element type's `own` qualifier:

| Declaration | Meaning |
| ----------- | ------- |
| `Set<User>` | The set holds **copies** of `User` values. `User` is a value type. |
| `Set<own User>` | The set **owns** each `User` instance. `freeDeep()` frees all elements. |
| `Set<ref User>` | The set holds **non-owning handles**. It is not responsible for freeing them. |

The same rule applies to `List<T>`, `Map<K,V>`, `Deque<T>`, and `PriorityQueue<T>` for both key and value types where applicable.

**Reading an element never copies an object and never takes it away.** A method that stores or takes out an element uses `T`; a method that looks at one uses `Read<T>`: a copy of an `int`, a `str` for an `own str`, and a `ptr<User>` for an `own User`. The full rule is in `utils.md` §2.4, and every signature in this document follows it.

**Text is always owned here**: `Set<own str>`, `Map<own str, int>`. A plain `str` is a view, and a collection cannot hold one (`core/types.md` §6).

* Adding takes ownership: `names.add(line.toStr())` copies the view, and `names.add("ann")` copies nothing, because constant text can be owned for free (`core/types.md` §3).
* Looking up takes a view: `ages.get(word)` and `names.contains(word)` never allocate.
* `names.freeDeep()` frees every text, as for any `own` element. The slice of a `List<own str>` is a `slice<str>`.

---

## 1. Supported Collections

| Collection | Representation | API restriction | Default |
| ---------- | -------------- | --------------- | ------- |
| `List<T>`  | `linked`       | —               | array-backed |
| `Set<T>`   | `hash` `tree` `linked` | —      | `hash`  |
| `Map<K,V>` | `hash` `tree` `linked` | —      | `hash`  |
| `Deque<T>` | —              | `queue` `stack` | full deque |
| `PriorityQueue<T>` | —        | —               | ❌ `max` or `min` required |
| `Bounded<T, N>` | inline, capacity `N` | — | — (a `value class`, §2b) |

Every family also takes the `immutable` variation (§4).

All collections are **generic** (`<T>`).
All variations are **explicit**, **compile-time validated**, and **part of the type** (§3.3).

Collection families are PascalCase, like every type that needs an import; core's built-in `array<T>`, `slice<T>`, and `range<T>` are lowercase because they need none (`core/lang.md` §3.1.3a).

`List<T>` is the primary dynamic collection. Its default (no variation keyword) is an array-backed resizable list. The `linked` variation selects a linked-list representation. Additional sequence variations may be introduced in future versions.

---

## 2. Construction Model

Every collection is constructed with **`.new(...)`** (`core/oop.md` §11.1). There is no `.of(...)` and no `.build(...)`: the arguments are the elements, so a named constructor would add nothing (`core/oop.md` §11.12). The one exception is **`.withCapacity(n)`** on `List`, `Set`, `Map`, `Deque`, and `PriorityQueue`: it makes an empty collection with room for `n` elements, and `new(n)` would mean a collection that holds the number `n`. The `linked` and `tree` variations do not have it, because they allocate for each element.

```bestie
val own ls = List<int>.new()                    // empty array-backed list
val own ys = List<int>.new(1, 2, 3, 4, 5)       // from explicit values (varargs init)
val own ll = List<int>.linked.new()             // empty linked list
val own xs = Set<int>.tree.new(1, 2)            // tree-backed set with two elements
val own zs = Map<int, own str>.new()                 // hash-backed, empty
val own dq = Deque<int>.queue.new(1, 2, 3)      // FIFO-restricted deque
```

A variation is selected by naming it before `.new`, and the variation is part of the **type** — `List<int>.linked` is a type, writable in a signature or an annotation (§3.3).

Rules:

* Construction is explicit; element values are visible at the call site
* Allocation strategy is known before code generation
* Growth and reallocation behavior is defined by the selected variation
* There is no hidden allocation strategy

### 2.1 Literals

A collection literal is written with a type annotation naming the target type (`core/lang.md` §5.4):

```bestie
val own ls : List<int>          = {1, 2, 3}
val own xs : Set<int>           = {1, 2, 3}
val own ll : List<int>.linked   = {1, 2, 3}
val own m  : Map<int, own str>  = {1: "a", 2: "b"}
```

Without an annotation, `{v, ...}` is an `array<T>` and `{k: v, ...}` is a `Map<K,V>` — core fixes both defaults.

---

## 2a. `List<T>` — Dynamic Collection

`List<T>` is Bestie's dynamic, resizable collection.
It grows automatically as elements are added and shares an indexing interface with `array<T>`.

### 2a.1 Operators

| Operation | Meaning |
| --------- | ------- |
| `ls[i]` | Element access — **panics** if index is out of bounds |
| `ls[-i]` | Access from the end — `ls[-1]` is the last element. See §8a |
| `ls[i] = v` | Element assignment when mutable — **panics** if out of bounds |
| `ls[lo..hi]` | Slice — borrowed `slice<T>` view (array-backed only, no copy). See §8a |
| `for (x in ls)` | Iterate over all elements |

Out-of-bounds access is always a **panic** — a violated invariant with no recovery path.

Indexing, negative indexing, and slicing share one convention with core `array<T>` / `slice<T>`; the full rules and per-collection support table are in §8a.

### 2a.2 Methods

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `add(value: T)` | `void` | Appends; grows when full |
| `addAll(values: slice<T>)` | `void` | Appends copies of all of them, growing at most once. `T` must be copyable |
| `insert(index: int, value: T)` | `void` | Inserts before `index`; moves the elements after it |
| `get(index: int)` | `Read<T>` | The element — **panics** if out of bounds |
| `at(index: int)` | `ptr<T>` | The address of the element — **panics** if out of bounds. `ls[i]` stands for `ls.at(i).val`, so `ls[i]` is a place (`core/lang.md` §15.3) |
| `remove(index: int)` | `T` | Takes the element out; moves the elements after it. O(n) |
| `removeSwap(index: int)` | `T` | Takes the element out and puts the last one in its place. O(1); changes the order |
| `removeLast()` | `T ?` | Takes the last element out; absent when empty |
| `clear()` | `void` | Removes every element and keeps the buffer. Elements that the list owns are freed, as `freeDeep()` does |
| `contains(value: Read<T>)` | `bool` | Compares with `==`, from the start. O(n) |
| `indexOf(value: Read<T>)` | `int ?` | The first index with an equal element, or absent. O(n) |
| `size()` · `isEmpty()` | `int` · `bool` | The current number of elements · whether it is zero |
| `capacity()` | `int` | How many elements fit before the list must grow |
| `reserve(count: int)` | `void` | Makes room for `count` elements in total, so that adding up to that many does not allocate |
| `toSet()` | `own Set<T>` | A new hash set of the elements. `T` must be copyable |

`first()`, `last()`, and `reversed()` come from `Ordered<T>` (§8b).

**Growth.** A full list allocates a buffer of twice the size and moves its elements there. This changes their addresses, so a `ptr<T>` from `at` is not valid after the list has grown. `reserve` before a loop of `add`s makes the allocation happen once, in a place you chose.

### 2a.3 Variations

| Variation | Meaning |
| --------- | ------- |
| _(none)_  | Array-backed resizable list — default |
| `linked`  | Doubly-linked list representation |

`linked` is not here for nostalgia. An array-backed list **reallocates as it grows, invalidating every `ptr<T>` and `ref` field pointing into it**; a linked list gives stable element addresses for the life of each node. In a garbage-collected language that distinction does not exist, which is why linked lists read as a mistake there. In Bestie it is the reason the variation exists — alongside O(1) insertion, removal, and splicing at a known position. Choose array-backed unless you need one of those.

**A linked list has no index.** `ls[i]` would walk `i` nodes, and a loop over `ls[i]` would be O(n²) while looking like an array walk. So `[i]`, `get`, `at`, `insert`, and `remove` do not exist on it, and neither do `capacity` and `reserve`. It adds `addFirst` and `removeFirst`, and it is worked on through a **cursor**, which is the known position:

```bestie
var cur = jobs.cursor()                    // jobs: List<own Job>.linked — at the first element
while (val job = cur.current()) {          // ptr<Job> ?, absent past the end
    if (job.val.done) {
        val own finished = cur.remove()    // O(1); the cursor moves to the next element
        finished.freeDeep()
    } else {
        cur.moveNext()
    }
}
```

| Cursor method | Meaning |
| ------------- | ------- |
| `current(): ptr<T> ?` | The element at the cursor; absent past either end |
| `moveNext()` · `movePrevious()` | One step; past the end they do nothing |
| `insertBefore(value: T)` · `insertAfter(value: T)` | O(1). One allocation, for the node |
| `remove(): T` | Takes the element out and moves to the next one; **panics** when there is no current element |
| `spliceAfter(own other: List<T>.linked)` | Moves every node of `other` in after the cursor. O(1), no allocation |

`cursor()` starts at the first element and `cursorAtEnd()` at the last. A `Cursor<T>` is a small value that holds addresses, so the rule of `ptr<T>` applies: do not use it after the list is freed, or after the element it stands on was removed through something else.

Future sequence variations may be introduced under the same model.

### 2a.4 Shared Interface with `array<T>`

`List<T>` and `array<T>` (core) intentionally share the same indexing syntax and method names where they overlap:

```bestie
val arr     : array<int>[] = {10, 20, 30}
val own ls  : List<int>    = {10, 20, 30}

arr[0]      // 10
ls[0]       // 10 — identical syntax
arr[1..]    // slice<int> — identical slicing
ls[1..]     // slice<int>

arr.length  // 3 — fixed, a compile-time constant
ls.size()   // 3 — live, changes as the list grows

ls.add(40)  // fine — list grows; an array has no add()
```

The key distinction: `array<T>[N]` is **static** — its length is part of its type and never changes, and it has no `add()`; `List<T>` is **dynamic** — it grows as needed. The count is spelled differently on purpose: `length` on a fixed sequence, `size()` on a collection whose count changes (`core/types.md` §5.6). A list of lists, `List<own List<T>>`, reaches each row through a pointer to that row's own object; it is not a flat block — see `core/types.md` §5.12.

---

## 2b. `Bounded<T, N>` — Fixed Capacity, No Heap

`Bounded<T, N>` is a sequence of **up to** `N` elements stored inline, with a live count. It is what C programmers write by hand as `T items[N]; int count;`, packaged so the two cannot fall out of sync. It allocates nothing, so it works in freestanding code with no allocator (`core/freestanding.md`).

```bestie
var pending : Bounded<Packet, 32> = Bounded<Packet, 32>.new()

pending.add(p)                 // panics when full
if (not pending.tryAdd(q)) { dropped += 1 }
val last = pending.removeLast() // Packet ? — absent when empty
pending.clear()                // size() becomes 0; nothing is freed or overwritten
process(pending[..])           // slice<Packet> over the live elements only
```

| Member | Notes |
| ------ | ----- |
| `size()` | Live count, `0..=N` |
| `capacity` | `N` — a compile-time constant, read like a field (`core/types.md` §5.6) |
| `add(v)` | Appends; **panics** when full, like an out-of-bounds index |
| `at(i): ptr<T>` | The address of a live element; **panics** out of bounds. It makes `b[i]` a place (§8a) |
| `tryAdd(v): bool` | Appends if there is room; `false` when full |
| `removeLast(): T ?` | Absent when empty |
| `first(): T ?`, `last(): T ?`, `reversed()` | From `Ordered<T>` (§8b) |
| `clear()` | Sets the count to 0 |
| `[i]`, `[-i]`, `[lo..hi]`, `for/in` | Over the live elements `0..size()` only; indexing past `size()` panics |

Rules:

* It is a `value class`: assignment copies the count and the live elements, and it lives inline wherever it is declared — in a stack frame, a field, or an array.
* `T` must be copyable. A `value class` cannot hold `own` fields (`core/memory.md` §10.1.1), so a pool of owned objects is a `List<own T>.withCapacity(n)`, which allocates its buffer once.
* Elements past `size()` are never read. `clear()` and `removeLast()` do not overwrite them, so emptying a `Bounded` costs one store.
* Layout is `array<T>[N]` followed by the count, whose type is the smallest unsigned integer that holds `N`.

---

## 3. Variations

### 3.1 The four kinds

A variation narrows a collection family to a concrete type. They are not all the same kind of thing:

| Kind | Variations | Changes |
| ---- | ---------- | ------- |
| **Representation** | `List.linked` · `Set.hash` `Set.tree` `Set.linked` · `Map.hash` `Map.tree` `Map.linked` | Cost and iteration order. An operation that a representation cannot do cheaply is left out: `List.linked` has no index (§2a.3), and a hash has no order (§8b) |
| **API restriction** | `Deque.queue` · `Deque.stack` | A narrower API, same representation |
| **Mandatory discriminator** | `PriorityQueue.max` · `PriorityQueue.min` | Ordering; there is no bare `PriorityQueue<T>` |
| **Mutability** | `.immutable` | Removes the mutation API (§4) |

### 3.2 Defaults

**This package owns these defaults.** `core/lang.md` §5.4 fixes only that an unannotated `{k: v, ...}` literal is a `Map<K,V>` and that `K` must satisfy the cited `hash()`; which representation backs it is decided here, so a new variation can be added without a language change.

| Family | Default |
| ------ | ------- |
| `List<T>` | array-backed resizable |
| `Set<T>` | hash |
| `Map<K,V>` | hash |
| `Deque<T>` | full deque — `addFirst` / `addLast` / `removeFirst` / `removeLast` |
| `PriorityQueue<T>` | **none** — `max` or `min` must be named |

`Deque<T>.queue` restricts the API to `addLast` / `removeFirst`; `Deque<T>.stack` restricts it to `addLast` / `removeLast`. The bare form is not "unrestricted queue-or-stack" — it is the full double-ended collection, and the two named variations are deliberate narrowings that make misuse a compile-time error.

### 3.3 Variations are types, and they are invariant

A variation is written in type position, and **a variation does not convert to its family type or to any sibling**:

```bestie
val own ll : List<int>.linked = {1, 2, 3}

fun sum(xs: ptr<const List<int>>): int     // array-backed lists only
sum(ll.address())                          // ❌ List<int>.linked is not List<int>
```

This is deliberate, and it is what lets a signature promise a cost. `fun find(xs: ptr<const List<int>>, target: int): int ?` can promise O(log n) because the parameter type says array-backed; if `List<int>.linked` converted, the promise would be broken with nothing in the source saying so. Erasing variations would also force the family type's API down to the intersection of every representation — and `List<T>.linked` supports no index and no slicing at all (§8a.5), so `List<int>` would lose `[i]` and `[lo..hi]` entirely.

**Write generic collection code against a protocol instead**, which is both looser and more useful:

```bestie
fun <C impl Iterable<int>> sum(xs: C): int {
    var t = 0
    for (x in xs) { t += x }
    return t
}
```

Called as `sum(ll.address())`, or as `sum(xs[..])` for a slice, that accepts every list variation (`utils.md` §2.3) — and `array<int>`, `slice<int>`, `Set<int>`, and `range<int>` besides, none of which a concrete `List<int>` parameter could ever take. `Iterable<T>` is declared in `bestie.lib.utils` and is cited by core (`core/lang.md` §27). Name a concrete variation only where the cost is part of the contract.

### 3.4 Conflicting variations

Naming two variations from the same kind is a **compile-time error**, not a last-one-wins race:

```bestie
Set<int>.hash.tree.new()      // ❌ two representations named
Map<int, own str>.linked.hash.new()  // ❌
```

Variations from *different* kinds compose, in any order:

```bestie
val own q : Deque<int>.queue.immutable = ...   // ✅ restriction + mutability
```

---

## 4. Immutability

`immutable` is the only semantic variation. There is no `copyOnWrite` and no `concurrent`.

**`copyOnWrite` is not implementable here.** Copy-on-write needs refcounting to detect that storage is shared before mutating it. `own` guarantees exactly one owner, so there is never a second owner to detect — the copy would be either always taken or never needed, and neither is copy-on-write.

**`concurrent` is not a variation.** A thread-safe map is a different algorithm — striped locks or a lock-free structure — not a representation of a hash map, and per-operation locking makes compound operations (`if (not m.containsKey(k)) { m.put(k, v) }`) look safe while they still race. Shared mutation is served by `Lock` and `Channel<T>` in `bestie.lib.concurrency`, where the reader is already thinking about threads. Shared *reading* is served by `freeze()` below, which needs no lock at all.

### 4.1 What `immutable` Means Here

`immutable` is a **variation**, selected in type position like any other:

```bestie
val own ls : List<int>.immutable = ...
```

It means exactly what it means everywhere else in Bestie (`core/immutability.md` §2.1): **the mutation API is unavailable.** `add`, `insert`, `remove`, and `ls[i] = v` are compile-time errors on an immutable collection.

```bestie
val own ls : List<int>.immutable = ...
ls.add(4)          // ❌ compile-time error: 'add' is not available on an immutable list
val n  = ls[0]     // ✅ reading is fine
val p  = ls.address()   // ✅ a ptr<const List<int>.immutable>: share it with any thread
val ls2 = ls       // ❌ as for every collection: move it, or write ls.copy()
```

**It is freeze, not persist.** `add` does not return a new collection. A persistent collection would allocate on every call that reads like an update and hand the caller an `own` obligation for each one; making that affordable requires structural sharing, which requires refcounting to know when a shared node dies, and `own` guarantees exactly one owner. There is nothing to share, and no garbage collector to absorb the difference.

This is also why `str` needs no equivalent: `str` has no mutation API at all, so `s + " world"` builds new text rather than changing `s`, and there is nothing for a modifier to remove.

**Obtaining one.** Either construct it directly, or freeze a mutable collection with `freeze()`, which consumes ownership:

```bestie
val own ls = List<int>.new()
ls.add(1)
ls.add(2)

val own frozen = ls.freeze()        // List<int>.immutable — ls is now invalid
```

Because `freeze()` ends the source, no mutable path to that storage survives, which is what makes the result safe to share across threads with no lock (`core/oop.md` §14).

**Comparison:**

| Mechanism | Mutation call | Rebind the name? |
| --------- | ------------- | ---------------- |
| `List<T>` | modifies in place | depends on `val` / `var` |
| `List<T>.immutable` | compile-time error | depends on `val` / `var` |
| `const` (literal only) | compile-time error | ❌ always |

There is no per-binding freeze. A frozen binding would leave other references to the same collection free to mutate it, so it could never carry the guarantee that makes immutability worth having (`core/immutability.md` §6).

---

## 5. Collection Literals and `const`

Collection literals use `{}` syntax and are compile-time parsed with explicit runtime allocation semantics.

```bestie
val own a : Set<int> = {1,2,3}
val own b : Map<own str, int> = {"a": 1, "b": 2}
```

> **A literal does not imply immutability.** A bare `{...}` literal produces a **mutable** collection. The literal only supplies the initial elements; it does not freeze them. A collection is a reference type, so `val` freezes the binding and not the contents — unlike a core `array<T>`, which is a value type and is frozen whole by `val` (`core/types.md` §5.13):
>
> ```bestie
> val own ys : List<int> = {1, 2, 3}   // binding frozen, elements mutable
> ys.add(4)   // ✅ allowed — list grows
> ```
>
> Immutability is always **opt-in** and explicit:
> * `val` — freezes the binding only; contents stay mutable
> * `immutable` — the mutation API is unavailable; a variation, reached via `freeze()`
> * `const` — compile-time constant in read-only memory (requires a literal)
>
> See `core/immutability.md` §5 (arrays) and §7 (collections) for the full per-type model.

### 5.1 Literal Rules

* **Duplicates that the compiler can see are an error.** In a `Set` literal of constants a repeated element is a mistake, and so is a repeated key in a `Map` literal.
* **Duplicates that appear only at run time follow the ordinary rules**, as if the literal were written as a series of calls. In `{a, b}` with equal values, the second `add` changes nothing. In `{k1: v1, k2: v2}` with equal keys, the second `put` replaces the value.

```bestie
val own x : Set<int> = {1,2,2} // ❌ compile-time error
val own y : Map<own str, int> = {"a": 1, "a": 2} // ❌ compile-time error
```

---

### 5.2 `const` Collections

A collection may be declared `const` **only if** it is created via a literal. The reverse does **not** hold: using a literal does not by itself make a collection `const` or immutable — `const` must be written explicitly, exactly as for `array<T>` (`const arr : array<int>[] = {1,2,3}`).

```bestie
const XS : Set<int> = {1,2,3}
const YS : Map<own str, int> = {"x": 1}
```

Invalid:

```bestie
const A = Set<int>.new()          // ❌ runtime allocation
const B = Map<own str, int>.new()      // ❌ runtime allocation
```

`const` collections:

* Are fully immutable — the mutation API is unavailable, as with the `immutable` variation
* Have no heap allocation
* Reside in read-only memory
* `copy()` gives an ordinary, mutable collection on the heap

A `const set` or `const map` obliges the compiler to build the hash table (or tree) at compile time and emit it into `.rodata`, which fixes that representation into the binary. That is a real code-generation obligation, not a free annotation — see `docs/compiler/compiler-architecture.md`.

---

## 6. Collection Methods

The same name means the same thing on every collection. `List` is in §2a.2 and `Bounded` in §2b. `Read<T>` is what reading an element gives (`utils.md` §2.4).

**On every collection:** `size()`, `isEmpty()`, `clear()`, `freeze()` (§9.4), `copy()` and `deepCopy()` (`utils.md` §7.5). The ones with one block of storage — the array-backed `List`, the `hash` variations, `Deque`, and `PriorityQueue` — also have `capacity()` and `reserve(count)`. `clear()` frees the elements that the collection owns.

### 6.1 `Set<T>`

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `add(value: T)` | `bool` | `true` if it was added. `false` if an equal element is there already: the set does not change, and an `own` value is freed |
| `contains(value: Read<T>)` | `bool` | |
| `remove(value: Read<T>)` | `bool` | Whether it was there. An element that the set owns is freed |

### 6.2 `Map<K, V>`

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `put(key: K, value: V)` | `void` | Adds the entry, or replaces the value of an equal key. What the map owned and no longer needs, the old value and the second key, is freed |
| `replace(key: Read<K>, value: V)` | `V ?` | Replaces the value of an existing key and gives the old one back. Absent, with `value` freed, when there is no such key |
| `get(key: Read<K>)` | `Read<V> ?` | The value to read, or absent. `m[k]` is the same |
| `find(key: Read<K>)` | `ptr<V> ?` | The address of the value, to change it in place |
| `containsKey(key: Read<K>)` | `bool` | |
| `remove(key: Read<K>)` | `V ?` | Takes the value out. The key is freed if the map owns it |
| `keys()` · `values()` | `MapKeys<K, V>` · `MapValues<K, V>` | Views, see §6.3 |

```bestie
val own ages : Map<own str, int> = {"ann": 31}

ages["ann"]                      // int ?
ages["bob"] = 27                 // put

if (val n = counts.find(word)) { // counts: Map<own str, int>
    n.val += 1                   // one lookup, and no text is copied
} else {
    counts.put(word.toStr(), 1)  // the text is copied only for a new word
}

if (val u = usersById.get(7)) { println(u.val.name) }    // Map<int, own User>: a ptr<User>
```

**A map has no `at`**, so `m[k]` is a value and not a place (`core/lang.md` §15.3). A key may be missing, and a place cannot be. `m[k] += 1` is a compile-time error for the same reason: `m[k]` is an `int ?`. An address from `find` is valid until the next `put` or `remove`; on the `tree` and `linked` variations, until that entry is removed.

### 6.3 Looking at Keys and Values

`keys()` and `values()` give a **view**: they copy nothing, allocate nothing, and show the map as it is.

```bestie
for (name in scores.keys()) { println(name) }                       // a str for an own str key
val own names = scores.keys().asSequence().map(k => k.toStr()).toList()    // a copy, and it says so
```

* A `MapKeys` is an `Iterable<Read<K>>` with `size()` and `contains(key)`, which is as fast as `containsKey`. A `MapValues` is an `Iterable<Read<V>>` with `size()`. Neither is a `Set` or a `List`, since those own their elements.
* The entries need no method: the map itself gives them, `for ((name, score) in scores)`.
* A view holds the address of the map. Do not add or remove entries while you walk it, as with a `for` loop over the map.

### 6.4 `Deque<T>`

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `addFirst(value: T)` · `addLast(value: T)` | `void` | O(1); grows when full |
| `removeFirst()` · `removeLast()` | `T ?` | Takes the element out. Absent when empty |
| `get(index: int)` · `at(index: int)` | `Read<T>` · `ptr<T>` | O(1), counted from the front. **Panics** out of bounds |

A `Deque<T>` is a **ring buffer**: one contiguous block with a start position that wraps around. Every index is one addition and one mask away, so `dq[i]` is O(1) anywhere, also in the middle. The elements may wrap past the end of the block, which is why there is no slice of a deque. Growing moves the elements, as in a `List`.

### 6.5 `PriorityQueue<T>`

| Method | Returns | Notes |
| ------ | ------- | ----- |
| `add(value: T)` | `void` | O(log n) |
| `peek()` | `Read<T> ?` | The top element, read-only; absent when empty. O(1) |
| `remove()` | `T ?` | Takes the top element out. O(log n) |

---

## 7. Functional Operations

Lib collections **do not include functional methods** (`map`, `filter`, `fold`).

Functional behavior is provided by:

* `bestie.lib.functional`
* Extension functions

```bestie
val sum = bestie.lib.functional.fold(xs[..], 0, (acc: int, x: int) => acc + x)
```

This keeps collections minimal and zero-cost. To chain several operations without building a list at each step, start from `xs.asSequence()` (`functional.md`).

---

## 8. `for/in` and `Iterable<T>`

All collections and `array<T>` (core) implement `Iterable<T>`. The `for/in` loop works with every one of them naturally — no conversion, no import, no adapter required.

```bestie
val arr     : array<int>[]     = {1, 2, 3}
val own ls  : List<int>        = {4, 5, 6}
val own xs  : Set<own str>     = {"a", "b", "c"}
val own dq  : Deque<int>.queue = Deque<int>.queue.new(7, 8, 9)

for (n in arr) { print(n.toStr()) }
for (n in ls)  { print(n.toStr()) }
for (s in xs)  { print(s) }
for (n in dq)  { print(n.toStr()) }
```

### Map iteration

`Map<K,V>` iterates over its entries, as pairs of `(Read<K>, Read<V>)`. Use tuple destructuring in the `for` header:

```bestie
val own prices : Map<own str, int> = {"apple": 3, "bread": 5}

for ((item, price) in prices) {
    print(item + " costs " + price.toStr())
}
```

To iterate keys or values only, use the view methods:

```bestie
for (k in prices.keys())   { print(k) }
for (v in prices.values()) { print(v.toStr()) }
```

### Rules

* `Iterable<T>` does not imply mutability — iterating never modifies the collection
* Iteration order is defined by the representation: insertion order for linked variants, unspecified for hash-backed, sorted for tree-backed
* `for/in` is preferred over direct `.next()` calls in user code
* `array<T>` iterates in index order, from `0` to `length - 1`

---

## 8a. Indexing, Negative Indexing, and Slicing

Collections reuse the **same indexing and slicing surface** defined for `array<T>` and `slice<T>` in `core/types.md` (§5–§6). There is one convention across the language — `array<T>` and array-backed `List<T>` behave identically — but a collection only exposes what its representation can do **without hidden cost**.

### 8a.1 What each collection supports

| Collection | `c[i]` positional | `c[-i]` from end | `c[lo..hi]` slice |
| ---------- | ----------------- | ---------------- | ----------------- |
| `List<T>` (array-backed) | ✅ O(1) | ✅ O(1) | ✅ → `slice<T>` view (no copy) |
| `Bounded<T, N>` | ✅ O(1) | ✅ O(1) | ✅ → `slice<T>` view (no copy) |
| `Deque<T>` | ✅ O(1) | ✅ O(1) | ❌ no view — see §8a.5 |
| `List<T>.linked` | ❌ use a cursor (§2a.3) | ❌ `last()` | ❌ no view — see §8a.5 |
| `array<T>` (core) | ✅ O(1) | ✅ O(1) | ✅ → `slice<T>` view |
| `Set<T>`, `PriorityQueue<T>` | ❌ not positional | ❌ | ❌ |
| `Map<K,V>` | `m[key]` is **key** access, not positional | ❌ | ❌ |

**The first three have `at`, so `c[i]` is a place**: `users[0].name` reads one field, `points[i].x = 4` writes one, and nothing is copied (`core/lang.md` §15.3). `Set` and `PriorityQueue` do not have it because writing an element in place would break the order they keep it in. `Map` does not have it because a key may be missing (§6.2).

### 8a.2 Negative indexing

`List`, `Deque`, and `Bounded` have `at` and `size()`, so `c[-i]` counts from the end: it stands for `c[c.size() - i]`, and `c[-1]` is the last element (`core/lang.md` §15.3). It is the written minus that counts; a variable that holds `-1` is out of bounds. It costs the same as `c[i]`, which is O(1) on all three. Out-of-range negative indices **panic**, identical to positive access.

```bestie
val own ls : List<int> = {10, 20, 30, 40}
ls[-1]    // 40
ls[-2]    // 30
```

### 8a.3 `deque[-1]` and the end accessors

For a `Deque<T>`, end indexing is defined in terms of `first()` and `last()` (§8b) — same element, different empty-behavior:

```bestie
val own dq : Deque<int>.queue = Deque<int>.queue.new(10, 20, 30)

dq[-1]            // 30  — equivalent element to dq.last()
dq[0]             // 10  — equivalent element to dq.first()
```

| Expression | Returns | On empty deque |
| ---------- | ------- | -------------- |
| `dq[-1]` | `T` | **panics** (like all `[]` access) |
| `dq.last()` | `T ?` | absent |
| `dq[0]` | `T` | **panics** |
| `dq.first()` | `T ?` | absent |

So `dq[-1]` and `dq.last()` read the **same element**; they differ only at the boundary. Use `dq[-1]` when a present element is an invariant (you *expect* it to be there) and use `dq.last()` when emptiness is an expected, recoverable case.

### 8a.4 Slicing collections

Slicing follows the core `slice<T>` rules (`core/types.md` §6) and only applies to **contiguous** storage:

```bestie
val own ls : List<int> = {10, 20, 30, 40, 50}

val view : slice<int> = ls[1..4]   // borrowed view over {20, 30, 40} — no copy
val tail               = ls[-2..]  // {40, 50}
val own copy : List<int>   = ls[1..4].toList()   // explicit O(n) owned copy
```

* Array-backed `List<T>` yields a `slice<T>` borrowing the list's buffer. While that slice is alive the list **cannot grow/reallocate** (borrow rule) — the compiler enforces this, preventing a dangling view.
* A mutable list sliced as `slice<var T>` allows `view[i] = v` to write through to the list.

### 8a.5 Edge cases — when you must use methods, not `[]`

The `[lo..hi]` view and positional `[]` are not available everywhere. In these cases you use accessor/conversion methods instead:

1. **Empty-safe access.** `c[i]`, `c[-1]`, and `get(index)` **panic** out of bounds. When absence is expected, use the `T ?`-returning accessors: `first()` / `last()` return `T ?` on every ordered collection (§8b), `list.indexOf(value)` returns `int ?`, and `map.get(key)` returns `Read<V> ?`. These never panic.

2. **`Set<T>` has no positional index.** A set has no stable position, so `xs[2]` does not exist. Use `contains(value)`, or iterate with `for/in`. There is no slicing.

3. **`Map<K,V>` indexing is key access, not positional.** `m[k]` looks up the value for key `k`. For a `Map<int, V>`, `m[-1]` is a lookup for the key `-1` — **not** "the last entry." Positional and end-relative indexing therefore do not apply to maps; iterate the map, `keys()`, or `values()` to reach a position, and `first()` / `last()` on the ordered variants (§8b).

4. **Unordered (hash) variants have no "first/last/from-end."** `Set<T>` (hash) and `Map<K,V>` (hash) have no defined order, so end-relative or positional access is meaningless. Use an ordered variant (`linked` / `tree`) when order matters.

5. **Non-contiguous storage cannot produce a slice view.** `List<T>.linked`, `Set<T>`, and `Map<K,V>` are not contiguous, and a `Deque<T>` may wrap around, so `c[lo..hi]` would have to copy. Bestie does **not** hide that cost behind slice syntax — slicing is unavailable on them. To get a sub-range, copy explicitly (`.toList()` then slice the result) or traverse it without a copy: `xs.asSequence().drop(lo).take(hi - lo)` (`functional.md`), which still walks past the first `lo` elements.

6. **Searching by value, not position.** To find *where* a value is, use `list.indexOf(value): int ?` — `[]` is for when you already know the index.

---

## 8b. `Ordered<T>` — First, Last, Reversed

A collection whose elements have a defined order implements `Ordered<T>`:

```bestie
protocol Ordered<T> ext Iterable<T> {
    fun first(): T ?             // absent when empty
    fun last(): T ?              // absent when empty
    fun reversed(): Ordered<T>   // a view from last to first; copies nothing
}
```

```bestie
val own scores : Map<own str, int>.tree = {"ann": 92, "bob": 85, "cy": 77}

scores.first()                                    // ("ann", 92)
for ((name, score) in scores.reversed()) { … }    // cy, bob, ann
```

| Type | `Ordered` | The order |
| ---- | --------- | --------- |
| `List<T>`, `List<T>.linked`, `Bounded<T, N>` | ✅ | Position |
| `Deque<T>`, `.queue`, `.stack` | ✅ | Front to back |
| `Set<T>.linked`, `Map<K,V>.linked` | ✅ | Insertion |
| `Set<T>.tree`, `Map<K,V>.tree` | ✅ | Sorted |
| `Set<T>`, `Map<K,V>` (hash) | ❌ Compile-time error | None |
| `PriorityQueue<T>` | ❌ Compile-time error | Only the top is defined: use `peek()` |

**The protocol follows `Read<T>`:** a `List<own User>` implements `Ordered<ptr<User>>`, so `first()` gives a `ptr<User> ?`, and nothing is copied or taken out (`utils.md` §2.4). A map's element is its `(Read<K>, Read<V>)` entry. The `.immutable` form of an ordered collection is ordered too.

```
error: 'Set<own str>' has no 'first' — a hash set has no order; use Set<own str>.linked or Set<own str>.tree
```

**Cost.** `first()` and `last()` are O(1), and O(log n) on tree variants. `reversed()` is O(1) and allocates nothing; walking the view costs what walking forward costs.

**Rules**

* `reversed()` returns a concrete view type, as `iterator()` does, so calls are static. It shows the collection as it is, without a copy. For a reversed copy, write `xs.reversed().toList()`.
* The view does not outlive the collection. On an array-backed `List<T>` it holds a slice, so the compiler checks this and the list cannot grow meanwhile (`core/types.md` §6). On the others, do not change the collection while walking the view, as with a `for` loop.
* `array<T>` and `slice<T>` have the same three operations as extension functions from this package. An extension does not add a protocol (`core/fp.md` §11.5), so generic code over contiguous data takes a `slice<T>`.
* **Reading is shared; adding and removing are not.** `Ordered<T>` has no `addFirst` or `removeFirst`. On an array-backed list adding at the front is O(n), and a tree chooses each element's place itself, so one method name would hide different costs or have no meaning. `Deque<T>` has both, because both are cheap there.

Use it to write one function over every ordered collection:

```bestie
fun <C impl Ordered<T>, T> ends(xs: C): (T ?, T ?) = (xs.first(), xs.last())

val (oldest, newest) = ends(log.address())     // a collection is passed by address (utils.md §2.3)
```

---

## 9. Conversions

Conversions between collections are **explicit method calls**.
No implicit coercion between collection types ever occurs.
Every conversion allocates a new collection, except `freeze()`, which changes only the type (§9.4). `keys()` and `values()` are not conversions but views (§6.3).

**Conversions *from* a core type are extension functions declared here, not core methods.** `array<T>` and `slice<T>` are core types (`core/types.md` §5–6), but a method that returns a `List<T>` or a `Set<T>` belongs to the layer that owns `List` and `Set` — otherwise core's surface is pinned to this package's type names. This mirrors the split core already applies to `str`: core has `byteSize()` and `chars()`; `substring()` and `toInt()` are extensions in `bestie.lib.strings`.

```bestie
import bestie.lib.collections

val arr : array<int>[] = {1, 2, 3}
val own ls = arr.toList()    // extension declared here
val own xs = arr.toSet()     // extension declared here
```

Extension functions are statically resolved and monomorphized (`core/fp.md` §11.2) — calling `arr.toList()` costs exactly what a built-in method would.

### 9.1 Conversion Table

Rows marked **ext** are extension functions on a core type, declared in this package. The rest are ordinary methods on this package's own types.

| Source | Method | Target | Notes |
| ------ | ------ | ------ | ----- |
| `array<T>` | `toList()` **ext** | `List<T>` | New array-backed list |
| `array<T>` | `toSet()` **ext** | `Set<T>` | New hash set; deduplicates |
| `slice<T>` | `toList()` **ext** | `List<T>` | New owned list; O(n) copy |
| `List<T>` | `toSet()` | `Set<T>` | New hash set; deduplicates |
| `Set<T>` | `toList()` | `List<T>` | New list in iteration order |
| `xs.reversed()` | `toList()` | `List<T>` | New list, last element first (§8b) |
| `Set<T>` | `asMapKeys(own this, default: V)` | `Map<T, V>` | **Consumes the set**: each element moves and becomes a key, so no text is copied. Every value is a copy of `default` |
| any `C` | `freeze()` | `C.immutable` | **Consumes ownership** — see §9.4. No copy |

### 9.2 Examples

**`array` ↔ `List`**

```bestie
val arr : array<int>[] = {1, 2, 3}
val own ls : List<int> = arr.toList()   // new list from array

val own ls2 : List<int> = {4, 5, 6}
var arr2 : array<int>[3] = array<int>[3].fill(0)
arr2[..].copyFrom(ls2[..])             // panics if ls2.size() != 3
```

There is no `toArray()`. An array's length is a compile-time constant and a list's is not, so the conversion would have to invent a length. Copying into an array you declared states it.

**`List` / `array` → `set`**

```bestie
val own ls : List<int> = {1, 2, 2, 3}
val own xs : Set<int>  = ls.toSet()         // {1, 2, 3} — duplicates removed
```

**`set` → map keys**

```bestie
val own permissions : Set<own str> = {"read", "write", "admin"}
val own access : Map<own str, bool> = permissions.asMapKeys(false)
// {"read": false, "write": false, "admin": false}

access.put("read", true)
```

**`map` → a list of its values**

```bestie
val own scores : Map<own str, int> = {"alice": 92, "bob": 85}

val own values = scores.values().asSequence().toList()    // {92, 85}, in the map's order
```

### 9.3 Rules

* `to*()` methods produce a **new, independent collection** — modifying the result does not affect the source
* `asMapKeys()` is the only conversion that takes a parameter (the default value for every key)
* `toSet()` on a source with duplicates silently deduplicates — the resulting set contains only unique elements
* A conversion copies elements, so they must be copyable. To copy a collection of objects, write `deepCopy()`; to hand it on, `move` it

---

### 9.4 `freeze()` — the one bridge into `immutable`

`List<int>` and `List<int>.immutable` are distinct, invariant types (§3.3), so neither converts to the other implicitly. `freeze()` is the only bridge, and it **consumes ownership**:

```bestie
fun freeze(own this): own List<int>.immutable        // a method of List<int>
```

```bestie
val own ls = List<int>.new()
ls.add(1)
ls.add(2)

val own frozen = ls.freeze()        // List<int>.immutable
ls.add(3)                           // ❌ ls was consumed
frozen.add(3)                       // ❌ 'add' is not available
```

Why ownership must be consumed: a plain `List<int>` → `List<int>.immutable` conversion would leave the caller holding a mutable alias to the same storage, so "immutable" would mean only *"I will not mutate it"* — useless for the thread-safety guarantee that is the point (`core/oop.md` §14). Because `freeze()` is a consuming method (`core/oop.md` §9.1.1), no mutable path survives the call, and the result is safe to share across threads with no lock.

`freeze()` performs **no copy and no allocation**. The storage is unchanged; only the static type of the handle differs. It is available on every collection family. Core `array<T>` does not need it: an array is a value type, and a `val` array is already frozen (`core/types.md` §5.13).

There is no `thaw()`. To get a mutable collection back, copy explicitly — `frozen.copy()` — which allocates and says so.

---

## 10. Summary

Bestie collections are:

* Generic and type-safe
* Explicitly constructed
* Deterministic in memory layout whenever the selected representation permits it
* Ownership-aware
* Compile-time validated
* Free of hidden allocation behavior
* Explicitly immutable via `immutable` or `const`
* Universally iterable — every collection and `array<T>` work with `for/in` without conversion
* Uniformly indexed — `[i]`, `[-i]`, and `[lo..hi]` follow the same convention as core `array<T>`/`slice<T>`, exposed only where the representation supports it without hidden cost (§8a)
* Readable from both ends — `first()`, `last()`, and `reversed()` on every collection with a defined order (§8b)

`List<T>` is the go-to dynamic collection. Its array-backed default is efficient and familiar. Switch to `List<T>.linked` when the access pattern calls for it.

`array<T>[N]` (in `core/types.md`) is the static alternative — same indexing syntax, a length fixed at compile time, C layout, no growth. `Bounded<T, N>` sits between them: a capacity fixed at compile time, a count that changes, and no heap.

Conversions between any two collection types are explicit `to*()`/`as*()` method calls — no implicit coercion, no surprise allocation.

> Collections in Bestie are **explicit tools**, not abstractions with surprises — matching the language's core philosophy of predictability, safety, and control.
