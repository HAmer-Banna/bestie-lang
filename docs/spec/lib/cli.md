# bestie.lib.cli — Command-Line Arguments

This document defines **`bestie.lib.cli`**, which turns a process's `argv` into **typed, validated values** and generates help text from the same declaration. It does nothing else.

---

## 1. Scope and Non-Goals

### 1.1 What This Library Provides

* Declarative argument specification — flags, options, and positionals
* Subcommands, each with its own arguments
* Values that are checked while parsing: numbers, choices, repeated options
* Generated help text from the specification
* Errors that name the wrong argument

### 1.2 What This Library Does *Not* Provide

* **Console I/O.** `print`, `println`, `input` belong to `bestie.api.io`.
* **Process exit.** `exit(code)` belongs to `bestie.api.os`.
* Interactive prompting, TUI, colors, or progress bars
* Configuration files or environment-variable merging
* Shell completion generation
* A command dispatch framework — parsing produces values; what you do with them is your program

**Why this is lib.** It reads a `slice<str>` and builds text. It never talks to the operating system, so it belongs with the helpers and not with `bestie.api` (`platform.md`).

---

## 2. Design Principles

1. **Specification and result are different types.** What arguments *may* appear is not the same thing as what *did*.
2. **Declare once.** Parsing and help come from the same specification, so they cannot disagree.
3. **Check once.** `parse` checks everything, numbers included. After it has succeeded, reading a value cannot fail.
4. **No I/O and no exit.** The library returns values and text. Your program prints and ends.

---

## 3. Namespacing

```text
bestie.lib.cli
```

---

## 4. A Complete Program

```bestie
import bestie.lib.cli.*
import bestie.api.io.println
import bestie.api.os.exit

const SPEC = Command.new(
    name: "fmt",
    help: "Format Bestie source files",
    args: {
        Arg.flag("verbose", short: 'v', help: "Print each file as it is processed"),
        Arg.option("out", short: 'o', value: "DIR", help: "Where to write", default: "."),
        Arg.option("width", value: "N", type: ArgType.Int, help: "Longest line", default: "100"),
        Arg.positional("file", many: true, required: true, help: "The files to format")
    }
)

fun main(args: slice<str>) {
    val own parsed = parse(args[1..], SPEC.address()) catch |e| {
        println(explain(args[1..], SPEC.address()))
        exit(if (e == CliError.HelpRequested) 0 else 2)
    }
    defer parsed.freeDeep()

    val out   = parsed.getText("out")
    val width = parsed.getInt("width")

    for (file in parsed.values("file")) {
        if (parsed.flag("verbose")) { println("formatting ${file}") }
        format(file, out, width)
    }
}
```

`args[1..]` skips the program name, which this library never treats specially — `argv[0]` is the caller's to interpret.

---

## 5. Specification

```bestie
enum ArgKind {
    Flag,          // --verbose        present or absent, no value
    Option,        // --out DIR        takes one value each time it is written
    Positional     // FILE             consumed by position
}

enum ArgType { Text, Int, Real }

data class Arg {
    own name:    str
    kind:        ArgKind
    short:       char ?                          // absent when there is no single-letter form
    own help:    str
    own value:   str                             // how the help calls the value: DIR
    type:        ArgType
    own choices: List<own str>.immutable         // when not empty, no other value is accepted
    own default: str ?
    required:    bool
    many:        bool                            // may be written more than once

    @pure public init flag(own name: str, short: char ? = absent, own help: str = "", many: bool = false)
    @pure public init option(own name: str, …)      // every field but `kind`, each with a default
    @pure public init positional(own name: str, …)  // as `option`, without `short`
}

data class Command {
    own name:        str
    own help:        str
    own args:        List<own Arg>.immutable     = {}
    own subcommands: List<own Command>.immutable = {}
}
```

| Type | Kind | Why |
| ---- | ---- | --- |
| `Arg` · `Command` | `data class` | A declaration, fixed once written, so the whole tree can be one `const` |
| `ParsedArgs` | `class` | Owns the values of one specific parse |

**A specification is normally a `const`.** It is then built and checked by the compiler, and costs nothing at run time. These mistakes are compile-time errors for a `const`, and a panic in the constructor of `Command` otherwise:

* two arguments with the same name or the same short form
* a `default` that does not fit the `type` or the `choices`
* a `default` on an argument that is `required`
* a positional after one that is `many`, or a required one after an optional one

---

## 6. Parsing

```bestie
fun parse(argv: slice<str>, spec: ptr<const Command>): own ParsedArgs ! CliError
```

* Every element of `argv` is either used or an error. An unknown flag is `CliError.UnknownArgument`, never silently ignored.
* `--name=value`, `--name value`, `-n value`, and `-nvalue` are accepted for an option.
* Short flags bundle: `-abc` is `-a -b -c` when all three are flags.
* `--` ends the options; everything after it is positional, even if it begins with `-`.
* A number that begins with `-` is accepted as the value of an option whose type is a number.
* An option or a flag that is written twice without `many` is `CliError.Repeated`. No value is dropped without a word.
* When the specification has subcommands, the first positional is the name of one, and what follows it is parsed with **its** arguments. Arguments of the outer command stand before the name.

**Help is built in.** `--help` and `-h` exist for every command, unless the specification declares an argument with that name itself. When one of them is present, `parse` ends with `CliError.HelpRequested`, whatever else is missing or wrong, so `fmt --help` works although `file` is required. This is not a failure of the user, but it is an end without a `ParsedArgs`, and it takes the same way out. The library does not print and does not exit, so nothing happens that you did not write.

`parse` copies the values into the `ParsedArgs`, in one allocation, because an object cannot hold a view (`core/types.md` §6).

---

## 7. Results

```bestie
class ParsedArgs {
    fun flag(name: str): bool                 // was it written?
    fun count(name: str): int                 // how often: 3 for -vvv

    // for an argument that is required or has a default: there is always a value
    fun getText(name: str): str
    fun getInt(name: str): int64
    fun getReal(name: str): float64

    // for any other: absent when it was not written
    fun findText(name: str): str ?
    fun findInt(name: str): int64 ?
    fun findReal(name: str): float64 ?

    fun values(name: str): ArgValues          // all values of a `many` argument: a Sequence<str>

    fun subcommand(): ptr<const ParsedArgs> ? // the arguments of the subcommand
    fun command(): str                        // the name of the command that these belong to
}
```

* Reading a value does not fail, because `parse` has checked it.
* The text is a view of what the `ParsedArgs` holds.
* **Asking for something the specification does not declare is a bug in the program**, so it panics: a name that does not exist, `getInt` for a text argument, or `getText` for an argument that may be missing. The first run of that line shows it.

### 7.1 Subcommands

```bestie
val sub = parsed.subcommand() ?: return showUsage()

switch (sub.val.command()) {
    case "add"    => add(sub.val.getText("path"))
    case "remove" => remove(sub.val.getText("path"), sub.val.flag("force"))
    case _        => panic("a subcommand without a case")
}
```

A command that has subcommands may be called without one. `subcommand()` is then absent.

---

## 8. Help and Messages

```bestie
fun help(spec: ptr<const Command>): own str
fun explain(argv: slice<str>, spec: ptr<const Command>): own str
```

`help` gives the help text of a command. `explain` says why `parse` did not succeed for these arguments, in the text that the user should see:

```text
fmt: --width: 'wide' is not a whole number
Usage: fmt [--verbose] [--out DIR] [--width N] FILE...
Try 'fmt --help'.
```

* When help was asked for, `explain` returns the help of the command that was asked: `git remote --help` describes `remote`.
* `CliError` is only a number, as every error is (`core/exceptions.md`). `explain` therefore reads the arguments a second time, which costs something only when a message is shown, as in `lib/regex.md` §4.
* **Neither prints.** A program sends help to `stdout` and an error to `stderr`, or checks either in a test.

---

## 9. Error Model

```bestie
errors CliError {
    HelpRequested,       // --help or -h was written
    UnknownArgument,
    UnknownSubcommand,
    MissingRequired,
    MissingValue,        // an option with no value after it
    InvalidValue,        // not a number, or not one of the choices
    Repeated,            // written twice without `many`
    UnexpectedPositional
}
```

A failed parse yields no `ParsedArgs`, so there are no partial results.

---

## 10. Relationship to Other Packages

| Concern | Package |
| ------- | ------- |
| Printing help or errors, reading input | `bestie.api.io` |
| Exit codes, environment variables | `bestie.api.os` |
| Reading files named on the command line | `bestie.api.fs` |

---

## 11. Summary

* **One declaration drives parsing and help**, so they cannot disagree, and as a `const` it costs nothing at run time.
* **Everything is checked once, in `parse`.** Reading a value afterwards cannot fail.
* **`--help` always works**, also when a required argument is missing.
* **`explain` names the argument that is wrong.**
* **Nothing prints and nothing exits.** Control flow stays in your program.
