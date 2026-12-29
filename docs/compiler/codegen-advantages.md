# Where Bestie Beats C — Code Generation and Memory

This document lists the ways the Bestie compiler can produce **faster code and smaller data than a C compiler**, and the language rule that makes each one legal. It is the companion to `compiler-architecture.md` §5 (how the optimizer is organised), `backend.md` (how machine code is made), and `spec/core/memory-layout.md` (what layout the language guarantees).

It answers a fair question: decades after C and C++, why would a new language be faster? Not by out-optimizing an expert writing careful C — nothing does that reliably. Bestie wins because its **default code is already the code that expert would write**, and because its rules give the compiler facts a C compiler is never allowed to assume.

---

## 1. The Principle

A C compiler must assume the worst: any two pointers of compatible types may overlap, any function may be called from anywhere with the C calling convention, and the programmer may depend on the declared order of every field. Each of those assumptions blocks an optimization.

Bestie's rules remove those assumptions for every function and type that does not cross a foreign boundary:

| C must assume | Bestie knows, because | Spec |
| ------------- | --------------------- | ---- |
| A write may change anything a pointer can reach | `val` fields never change, exclusive slices do not overlap, and the compiler sees every place that takes the address of a field | `spec/core/memory.md` §8, `spec/core/types.md` §6 |
| Any function may be called by foreign code | Only `export` functions are visible outside the program; every Bestie program is closed at link time | `spec/api/foreign.md` §4.3, `spec/core/memory-layout.md` §7.1 |
| Field order is the declared order | Layout is the compiler's choice, except under `@repr(C)` | `spec/core/memory-layout.md` §4, §13 |
| Any bit pattern may be a valid value | Ranges, enums, `bool`, `char`, and references have unused patterns | `spec/core/memory-layout.md` §11 |
| An allocation may outlive the function | Ownership says where each object is freed | `spec/core/memory.md` §12 |

**`foreign` code is the line.** Everything below applies to code the compiler can see in full. A `foreign` function, an `export` function, and a `@repr(C)` type follow C's rules, because C code may be on the other side.

---

## 2. Faster Code

### 2.1 What a Write Cannot Change

A loop is fast when the values it needs stay in registers. A compiler may keep a value there only if it knows that no write in between changes it in memory. This is where most of C's lost speed goes, and Bestie has five sources of such knowledge. None of them needs anything written in the source.

| Fact | Why it holds |
| ---- | ------------ |
| **A `val` field never changes** after `init`, through whatever pointer the object is reached | No path can write it (`memory.md` §10.1.3), and removing `const` to do so is undefined behavior (§8.8 there) |
| **`const` data, `immutable` objects, and `val` parameters** never change | `immutability.md`, `memory.md` §6.1 |
| **A `slice<var T>` overlaps nothing** that is used while it is alive | Checked by the compiler (`types.md` §6) |
| **A field whose address is never taken** changes only through its own name, or when a whole value of its type is replaced | See below |
| **An object that this function created and has not shared** changes only through its own name | See below |

**Two objects never overlap.** Two names or pointers for objects of one class are either the same object or have no byte in common. So a write to `a.val.x` never changes `b.val.y`.

**Owning an object is not by itself such a fact.** `val own u = User.new()` has one owner, but `u.address()` gives a pointer that can change it, and that is ordinary, correct code. The compiler therefore asks what happened to the address:

* **Shared or not.** After `f(u.address())`, the object may be changed during the call. Whether it can still be changed afterwards depends on whether `f` *kept* the pointer. The compiler records that for every function (§2.2). An `own` parameter may have been shared by an earlier owner, so this fact starts only where an object is created.
* **Fields whose address is taken.** The compiler sees every `x.f.address()`, every `offsetOf(T, f)`, every `cast` of a pointer to the whole object, and every pointer to it that is passed to C. When there is none for a field, no `ptr<int>` in the program can point at it. A field that is not `public` is settled when its module is compiled, and a `public` one in the final step (`compiler-architecture.md` §5.2).

**Calls and synchronization count as writes.** After a call, everything shared may have changed, except what the record of the called function rules out. The same holds after an atomic operation or a lock, so a value that a lock protects is read again once the lock is held.

The fact about fields is what makes loops over collections fast:

```bestie
fun scale(xs: ptr<List<float32>>, k: float32) {
    for (i in 0..xs.val.size()) { xs.val[i] *= k }
}
```

`List` never gives away the address of its private count and buffer fields. The write to an element can therefore not change them. Both stay in registers, the bounds check leaves the loop (§2.7), and the loop can use vector instructions. A C compiler can do the same here only because a `float` and a `size_t` are different types. For a list of `size_t`, it has to read the count again after every write. For Bestie, the type makes no difference.

`ptr<T>` to a primitive carries no fact of its own: two `ptr<int>` may point at the same place, as in C. A type never proves anything either: memory may be read through another type with `cast`, which C forbids.

**Status:** compiler obligation for 1.0.

### 2.2 What the Compiler Records About a Function

When a function has been compiled, the following is kept with it and used at every call, also from other modules (`compiler-architecture.md` §5.2):

* For each pointer parameter: is it **kept** after the call, and is it **written** through?
* Does the function return a **new object** that it created (`memory.md` §12.2)?
* Which arguments a returned view depends on (`types.md` §6), and the inferred error set (`exceptions.md` §3.5)
* The body, if it is small or generic

In a group of functions that call each other in a circle, the ones not compiled yet count as keeping and writing everything. A call through `fn`, or to a `foreign fun`, counts the same way. A `virtual` call takes the worst of its implementations when all of them are known.

A programmer writes none of this. It is computed once per function, from facts about the functions it calls, so its cost grows with the size of the program and not faster.

**Status:** compiler obligation for 1.0.

### 2.3 A Private Calling Convention

C's calling convention is fixed by the platform. On x86-64 Linux, a `struct` of three words travels through memory, as an argument and as a result. Code that is called only from Bestie uses Bestie's convention:

| | Bestie | C on x86-64 Linux |
| - | ------ | ----------------- |
| Argument of up to four words | Each word in an integer register | Memory above two words |
| Argument of up to four floats of one type | Each in a vector register | Memory above 16 bytes |
| `simd<T>[N]` of up to four vector registers | In vector registers | Depends on the vector type and the compiler flags |
| `str`, `slice<T>` | Two registers | Two, when passed as a `struct` |
| Result of up to four words, or up to four floats | In registers | Memory above 16 bytes |
| Result with an error or a flag | Value and error in registers, side by side (`exceptions.md` §3.6) | Usually an out-parameter, in memory |

* Arguments use the same registers, in the same order, as the platform's C convention, so a call to C needs no shuffling. When too few registers are left for a value, all of it goes to the stack.
* **An `fn` value is the plain address of the function.** `fn` uses the same convention, so there is no adapter (`fp.md` §6.8). Only a conversion to `foreign fn` needs one, and only for a function that is not `export(c)`.
* **A function that can build its result where the caller wants it** (`memory.md` §12.2) has a second form that takes the address. It is compiled only when a caller uses it. The plain form, which returns an object on the heap, is the one that `fn` values and `virtual` calls use.
* **When every caller is known**, a function may be fitted to them: parameters that nobody uses are removed, a constant that every caller passes becomes part of the function, and fewer registers are saved. It is known for functions that are not visible outside their module, and for all others in the final step. A function whose address is taken keeps the standard convention.

**Status:** the convention is a compiler obligation for 1.0. Fitting a function to its callers is optional.

### 2.4 Devirtualization by Construction

C++ virtual calls stay indirect unless the optimizer proves the dynamic type. In Bestie:

* Dispatch is static by default; `virtual` is opt-in (`spec/core/oop.md` §2.3).
* The whole hierarchy is known at link time. A `virtual` method with one implementation becomes a direct call; a small set of implementations becomes a compare-and-branch or a jump table.
* A hierarchy that stays in its module, or is `sealed`, is known earlier: when the module is compiled. It switches on a compact tag (`memory-layout.md` §8).
* `x is T` is one comparison of the type word or tag with a constant range. Nothing else is read from memory.

**Status:** compiler obligation.

### 2.5 No Unwinding

C++ pays for exceptions even when none is thrown: unwind tables in the binary, and lost optimizations around every call that might throw. Bestie has no exceptions. Errors are values in registers, panics never unwind, and no unwind tables are emitted in any build mode (`freestanding.md` §10.4). This is an advantage over C++, not over C.

**Status:** language guarantee.

### 2.6 Work Done at Compile Time

Several features that cost run time in other languages cost none in Bestie:

| Feature | Elsewhere | Bestie |
| ------- | --------- | ------ |
| Serialization, row mapping | Runtime reflection or generated tables | Compile-time loops unrolled into direct field access (`spec/core/metaprogramming.md` §2) |
| Regular expressions | Compiled at startup, cached | A `const` regex is a finished DFA in `.rodata` (`spec/lib/regex.md` §2.1) |
| Range checks on newtypes | Checked on every use | Checked once at construction (`spec/core/lang.md` §6.2) |
| Platform selection | Runtime flags or preprocessor | `when` erases the losing branch (`spec/core/lang.md` §25) |
| Generic code | Boxing or dynamic dispatch | Monomorphized, with array lengths as constants (`spec/core/lang.md` §7.2) |

**Status:** language guarantees.

### 2.7 Bounds Checks That Disappear

**This is a cost that C does not have.** Every index in Bestie is checked, in every build mode, unless the compiler proves that it is in range. The aim is that a check costs nothing where speed matters, so that safety is not a reason to choose C.

1. **Proved away.** Array lengths are in the type, `for (i in 0..xs.length)` has a known range, range-constrained integers carry their bounds, and a constant index is checked at compile time.
2. **Taken out of the loop.** Where the range is not known, the loop is split in two:

```text
for (i in 0..n) { total += xs[i] }

becomes:   safe = min(n, xs.length)
           for (i in 0..safe) { total += xs[i] }     no checks: can use vector instructions
           for (i in safe..n) { total += xs[i] }     checked: panics at the first index out of range
```

The second loop normally runs zero times. The program behaves exactly as written, down to what it did before a panic, and the check costs one comparison for the whole loop. This works for every index that moves by a fixed step, on a collection whose length does not change in the loop (§2.1).

3. **Combined.** Checks on `xs[i]`, `xs[i + 1]`, and `xs[i + 2]` in a straight line become one check of the largest index, when nothing the program could observe lies between them.

What remains is a comparison and a jump that is never taken, to code placed out of the way.

**Proposal — `@checkFree`.** A function annotation, borrowed from Goose, that makes it a compile-time error for any bounds check to remain in the function after optimization. It turns "I hope the checks were removed" into a guarantee on hot paths, and the error names the index the compiler could not prove. It would join the closed list in `spec/core/annotations.md`.

**Status:** 1 to 3 are compiler obligations; `@checkFree` is proposed (`vision.md` §3.2, P7).

### 2.8 One Copy of the Same Machine Code

Monomorphization makes a separate function for each type, and that can fill a binary, and the instruction cache, with copies. `List<own User>` and `List<own Order>` both store one pointer for each element, so most of their methods are the same instructions.

* **Generic functions are compiled once for each different result**, not once for each type. Two instances whose types have the same size, alignment, and operations share one copy. The compiler finds this before it generates code, so it saves compile time too.
* The final step merges any other functions with identical machine code.
* `==` on two `fn` values stays correct: a merged function whose address is taken keeps an address of its own, which is a single jump to the shared code.

**Status:** compiler obligation.

---

## 3. Less Memory

### 3.1 Already Guaranteed

These are in `spec/core/memory-layout.md` and are compiler obligations today:

| Technique | Saves | Spec |
| --------- | ----- | ---- |
| Field reordering to remove padding | The padding that C leaves between fields in declaration order | §4 |
| Tail padding of embedded values is used | The rest of the padding | §5 |
| No object header; a type word of 4 bytes, or a tag of 1–2, only where the type is needed at run time | 4–7 bytes per object versus C++ with a vtable; more versus Java and C# | §2, §7, §8 |
| No allocator header — sized deallocation | 8–16 bytes per heap allocation versus a common `malloc` | §10 |
| Niches for `T ?` and enum tags | The tag byte, and its padding, on every optional reference, view, `bool`, `enum`, or range-constrained field | §11 |
| Narrow storage for range-constrained integers | `int in 0..=200` is 1 byte, not 8 | §4.3 |
| Inline value types and arrays | No pointer and no separate allocation per embedded value | §5 |

### 3.2 Tagged Pointers — Tags in Alignment Bits

A heap object is aligned to at least 8 bytes on 64-bit targets (`memory-layout.md` §10), so the low 3 bits of every `own T` of a class are always zero. Those bits are niches (`memory-layout.md` §11.1). An `enum` whose variants own objects can store its tag there:

```bestie
enum Expr {
    Num(own NumNode),
    Add(own AddNode),
    Mul(own MulNode),
    Var(own VarNode),
}
```

`Expr` is **one word**, not a word plus a tag padded to two. Compilers, interpreters, and every tree-shaped data structure benefit: an AST, a JSON document, a scene graph. Once the variant is known, its tag is a constant, so it is subtracted in the address of the load and costs no instruction.

Up to eight variants fit on 64-bit targets, and four on 32-bit ones. The niche choice is invisible to programs (`memory-layout.md` §11.3), so this changes no semantics. It never applies to `ptr<T>`, whose low bits the programmer may use, to `ref T`, which may point inside another object, or to `@repr(C)` types.

**Status:** compiler obligation.

### 3.3 Objects Without an Allocation

In Java, an object that has a list, a map, and an address is four objects or more, and each step from one to another can miss the cache. C++ and Rust put such parts inside the object. Bestie does the same without asking for a second kind of field:

| Where the object goes | When | Spec |
| --------------------- | ---- | ---- |
| Inside its owner | The owner creates it for a `val own` field and keeps it | `memory-layout.md` §5.1 |
| On the stack | One function creates and frees it | `memory.md` §12.1 |
| Where the caller wants it | A function returns an object it created | `memory.md` §12.2 |

C cannot do this for a `malloc` in general, because it does not know who frees it and when. In Bestie, ownership answers both questions, so the rules are simple enough to be part of the language: a programmer can tell from the source which objects cost an allocation. They only ever remove a cost, which keeps to `vision.md` Rule 3: the cost written in the source is an upper bound.

**Status:** language guarantee.

### 3.4 Compressed References

A 64-bit pointer is often twice what is needed. Java (compressed oops), V8 (pointer compression), and Goose (relative references) use 32-bit offsets inside a bounded region instead, which halves the size of pointer-heavy structures and makes them position-independent — they can be written to a file or placed in shared memory and used as they are.

**Proposal.** A reference type relative to an arena or region, `rel<T>` with a 32-bit (or narrower) offset, checked against the region's size. It would serve the arena-per-request pattern (`vision.md` P2), shared memory (`spec/api/ipc.md`), and zero-copy serialization (`vision.md` E5). Because it is a distinct type, its cost and its region are visible at the declaration (`vision.md` Rule 3).

**Status:** proposed (`vision.md` §3.2, P8). Needs a spec of its own.

### 3.5 Struct-of-Arrays Collections

A `List<Particle>` stores whole particles one after another. A loop that reads only `position` still pulls every other field into the cache. A struct-of-arrays layout stores each field in its own array, so that loop reads only positions.

**Proposal.** A `List<T>.soa` representation variation (`spec/lib/collections.md` §3) that stores each field of `T` separately. It is a variation, so it changes cost and not API: `ps[i].position` still works. It is built with compile-time reflection (`metaprogramming.md` §2), so it is library code, not compiler magic.

**Status:** proposed (`vision.md` §3.2, P9).

### 3.6 What Is Left to the Programmer

**Rarely used fields** are not moved out of an object automatically, even with profile data. The layout of a type would then depend on a recording, an extra pointer would appear that nobody wrote, and code that is compiled separately could disagree about it. Put such fields in a class of their own and hold it in an `own T ?` field.

---

## 4. What Not to Expect

* **Bestie will not beat expert, hand-tuned C on that C's own terms.** The gain is that ordinary Bestie code gets the optimizations an expert would apply by hand, without writing them.
* **Not every loop becomes vector code by itself.** The compiler uses vector instructions where it can prove the result is the same, and a sum of floats is not such a case (`backend.md` §5.2). Such a loop is written with `simd<T>[N]` (`spec/core/types.md` §5a), once for all CPUs, where C needs a version for each.
* **Benchmarks must be honest.** When the project publishes performance numbers, it compares against both idiomatic and hand-optimized C and C++, and says which is which (`backend.md` §8).
* **Foreign code keeps C's costs.** At every `foreign` boundary the C ABI, C layout, and C aliasing rules apply in full.

---

## 5. Summary

| Advantage | Kind | Status |
| --------- | ---- | ------ |
| Fields and objects that a write cannot change (§2.1) | Speed | 1.0 obligation |
| Facts recorded with each function (§2.2) | Speed | 1.0 obligation |
| Bestie's own calling convention (§2.3) | Speed | 1.0 obligation; fitting to callers is optional |
| Devirtualization in a closed world (§2.4) | Speed | Obligation |
| No unwind tables (§2.5) | Speed, size | Guarantee |
| Compile-time reflection, `const` regex, `when` (§2.6) | Speed | Guarantee |
| Bounds checks proved away or out of the loop (§2.7) | Removes a cost C does not have | Obligation; `@checkFree` is a proposal |
| One copy of the same machine code (§2.8) | Size, speed, compile time | Obligation |
| Field reordering, no headers, sized free, niches (§3.1) | Memory | Guarantee |
| Tags in alignment bits (§3.2) | Memory | Obligation |
| Objects inside their owner or on the stack (§3.3) | Memory, speed | Guarantee |
| Compressed `rel<T>` references (§3.4) | Memory | Proposal |
| `List<T>.soa` (§3.5) | Memory, speed | Proposal |
