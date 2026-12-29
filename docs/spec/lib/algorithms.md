# Bestie Lib — Algorithms (`bestie.lib.algorithms`)

This document defines the **general-purpose algorithms** provided by Bestie’s library, `lib`.

Algorithms in Bestie are:

* **Explicit**
* **Generic**
* **Allocation-aware**
* **Deterministic**
* **Zero-surprise**

They operate on **collections, iterators, and ranges**, without introducing hidden memory allocation, implicit copying, or runtime polymorphism.

---

## 1. Design Philosophy

Bestie algorithms follow strict rules:

1. **Algorithms do not own data**
2. **No implicit allocation** — `stableSort` alone allocates, and its description says how much
3. **No hidden mutation**
4. **Order, stability, and cost are explicit**
5. **Dispatch is compile-time**

Algorithms are **functions**, not methods.
They are reusable, composable, and predictable.

---

## 2. Supported Algorithm Categories

`bestie.lib.algorithms` provides:

* Ordering & searching
* Aggregation
* Partitioning
* Transformation
* Iteration helpers

### How these signatures are written

Every algorithm here takes its data in one of two ways, and the parameter says what it needs:

| Parameter | Accepts | Used by |
| --------- | ------- | ------- |
| `slice<T>` | Anything contiguous: an `array<T>[N]`, an array-backed `List<T>`, a `Bounded<T, N>`, or a part of one | Searching, where the cost depends on O(1) indexing |
| `slice<var T>` | The same, when it may be written | Sorting and partitioning in place |
| `<C impl Iterable<T>>` | Every collection variation, and core arrays, slices, and ranges | Reading from the first element to the last |

`nums[..]` at the call shows that a function works on the elements themselves. A `List<T>.linked` has no slice, so a call that would be slow on it does not compile.

**Elements that are objects.** Sorting and partitioning **move** elements within the slice and never copy one, so they work on a `List<own User>` as well as on a `List<int>`. A callable that looks at an element receives a `Read<T>` (`utils.md` §2.4): the value itself for an `int` or a `Point`, a `str` for an `own str`, and a `ptr<const User>` for an `own User`.

---

## 3. Sorting Algorithms

### 3.1 `sort`

```bestie
fun <T impl Comparable> sort(data: slice<var T>): void
fun <T, F impl fn(Read<T>, Read<T>) -> bool> sort(data: slice<var T>, before: F): void
```

Purpose:

* Sorts elements **in-place**
* Order is **not stable**

Properties:

* Mutates input
* No allocation
* The first form orders by `compareTo`, so it needs `Comparable`. On floats that puts NaN last (`core/types.md` §2.4)
* The second form orders by a callable that says whether `a` comes **before** `b`. It must be a strict order: `before(x, x)` is `false`

Example:

```bestie
var own nums : List<int> = {4, 1, 3}
sort(nums[..])

var fixed : array<int>[] = {9, 2, 7}
sort(fixed[..])                                  // arrays sort exactly like lists

sort(nums[..], (a, b) => a > b)                  // largest first
sort(people[..], (a, b) => a.age < b.age)        // Person is a value
sort(users[..], (a, b) => a.val.name < b.val.name)   // List<own User>: a and b are pointers
```

The callable is a generic parameter, so the comparison is inlined into the sort. C's `qsort` calls through a function pointer for every comparison.

A callable that is not a strict order gives an unspecified order. It never reads outside the slice, and no element is lost or doubled.

Use when:

* Performance matters more than stability

---

### 3.2 `stableSort`

```bestie
fun <T impl Comparable> stableSort(data: slice<var T>): void
fun <T, F impl fn(Read<T>, Read<T>) -> bool> stableSort(data: slice<var T>, before: F): void
```

Purpose:

* Stable in-place sorting
* Preserves relative order of equal elements

Properties:

* **Allocates one temporary buffer** of at most half the elements, and frees it before it returns. It is the only algorithm in this package that allocates. For code without a heap there is `sort`
* Stability is guaranteed
* Deterministic ordering

Use when:

* Order preservation matters, as when sorting by name and then by age

---

## 4. Searching Algorithms

### 4.1 `binarySearch`

```bestie
fun <T impl Comparable> binarySearch(data: slice<T>, target: Read<T>): int ?
```

Rules:

* Input **must be sorted** in the order of `compareTo`
* Returns `int ?` — the index, or absent. When several elements are equal to `target`, it is the first of them

Example:

```bestie
if (val i = binarySearch(nums[..], 3)) {
    println("found at ${i}")
} else {
    println("not found")
}
```

A miss is represented by absence, not by `-1`.

### 4.2 `lowerBound`

```bestie
fun <T impl Comparable> lowerBound(data: slice<T>, target: Read<T>): int
fun <T, P impl fn(Read<T>) -> bool> lowerBound(data: slice<T>, isBefore: P): int
```

Returns the first index whose element is **not** before the target, or `data.length` when all are. That is the place where `target` can be inserted so that the data stays sorted:

```bestie
nums.insert(lowerBound(nums[..], n), n)

val from = lowerBound(events[..], e => e.time < start)     // the first event at or after start
val to   = lowerBound(events[..], e => e.time < end)
show(events[from..to])
```

The second form searches by any property. Its input must have all elements for which `isBefore` is `true` in front of the others.

---

## 5. Min / Max Utilities

### 5.1 `min`

```bestie
fun <T impl Comparable> min(a: T, b: T): T
```

### 5.2 `max`

```bestie
fun <T impl Comparable> max(a: T, b: T): T
```

Rules:

* Pure functions
* No allocation
* Compile-time dispatch
* `T` is a copyable type, because the result is a copy
* They compare with `compareTo`. For floats that means NaN counts as larger than every number: `min(x, NAN)` is `x`, and `max(x, NAN)` is NaN (`core/types.md` §2.4)

---

### 5.3 `clamp`

```bestie
fun <T impl Comparable> clamp(
    value: T,
    lower: T,
    upper: T
): T
```

Guarantees:

* Result ∈ [lower, upper]
* Deterministic comparison

---

## 6. Partitioning

### 6.1 `partition`

```bestie
fun <T, P impl fn(Read<T>) -> bool> partition(
    data: slice<var T>,
    predicate: P
): int
```

Purpose:

* Reorders elements so that:

  * Predicate-true elements come first
* Returns partition index

Properties:

* In-place
* Unstable
* No allocation

Example:

```bestie
val idx = partition(nums[..], x => x % 2 == 0)
```

---

## 7. Folding & Reduction

`fold` is in `bestie.lib.functional` (`functional.md`), next to `map` and `filter`. There is one `fold`, and it is not repeated here.

---

## 8. Zipping

### 8.1 `zip`

```bestie
fun <CA impl Iterable<A>, CB impl Iterable<B>, A, B> zip(a: CA, b: CB): ZipSequence<CA, CB, A, B>
```

Rules:

* Stops at the end of the shorter one
* The result is a `Sequence<(A, B)>` (`functional.md`): it takes one element of each when the loop asks, allocates nothing, and can be chained
* The sources are passed as in all generic code, as a slice or by address (`utils.md` §2.3)

Example:

```bestie
for ((name, score) in zip(names[..], scores[..])) {
    println("${name}: ${score}")
}
```

---

## 9. Error & Safety Guarantees

Algorithms in `bestie.lib.algorithms`:

* Never use exception-style control flow
* Never hide allocation
* Never assume mutability
* Never cross thread boundaries implicitly

Misuse (e.g. binarySearch on unsorted data) is a **logic error**, not undefined behavior.

---

## 10. Relationship with Functional Utilities

`bestie.lib.algorithms` complements:

* `bestie.lib.functional` (`map`, `filter`, etc.)
* `Iterator<T>`, `Iterable<T>`, and `Read<T>` of `bestie.lib.utils`

Algorithms are **foundational**, not syntactic sugar.

---

## 11. What Is Deliberately Excluded

Not included in `bestie.lib.algorithms`:

* Parallel algorithms
* Lazy and infinite sequences
* Hints for vectorizing. Write such a loop with `simd<T>[N]` (`core/types.md` §5a)
* Runtime specialization

These belong to:

* `bestie.lib.concurrency` — `WorkerPool` runs an algorithm on several cores (`concurrency.md` §9)
* `bestie.lib.functional` — `Sequence<T>` computes values on demand
* Domain-specific libraries

---

## 12. Summary

`bestie.lib.algorithms` is:

* Predictable
* Fast
* Explicit
* Allocation-aware
* Free of magic

It gives Bestie:

* The power of STL-style algorithms
* Without the ambiguity
* Without runtime surprises

Algorithms do one thing.
They do it well.
And they tell you exactly what they cost.
