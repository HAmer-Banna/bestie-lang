# `bestie` — Developer Tools

This document defines the **developer tools** that ship with the Bestie toolchain: the compiler command, the formatter, the documentation generator, the debugger, the memory inspector, the language server, and the two commands that show or write source.

Creating, building, running, testing, and publishing a project are in `package-manager.md`, and how tests run is in `lib/test.md` §5.

| Command | Does | Section |
| ------- | ---- | ------- |
| `bestiec` | Compiles | §2 |
| `bestie fmt` | Formats source | §3 |
| `bestie doc` | Writes API documentation | §4 |
| `bestie dbg` | Debugs a program | §5 |
| `bestie heap` | Shows what a program allocates | §6 |
| `bestie lsp` | Serves editors | §7 |
| `bestie expand` | Prints what processors generated | §8 |
| `bestie bind` | Writes `foreign` declarations from C headers | §9 |

---

## 1. Principles

1. **You start a tool; nothing else does.** The compiler and `bestie build` never run one.
2. **A tool never changes what a program means.** A program compiles to the same result whether or not a tool was used on it.
3. **One front end.** Every tool that reads source uses the compiler's own parser and type checker. The editor, the formatter, and the build therefore never disagree about what is correct.
4. **Few options.** A tool does its job one way, so every Bestie project looks and works the same.
5. **Tools are not imported.** There is no tool API inside a `.bst` file, and no tool leaves anything in the program.

Every tool ends with exit code `0` when all is well, `1` when it found a problem, and `2` when it was called wrongly.

---

## 2. The Compiler — `bestiec`

`bestiec` compiles, and does nothing else: no tests, no formatting, no dependencies, no tasks. Most people never call it, because `bestie build` does. It is a separate command so that another build system can use it.

```text
bestiec hello.bst -o hello                                     one file
bestiec hello.bst -o hello --mode release --triple arm64-linux
bestiec --module app=src/app/module.toml \
        --module acme/web:web=deps/web/src/web/module.toml \
        --entry app -o server                                  modules
```

| Option | Meaning |
| ------ | ------- |
| `-o <path>` | Where to write the artifact |
| `--mode debug` · `release` · `safe` | The build mode (`core/lang.md` §22.2). The default is `debug` |
| `--triple <triple>` | The platform to compile for. The default is the host |
| `--cpu <name>` | The oldest CPU the program must run on (`package-manager.md` §4.2) |
| `--module <name>=<descriptor>` | A module and its descriptor. The name is the one that other modules write in `depends` (`core/modules-and-packaging.md` §8.1) |
| `--entry <module>` | The module that contains `main` |

Every module must be given. `bestiec` never searches for one. The other settings of a target and a profile (`package-manager.md` §4.2, §4.7) are options with the same names, such as `--linker-script`; `bestiec --help` lists them.

---

## 3. The Formatter — `bestie fmt`

There is one format for all Bestie code. It has no settings, so no project spends time on them.

```text
bestie fmt                 every .bst file of the project
bestie fmt src/orders      one directory or file
bestie fmt --check         change nothing; list the files that are not formatted
```

* It changes **layout only**: spaces, line breaks, and indentation, and it removes a `;` at the end of a line (`core/lang.md`). It never adds or removes parentheses, never reorders declarations, and never changes a comment's text.
* Formatting a file twice gives the same result as formatting it once.
* A file with a syntax error is reported and left as it is.
* `--check` is for CI. It exits with `1` if any file would change.

---

## 4. Documentation — `bestie doc`

`bestie doc` writes the documentation of a project's exported API from its declarations and its documentation comments, `///` and `/** */` (`core/lang.md` §3.1.2).

```text
bestie doc                       HTML, in out/doc/
bestie doc --format markdown
bestie doc --internal            also internal declarations, for the people who work on the project
```

* **Each entry shows the full declaration.** `own`, `ptr<const T>`, the error set, and an inferred result type are part of what a caller must know.
* `@since` and `@deprecated` are shown with the entry (`core/annotations.md`).
* Comments are Markdown. A name in square brackets, such as `[OrderService]`, links to that declaration. A link to something that does not exist is a warning.
* An exported declaration without a comment is listed with its signature. It is not an error.

---

## 5. The Debugger — `bestie dbg`

### 5.1 Debug Information

The compiler writes debug information in the platform's own format: **DWARF** on Linux, macOS, and freestanding targets, and **PDB** on Windows. How much is written is the profile's `debug-info` (`package-manager.md` §4.7).

So the debuggers that people already use, such as GDB, LLDB, Visual Studio, and a board's own debugger, work with a Bestie program. A stack that goes through both Bestie and C is shown whole. Debug information never affects the generated code.

### 5.2 `bestie dbg`

```text
bestie dbg [<target>] [-- args]      build with the debug profile, start, and stop at main
bestie dbg --attach <pid>            a program that is already running
bestie dbg --core <file>             a crash dump
```

It offers breakpoints, stepping, the stack, and variables, as every debugger does, and adds what a general debugger does not know about Bestie:

* **Values as you wrote them.** A `List<T>` shows its elements, a `T ?` shows its value or `absent`, an `enum` shows its variant, and an error shows its name.
* **The class behind a base class.** Where a variable is declared as `Shape`, the debugger shows the fields of the `Circle` it points at.
* **Ownership.** A variable whose value was moved or freed is shown as such, not with the bytes that are left.
* **Fibers** are listed beside threads, each with its own stack.
* **A panic stops the program** at the line that caused it, before the process ends.
* **Generated code** can be stepped through like any other (§8).

`bestie dbg --dap` speaks the Debug Adapter Protocol, so an editor can use all of this.

---

## 6. The Memory Inspector — `bestie heap`

The compiler already reports an `own` value that is never freed (`core/memory.md`). What it cannot answer is how much memory a program uses and where, or whether memory taken by hand, through `ptr<T>` and `heap.create`, was given back.

```text
bestie heap [<target>] [-- args]
```

It builds the program with every allocation recorded, runs it, and prints a report when it ends:

```text
peak      48.2 MB   at 12.4 s
allocated 1.9 GB in 8,412,006 allocations

live at the peak
  31.0 MB  List<Order>      orders/store.bst:88
   9.5 MB  own str          orders/parse.bst:41

not freed
   4.0 KB  slice<byte>      net/frame.bst:120     heap.createSlice
```

* It records what goes through the program's allocator, the default one or one registered with `@globalAllocator`. It also reports a block that is freed twice or with the wrong size, as `Debug` does (`lib/allocators.md` §4).
* An object that the compiler placed inside its owner or on the stack (`core/memory.md` §12) is not an allocation, so it is not listed.
* An `Arena` appears as the blocks it takes. To look inside one, wrap it in `Debug`.
* The program runs more slowly and uses more memory while it is recorded. An ordinary build contains nothing of this.
* It is for hosted targets.

---

## 7. The Language Server — `bestie lsp`

`bestie lsp` gives editors what they need to work with Bestie. It speaks the **Language Server Protocol** over standard input and output, so every editor that supports the protocol supports Bestie. The editor starts it.

It offers errors and warnings while you type, completion, go to definition, find references, rename, formatting (§3), and documentation on hover. Because Bestie decides so much at compile time, it also shows what the source leaves out:

* the inferred type of a binding, and the inferred result type of a function
* where the compiler frees text that has no name (`core/types.md` §3)
* the declarations that a processor generated, with go to definition into them (§8)
* the replacement named by `@deprecated`, as a fix to apply

It uses the compiler's front end and its cache, generates no code, and keeps working in a file with errors, since a file being edited usually has some. It works in a project and in a single file.

The plugin for a particular editor is not part of the toolchain. It needs to do little more than start `bestie lsp`.

---

## 8. Generated Source — `bestie expand`

`bestie expand <file or declaration>` prints the source that processors generated for a file or a single declaration (`core/metaprogramming.md` §3.6). It writes no file.

```text
bestie expand src/app/users.bst
bestie expand UserController
```

`bestie build` also places the generated source under `out/`, where the debugger and the language server find it.

---

## 9. C Bindings — `bestie bind`

`bestie bind` reads a C header and writes the Bestie declarations for it, so that nobody has to translate a large header by hand:

```text
bestie bind /usr/include/zlib.h -o src/zlib/zlib.bst --only "deflate*" --only "inflate*"
bestie bind include/engine.h -o src/engine/engine.bst --include include --define USE_GPU=1
```

**You run it, read the result, and commit it.** It never runs during a build. The output is ordinary source that says what it does, and when the header changes, you run it again and see the difference in version control.

| C | Bestie |
| - | ------ |
| Function | `foreign fun`, with `...` for a variable number of arguments (`api/foreign.md` §4.1) |
| `struct` | `value class` with `@repr(C)` (`api/foreign.md` §5.2). One whose fields the header does not show is used only through a pointer |
| `enum` | `enum … as int32` (`api/foreign.md` §6). When its values are flags to combine, or two names share a value, constants instead |
| `union`, bit-fields | `union`, and `bitfield` with every position stated (`core/freestanding.md` §7) |
| `long`, `char`, and the other types whose size depends on the platform | `c.long`, `c.char`, … (`api/foreign.md` §5.4) |
| `const T*` | `ptr<const T>` |
| Pointer | `ptr<T> ?`, unless the header says that it is never `NULL` |
| Macro that is a number or text | `const` |

* **What it cannot translate is listed**, as a comment at the end of the file and in the command's output: macros that contain code, and inline functions. It never leaves one out silently, and never guesses.
* **It does not decide who frees what.** A header does not say, so the generated declarations own nothing (`api/foreign.md` §7). The wrapper class that does is yours to write.
* `--only <pattern>` limits the output to matching names and the types they need.
* It reads headers through the target's C compiler, so it needs one installed, and `--triple` chooses the platform.

---

## 10. Reserved — `bestie lint`

The name `bestie lint` is reserved. There is no linter yet, for a reason: a mistake that can be recognized with certainty is a compiler error or a compiler warning, where everybody sees it. A linter would hold only the checks that are sometimes wrong, and it will be added when experience with real Bestie code shows which of those are worth having.

---

## 11. What Is Not Included

| Not included | Why |
| ------------ | --- |
| A REPL | Bestie compiles to native code. For a quick try, `bestie run try.bst` runs a single file with no project |
| Editor plugins | They belong to the editors. `bestie lsp` and `bestie dbg --dap` give them what they need |
| Generators that run during a build | Processors generate from Bestie declarations inside the compiler; anything else is a task that you run (`package-manager.md` §4.8) |
| Commands for frameworks | A framework is a project like any other and can have an executable target of its own |

---

## 12. Stability

Tools evolve faster than the language and are not covered by its guarantees (`platform.md`). Two things are kept stable, because scripts and other build systems rely on them: exit codes, and the options of `bestiec`. When the format of `bestie fmt` changes, that happens only with a new minor version of the toolchain, so an update of the patch version never reformats a project.
