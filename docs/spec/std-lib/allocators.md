# Bestie Standard Library — Allocators Package

This document defines the **allocators package** of the Bestie standard library.
These allocators provide explicit, deterministic allocation strategies for performance-sensitive code.

Allocators in Bestie are:

* Explicit
* Deterministic
* Composable
* Free of hidden fallback behavior
* Compatible with core ownership semantics

---

## 1. Design Goals

The allocators package exists to provide:

1. Predictable allocation cost
2. Visible lifetime boundaries
3. Alternative strategies without changing core language semantics
4. Debug visibility when needed

Allocators are **library-level tools**.
They do not change the core memory model.

---

## 1.1 Class Kinds and Ownership Rationale

The three strategy allocators in this package — `Arena`, `FixedBuffer`, `Debug` — are **`class`**, not `value class` or `data class`. (`Heap`, §4a.3, is a zero-sized `value class`: it holds no state, and forwards to the program's allocator.)

The reasoning applies uniformly:

* Each allocator has **mutable internal state** (an allocation cursor, a used-bytes counter, allocation records)
* Each allocator has **identity** — copying an arena would produce two objects that believe they own the same backing buffer, leading to double-free
* Each allocator **owns its backing memory** via a raw `ptr<byte>` that it is responsible for freeing through `release()`
* `value class` is copy-by-value and cannot contain `own` fields — neither property is compatible with a mutable memory region

Field ownership inside allocators uses raw `ptr<byte>` for the backing buffer. `ptr<T>` carries no ownership qualifier — the allocator itself is the owner and discharges the obligation through `release()`. All other internal fields (capacity, used bytes) are plain integer primitives with no qualifier.

---

## 2. Arena

`Arena` is a **`class`** that provides region-based allocation.

It allows fast allocation and bulk deallocation with well-defined lifetime semantics.

### Construction

```bestie
val arena = Arena.new(1, MB)
```

* `size: int` — numeric size
* `unit: SizeUnit` — enum (`KB`, `MB`, `GB`)

### Allocation

```bestie
val n = arena.add(42)         // ptr<int>
val xs = arena.add(listOfInts) // ptr<List<int>>
```

* `add(T)` allocates a single value and returns a `ptr<T>` into arena-owned storage
* `add(List<T>)` allocates a contiguous sequence and returns a `ptr<List<T>>` into arena-owned storage

All allocations belong to the arena and share the same lifetime.

### Lifetime Control

```bestie
arena.reset()   // reuse memory
arena.release() // invalidate arena
```

* `reset()` clears all allocations but keeps the arena usable
* `release()` permanently invalidates the arena; further safe use is rejected when statically provable

### Rules

* Arenas do not move memory after allocation
* Arenas do not escape their owning scope
* A `ptr<T>` returned by `add` is programmer-owned: use after `release()` is a dangling pointer — not a compile-time error
* Arenas do not participate in ordinary `own` transfer semantics

---

## 3. FixedBuffer

`FixedBuffer` is a **`class`** that allocates from a fixed-capacity contiguous region.

It is useful when memory limits must be strict and known in advance.

### Construction

```bestie
val fixed = FixedBuffer.new(4, KB)
```

### Allocation

```bestie
val p = fixed.alloc(256) // ptr<byte> ?
```

Semantics:

* Success returns a present `ptr<byte>`
* Capacity exhaustion returns absent
* No implicit heap fallback is allowed

### Lifetime Control

```bestie
fixed.reset()   // clears allocation cursor
fixed.release() // invalidates backing region
```

### Rules

* Capacity is fixed after creation
* Allocation order is deterministic
* No hidden reallocation or growth

---

## 4. Debug

`Debug` is a **`class`** that wraps another allocator and adds diagnostics.

It is intended for leak tracking, double-free detection, and usage reporting in development builds.

### Construction

```bestie
val arena = Arena.new(1, MB)
val debug = Debug.new(arena)
```

### Diagnostics

```bestie
debug.report()
debug.assertNoLeaks()
```

### Rules

* Debug instrumentation must not hide ownership boundaries
* Debug wrapper must preserve the wrapped allocator's allocation semantics
* Debug features add visibility, not policy changes

---

## 4a. `GlobalAllocator` and `Aligned<T, A>`

### 4a.1 `GlobalAllocator`

The protocol a program's heap allocator implements (`core/freestanding.md` §3.4):

```bestie
protocol GlobalAllocator {
    fun alloc(size: uint, align: uint): ptr<byte> ?
    fun free(p: ptr<byte>, size: uint, align: uint): void
}
```

* `alloc` returns absent when memory is exhausted; the compiler-generated allocation path turns that into a panic, or into an error for fallible allocation APIs.
* `free` always receives the size and alignment of the original allocation — deallocation is sized (`memory-layout.md` §10).
* One module-level `val` per program is registered with `@globalAllocator`. On hosted targets it replaces the default allocator; on freestanding targets it is the only one.

### 4a.1.1 Typed Allocation

`alloc` and `free` deal in bytes, for code that implements allocators. Code that *uses* an allocator works in types. Every type that implements `GlobalAllocator` gets four extension methods, defined once here:

```bestie
fun <T> create(v: T): ptr<T> ?                          // one T, initialized to v
fun <T> destroy(p: ptr<T>): void
fun <T> createSlice(n: int, fill: T): slice<var T> ?    // n elements, each initialized to fill
fun <T> destroySlice(s: slice<var T>): void
```

```bestie
import bestie.lib.allocators.heap        // the program's allocator (§4a.3)

val p   = heap.create(42) ?: panic("out of memory")                  // ptr<int>
val buf = heap.createSlice(4096, fill: 0 as byte) ?: panic("out of memory")
buf[0] = 0x7F
heap.destroySlice(buf)
heap.destroy(p)
```

The same four methods exist on any other `GlobalAllocator`, so code written against one allocator moves to another by changing the receiver.

| C | Bestie |
|---|---|
| `(int*)malloc(sizeof(int))` | `a.create(0)` — `ptr<int> ?` |
| `(T*)malloc(n * sizeof(T))` | `a.createSlice(n, fill: x)` — `slice<var T> ?` |
| `free(p)` | `a.destroy(p)` · `a.destroySlice(s)` |

Rules:

* **The type supplies size and alignment.** There is no cast and no `sizeOf` at the call: `create` calls `alloc(sizeOf(T), alignOf(T))`, `createSlice` calls `alloc(n * strideOf(T), alignOf(T))`.
* **Memory is always initialized**, as every array element is (`core/types.md` §5.2). There is no uninitialized-allocation method; code that needs one, such as an allocator wrapping another, calls `alloc` directly.
* **Deallocation is sized without a header.** `destroy` frees `sizeOf(T)` bytes; `destroySlice` frees `s.length * strideOf(T)` bytes, because a slice carries its length (`core/memory-layout.md` §10).
* **Exhaustion is absent**, as in `alloc` and `FixedBuffer.alloc`. The caller decides what running out means — `?: panic(...)`, a fallback, or an error.
* `T` must be copyable (`core/memory.md` §6.1). This is raw memory for values; an object with an owner and a `deinit` is `Type.new()`. `destroy` therefore runs no cleanup.
* `createSlice` panics on negative `n`. `n == 0` gives an empty slice without allocating; `destroySlice` of an empty slice does nothing.
* `destroy` and `destroySlice` must receive memory from the same allocator, unchanged. That is the programmer's to uphold; `Debug` (§4) reports violations.

### 4a.2 `Aligned<T, const A: int>`

A `value class` holding one `T` with alignment `A`, a power of two from `1` to `65536`. Its size is `sizeOf(T)` rounded up to `A`.

```bestie
val table: Aligned<array<uint64>[512], 4096> = …
table.val[0] = entry
```

It exists for hardware that requires alignment — page tables, DMA descriptors, interrupt vector tables — and is the alignment counterpart of `Isolated<T>` (`concurrency.md` §5.2): the cost is visible in the type, never added by default, and there is no `@align` annotation (`core/memory-layout.md` §14).

### 4a.3 `Heap` and `heap` — The Program's Allocator

`heap` is the allocator every Bestie program already has: the one `Type.new()`, the collections, and `str` concatenation allocate from. It gives code a name for it, so raw memory comes from the same place as everything else.

```bestie
value class Heap impl GlobalAllocator     // no fields: sizeOf(Heap) == 0
val heap = Heap.new()
```

```bestie
import bestie.lib.allocators.heap

val node = heap.create(Node.new(value: 1)) ?: panic("out of memory")   // Node is a value class
```

Rules:

* **`heap` forwards to the registered allocator.** With a `@globalAllocator` binding (`core/freestanding.md` §3.4), `heap.alloc` and `heap.free` call it; without one, on a hosted target, they call the default allocator. The program has exactly one registration, known at compile time, so each call is a direct call — no indirection, no function pointer.
* **`Heap` is zero-sized.** It has no state of its own, so `heap` costs nothing to copy or pass. A generic function that takes an allocator — `fun <A: GlobalAllocator> build(a: A)` — accepts `heap` like any other.
* **Freestanding without an allocator.** Calling `heap` on a freestanding target with no registered allocator is the same compile-time error as any other heap allocation (`core/freestanding.md` §3.4).
* **`heap` cannot be registered.** `@globalAllocator` on a binding of type `Heap` is a compile-time error: it would forward to itself.
* **Naming.** `heap` is camelCase like every module-level `val`, and `Heap` is PascalCase like every library type (`core/lang.md` §3.1.3a). It is a `val` because the program's allocator is fixed at compile time. A local binding named `heap` shadows it under the ordinary rules (`core/lang.md` §4.8.3). The priority-queue collection is `PriorityQueue<T>` (`collections.md`), so the word has one meaning in Bestie: memory.

---

## 5. Relationship to Other Layers

* `bestie.lib.allocators` provides the program's allocator (`heap`), strategy-level allocators (`Arena`, `FixedBuffer`, `Debug`), and typed allocation on all of them
* `bestie.api.memory` provides platform and hardware memory APIs (MMIO, regions, volatile operations)
* Core language remains unchanged: ownership and explicit unsafe boundaries still define correctness

---

## Summary

The allocators package provides:

* The program's allocator (`heap`)
* Typed allocation — `create`, `destroy`, `createSlice`, `destroySlice` — on every `GlobalAllocator`
* Region allocation (`Arena`)
* Fixed-capacity allocation (`FixedBuffer`)
* Allocation diagnostics (`Debug`)

These allocators keep memory behavior explicit and deterministic without expanding core language complexity.
