# Bestie Lib — Allocators Package

This document defines the **allocators package** of the Bestie library, `lib`.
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
* Each allocator **owns its backing memory** via a raw `ptr<byte>` that its `deinit` frees
* `value class` is copy-by-value and cannot contain `own` fields — neither property is compatible with a mutable memory region

Field ownership inside allocators uses raw `ptr<byte>` for the backing buffer. `ptr<T>` carries no ownership qualifier — the allocator itself is the owner, and its `deinit` gives the memory back when the allocator is freed (`core/memory.md` §7.5). All other internal fields (capacity, used bytes) are plain integer primitives with no qualifier.

---

## 2. Arena

`Arena` is a **`class`** that provides region-based allocation.

It allows fast allocation and bulk deallocation with well-defined lifetime semantics.

### Construction

```bestie
val own arena = Arena.new(1, MB)
defer arena.free()                 // gives back everything that was allocated in it
```

* `size: int` — numeric size of one block
* `unit: SizeUnit` — enum (`KB`, `MB`, `GB`)

### Allocation

`Arena` implements `GlobalAllocator` (§4a.1), so it has the same typed methods as `heap`:

```bestie
val n   = arena.create(42) ?: panic("out of memory")                          // ptr<int>
val tmp = arena.createSlice(xs.size(), fill: 0) ?: panic("out of memory")     // slice<var int>
tmp.copyFrom(xs[..])                                                          // xs: List<int>
```

* An allocation moves a cursor forward, past the padding that the type's alignment needs. That is a few instructions.
* When a block is full, the arena takes another one of the same size from `heap`, or a larger one for a request that would not fit. Blocks are never moved, so addresses stay valid. The result is absent only when `heap` has no memory left.
* `free` on a single allocation does nothing, and so `destroy` and `destroySlice` do nothing either. The memory comes back all at once.

All allocations belong to the arena and share the same lifetime.

### Lifetime Control

```bestie
arena.reset()   // forget every allocation, and keep the blocks for the next round
arena.free()    // give the blocks back; the arena is gone
```

`reset()` at the end of a frame, a request, or a message is what an arena is for: the next round allocates from the same blocks, and `heap` is not touched again.

### Rules

* The arena is an ordinary `own` object. Forgetting to free it is a leak error, and using it after `free()` is a compile-time error.
* A `ptr<T>` or a slice from an arena must not be used after `reset()` or `free()`. For a pointer this is the programmer's to uphold, as for every `ptr<T>`.
* It holds copyable values (§4a.1.1). An object with an owner is made with `Type.new()`.
* An `Arena` is not thread-safe. Give each thread its own.

---

## 3. FixedBuffer

`FixedBuffer` is a **`class`** that allocates from a fixed-capacity contiguous region.

It is useful when memory limits must be strict and known in advance.

### Construction

```bestie
val own fixed = FixedBuffer.new(4, KB)
defer fixed.free()
```

### Allocation

`FixedBuffer` implements `GlobalAllocator` as well:

```bestie
val header = fixed.create(Header.new(version: 1)) ?: return      // ptr<Header>
val bytes  = fixed.alloc(size: 256, align: 64)                   // ptr<byte> ? — raw memory
```

Semantics:

* Success returns a present result, aligned as the type or the caller asks
* Capacity exhaustion returns absent. The padding for alignment counts toward the capacity
* No implicit heap fallback is allowed

### Lifetime Control

```bestie
fixed.reset()   // clears the allocation cursor
fixed.free()    // gives the region back
```

### Rules

* Capacity is fixed after creation. This is the difference from an `Arena`, which adds blocks
* Allocation order is deterministic
* No hidden reallocation or growth
* The other rules of an `Arena` (§2) hold here too

---

## 4. Debug

`Debug<A>` is a **`class`** that wraps another allocator and adds diagnostics.

It is intended for leak tracking, double-free detection, and usage reporting in development builds.

### Construction

```bestie
val own arena = Arena.new(1, MB)
defer arena.free()
val own debug = Debug.new(arena.address())     // Debug<Arena>: points at the arena, does not own it
defer debug.free()

val p = debug.create(42) ?: panic("out of memory")
```

### Diagnostics

```bestie
debug.report()
debug.assertNoLeaks()
```

### Rules

* `Debug<A>` implements `GlobalAllocator` and passes every call on to the allocator it wraps, which must live longer than it does
* Debug instrumentation must not hide ownership boundaries
* Debug wrapper must preserve the wrapped allocator's allocation semantics
* Debug features add visibility, not policy changes

---

## 4a. `GlobalAllocator` and `Aligned<T, A>`

### 4a.1 `GlobalAllocator`

The protocol of every allocator: the program's own (`core/freestanding.md` §3.4), `Heap`, `Arena`, `FixedBuffer`, and `Debug`:

```bestie
protocol GlobalAllocator {
    fun alloc(size: uint, align: uint): ptr<byte> ?
    fun free(p: ptr<byte>, size: uint, align: uint): void
}
```

* `alloc` returns absent when memory is exhausted; the compiler-generated allocation path turns that into a panic, or into an error for fallible allocation APIs.
* `Type.new()` asks for the size of the object and for its alignment, but at least 8 on a 64-bit target and 4 on a 32-bit one (`core/memory-layout.md` §10). `alloc` must respect it, because the compiler uses the low address bits.
* `free` always receives the size and alignment of the original allocation — deallocation is sized (`memory-layout.md` §10).
* A function that allocates for its caller takes the allocator as a parameter: `fun <A impl GlobalAllocator> build(a: A)`, called as `build(heap)` or `build(arena.address())`. As with collections (`utils.md` §2.3), `ptr<A>` implements the protocol whenever `A` does, so an arena is passed by address and never copied.
* One module-level `val` per program is registered with `@globalAllocator`. It must be safe to call from several threads, so an `Arena` or a `FixedBuffer` cannot be registered. On hosted targets it replaces the default allocator; on freestanding targets it is the only one.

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
* **Exhaustion is absent**, as in `alloc`. The caller decides what running out means — `?: panic(...)`, a fallback, or an error.
* `T` must be copyable (`core/memory.md` §6.1). This is raw memory for values; an object with an owner and a `deinit` is `Type.new()`. `destroy` therefore runs no cleanup.
* `createSlice` panics on negative `n`. `n == 0` gives an empty slice without allocating; `destroySlice` of an empty slice does nothing.
* `destroy` and `destroySlice` must receive memory from the same allocator, unchanged. That is the programmer's to uphold; `Debug` (§4) reports violations.

### 4a.2 `Aligned<T, const A: int>`

A `value class` holding one `T` with alignment `A`, a power of two from `1` to `65536`. Its size is `sizeOf(T)` rounded up to `A`.

```bestie
var table: Aligned<array<uint64>[512], 4096> = …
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
* **`Heap` is zero-sized.** It has no state of its own, so `heap` costs nothing to copy or pass. A generic function that takes an allocator — `fun <A impl GlobalAllocator> build(a: A)` — accepts `heap` like any other.
* **Freestanding without an allocator.** Calling `heap` on a freestanding target with no registered allocator is the same compile-time error as any other heap allocation (`core/freestanding.md` §3.4).
* **`heap` cannot be registered.** `@globalAllocator` on a binding of type `Heap` is a compile-time error: it would forward to itself.
* **Naming.** `heap` is camelCase like every module-level `val`, and `Heap` is PascalCase like every library type (`core/lang.md` §3.1.3a). It is a `val` because the program's allocator is fixed at compile time. A local binding named `heap` shadows it under the ordinary rules (`core/lang.md` §4.8.3). The priority-queue collection is `PriorityQueue<T>` (`collections.md`), so the word has one meaning in Bestie: memory.

### 4a.4 The Default Allocator

On hosted targets, a program that registers no allocator uses this one. It is made for many small objects, taken and given back by several threads. It is written in Bestie, ships with the toolchain, and is left out of a program that registers another.

**Sizes.** A request is rounded up to a size class: 8, 16, 32, 48, 64, 80, 96, 112, and 128 bytes, and from there four classes for each doubling, up to 32 KiB. Above 128 bytes, less than a fifth of a slot is unused. A block of 64 KiB, or a larger one for the larger classes, holds slots of one class only. The slots have no header.

**Taking and giving back.**

| Step | Cost |
| ---- | ---- |
| `new()` takes the first slot from this thread's list for the class | A few instructions, no lock |
| `free()` puts the slot on this thread's list for the class | A few instructions, no lock |
| The list is empty, or holds more than 64 KiB | Half a list is exchanged with the shared store, under a lock for that class |
| The shared store has no free slot | A new block from the operating system, which is asked for many at once |

* **The class is known when the program is compiled**, wherever the type is: `sizeOf(T)` is a constant. So `new()` and `free()` do not compute it, and in an optimized build the first two rows are written out in place, without a call.
* **`free()` is given the size** (`core/memory-layout.md` §10), so it does not look anything up in the block. That lookup, a likely cache miss, is what `free` in C has to do.
* **Freeing on another thread** is the same operation. The slot goes on the list of the thread that frees it, and the shared store brings it back to the threads that need it. When a thread ends, its lists go to the shared store.
* **The slot freed last is used first**, since it is likely still in the cache.

**Large requests** above 32 KiB get whole pages of 4 KiB, and those above 1 MiB come directly from the operating system.

**Memory goes back.** When all slots of a block are in the shared store, the block is free for any class. Free blocks that have not been used for about a second are returned to the operating system. This happens during later calls of the allocator. There is no background thread.

**Alignment.** A slot is aligned to 16 bytes, except in the 8-byte class. A request for more is rounded up to a class whose size is a power of two, and such slots are aligned to their size, up to 4 KiB. Anything above is a large request.

The numbers here describe the current allocator and may change with a toolchain. What a program can rely on is the protocol of §4a.1.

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
