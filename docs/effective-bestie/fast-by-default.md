# Fast by Default

Ordinary Bestie code is meant to be fast code. The compiler places objects, removes checks, and orders fields without being asked. What it cannot do is choose your data structures. This page says what costs something, and what to reach for, in the order in which it usually pays.

## Measure First

| Question | Tool |
| -------- | ---- |
| How long does this take? | `monotonic()` before and after, in a `release` build |
| Where does the memory go? | `bestie heap` lists each allocation site (`tools/tools.md` §6) |
| How large is this type? | `sizeOf(T)` and `strideOf(T)` |

Never judge speed by a `debug` build. It is not optimized, and it checks arithmetic for overflow.

## What Costs Something

| Expensive | Cheap or free |
| --------- | ------------- |
| Reading memory that is not in the cache | Reading the next element of an array |
| An allocation on the heap | An object inside its owner or on the stack |
| Copying text with `toStr()` | A view: `trim`, `split`, `xs[a..b]` |
| An indirect call in a hot loop | A direct call, a generic function |
| A lock that many threads want | Data that one thread owns |

Every item on the left is **visible in the source**. That is a rule of the language (`vision.md` Rule 3), so reading the code is a good first profiler.

## 1. Put Data Side by Side

This matters most. A list of value types is one block of memory, and the CPU loads the next elements before you ask. A list of objects is a block of pointers, and each one may be a trip to main memory:

```bestie
value class Particle {
    x: float32
    y: float32
    speed: float32
}

val own a = List<Particle>.new()          // one block, 12 bytes for each particle
val own b = List<own Body>.new()          // Body is a class: a pointer, and an object elsewhere
```

* Use a `value class` for small things that come in large numbers. Use a `class` where identity matters.
* **Do not order fields by hand.** The compiler does it, and `bool` and small numbers fill the gaps (`core/memory-layout.md` §4).
* **Use the smallest type that is right**, in types that you store by the million: `uint8` for an age, `float32` for a coordinate. In a local variable it makes no difference.
* **Move rarely used fields out.** If a loop reads two fields of twenty, put the others in a class of their own, in an `own Details ?` field.
* An optional pointer or object costs no extra space, so do not avoid `?` (`core/memory-layout.md` §11).

## 2. Allocate Less

**Many objects are already free.** A small object that you create and free in one function is on the stack, and one that a class creates for its own `val own` field lies inside it (`core/memory.md` §12). Two habits help the compiler:

* Write `val own`, not `var own`, unless you replace the object.
* Create a part where the owner is created: `val own items: List<Item> = List<Item>.new()`. A part that is passed in from outside is a separate allocation.

For the rest:

| Situation | Do |
| --------- | -- |
| You know how many elements will come | `List<int>.withCapacity(n)`, or `reserve(n)` before the loop |
| You need a list in every round of a loop | Create it once outside, and call `clear()` in each round. The buffer stays |
| Text is built in every round | One `StringBuilder`, with `view()` and `clear()` ([Text](text.md)) |
| A request needs many small temporary buffers | One `Arena`, with `reset()` at the end (`lib/allocators.md` §2) |
| The size is known at compile time | `array<T>[N]`: no heap at all |
| A table never changes | `const`: it is built by the compiler and lies in the program |

```bestie
fun countLongLines(path: Path): int ! (FsError | ReadError) {
    val own file = try open(path, OpenMode.Read)
    val own reader = TextReader.new(move file, Encoding.Utf8)
    defer reader.close()

    var n = 0
    try for (line in reader) {             // a view of the buffer: nothing allocated per line
        if (line.byteSize() > 80) { n += 1 }
    }
    return n
}
```

## 3. Keep Calls Direct

* A generic function is compiled for each type and calls directly. `fun <F impl fn(int) -> int> apply(f: F)` can be inlined, and a stored `Closure` cannot.
* A `virtual` call is right where behaviour really varies. In a hot loop, make the decision once, before the loop.
* A `sealed` hierarchy or an `enum` turns the call into a `switch`, which the compiler can see through.
* You rarely need `@inline`. The compiler inlines small functions by itself.

## 4. Write Loops the Compiler Can Improve

* **Take a `slice<T>`** and loop over it. `for (x in xs)` needs no bounds check, and one over an index normally needs a single check for the whole loop.
* **Do not switch the checks off** with pointer arithmetic. You give up safety for a comparison that has usually disappeared already.
* **Large integer loops** become vector code by themselves where the result stays the same. A sum of floats does not, because the order of the additions changes the result.

## 5. Use the CPU

When a measured loop is still too slow, compute on several elements at once:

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

`target.lanes` gives the width of the CPU that you build for, and `loadPart` takes care of the last elements (`core/types.md` §5a).

Two settings in the manifest help the whole program without changing a line (`tools/package-manager.md`):

* **`cpu = "x86-64-v3"`** allows newer instructions. The program then no longer starts on older machines.
* **`recording = "perf/server.rec"`** shows the compiler which functions matter. Record a typical run with `bestie run --release --record`, and commit the file.

## 6. Use More Cores

`WorkerPool` splits a computation, and `parallelFor` a loop (`lib/concurrency.md` §9, and [Concurrency](concurrency.md)). Do this last. A loop that waits for memory on one core also waits on eight.

* Give each worker enough to do: thousands of elements, not ten.
* Let each one add up its own total, and combine the totals at the end. A counter that all of them write is slower than one thread.

## What You Can Stop Worrying About

* Passing a large `value class` to a function: the compiler passes its address when that is cheaper (`core/memory.md` §6.1).
* Returning an object or a large value: it is built where the caller wants it.
* `try`: one comparison when all goes well.
* `defer`: no cost at run time.
* Interpolation: numbers are written straight into the result.

## In Short

1. Measure a `release` build.
2. Put data side by side.
3. Reuse buffers.
4. Then think about `simd`, and after that about cores.
