# `bestie` — Project and Package Manager

This document defines **how a Bestie project is created, described, built, given dependencies, and published**: the `bestie` command, the `bestie-project.toml` manifest, the `bestie.lock` lockfile, dependency resolution, and the registry.

It builds on `core/modules-and-packaging.md`, which defines what a source file, a module, a package, and a project *are*. The developer tools that `bestie` also starts, such as the formatter and the debugger, are in `tools.md`.

> **Terminology.** In Bestie a *package* is a namespace inside a module (`modules-and-packaging.md` §5). The thing you version, publish, and depend on is a **project**. The registry hosts projects. This document never says "package" for a distributable unit.
>
> The **root project** is the one you run `bestie` in. Every other project in the build is a dependency.

---

## 1. Design Principles

1. **One tool.** `bestie` creates, builds, runs, tests, resolves, and publishes. There is no separate build system, task runner, or package manager to install or configure.
2. **Reproducible by default.** The same manifest, lockfile, toolchain, target, and profile produce the same Bestie code, bit for bit, on any machine. C sources and system libraries come from outside the toolchain, so an artifact that contains them is identical only where the C compiler and the platform SDK are the same too (§6.2).
3. **No code runs when you fetch or build a dependency.** No install scripts, no build scripts. Everything a dependency needs from the build is declared, not programmed.
4. **Resolution is predictable.** Adding a dependency never silently upgrades an unrelated one.
5. **The root project decides.** Profiles, overrides, tasks, and budgets are read from the root project only. A dependency states what it needs, and cannot change how your program is built.
6. **Source, not binaries.** Dependencies are published and fetched as source and compiled by the consumer (`modules-and-packaging.md` §13.2).
7. **The compiler stays a compiler.** `bestiec` compiles what it is given. It never fetches, resolves, or runs tasks.

---

## 2. Two Executables

| Executable | Role |
| ---------- | ---- |
| `bestiec` | The compiler. Takes sources and module descriptors, produces objects and artifacts. No network, no resolution, no lockfile. Usable directly by other build systems (Bazel, Make, CMake). See `tools.md` §2 |
| `bestie` | The front end. Reads the manifest, resolves and fetches dependencies, drives `bestiec`, runs tests and tasks, publishes |

A program can always be built with `bestiec` alone, given the sources. `bestie` adds nothing to the language — only to the workflow.

---

## 3. Commands

**Projects and dependencies**

| Command | Does |
| ------- | ---- |
| `bestie new <name>` | Create a project in a new directory — `--lib`, `--staticlib`, `--dynlib`, or an executable by default |
| `bestie init` | Create a manifest in the current directory |
| `bestie add <project>[@version]` | Add a dependency and update the lockfile — `--dev` for a dev-dependency. Without a version, the newest release is written |
| `bestie remove <project>` | Remove a dependency |
| `bestie update [<project>]` | Raise minimum versions to the newest compatible releases, then resolve again (§5.1) |
| `bestie tree` | Print the resolved dependency graph — `--native` adds linked system libraries |
| `bestie why <project>` | Show which path through the graph requires a project and at what version |
| `bestie vendor` | Copy every dependency's source into `vendor/` for offline or audited builds |
| `bestie audit` | Report locked versions that are yanked or have a security advisory |

**Building and running**

| Command | Does |
| ------- | ---- |
| `bestie build [<target>]` | Resolve, fetch, compile, link: every target, or the one named. `--stack-report` prints the deepest stack path (`core/freestanding.md` §8), and `--cpu` overrides the target's CPU (§4.2) |
| `bestie run [<target>] [-- args]` | Build and run an executable target — the only one, or the one named. `--record <file>` also records how it is used (§4.7) |
| `bestie build <file>.bst` · `bestie run <file>.bst` | Build or run a single file with no project (`modules-and-packaging.md` §2.2) |
| `bestie check` | Type-check without generating code |
| `bestie test [<pattern>]` | Build and run tests (`lib/test.md` §5) |
| `bestie task <name>` | Run a task declared in `[tasks]` (§4.8) |
| `bestie clean` | Remove build output |

**Publishing and toolchains**

| Command | Does |
| ------- | ---- |
| `bestie login [<registry>]` | Sign in to a registry and register this machine's signing key |
| `bestie publish` | Publish this project to a registry (§7) |
| `bestie yank <version>` | Withdraw a published version from new resolution (§7.4) |
| `bestie toolchain install <version>` | Install a toolchain. `bestie` uses the one the manifest selects (§4.1) |

**Developer tools:** `bestie fmt`, `doc`, `dbg`, `heap`, `lsp`, `expand`, and `bind` are in `tools.md`.

**Options**

| Option | Accepted by | Meaning |
| ------ | ----------- | ------- |
| `--profile <name>` | Every command that compiles | The profile to use (§4.7). The default is `debug` |
| `--release` | The same | Short for `--profile release` |
| `--triple <triple>` | The same | Compile for another platform (§6.3) |
| `--locked` | Every command that resolves | Fail if the lockfile would change |
| `--offline` | The same | Use only the local cache and `vendor/` |
| `-p <name>` | Every command run at the root of a workspace | One member instead of all of them (§4.9) |

---

## 4. The Manifest — `bestie-project.toml`

A complete example:

```toml
[project]
name        = "acme/order-service"
version     = "1.4.0"
bestie      = "1.2"
description = "Order intake and fulfilment"
license     = "Apache-2.0"
repository  = "https://example.com/acme/order-service"

[[target]]
name    = "order-service"
kind    = "executable"
modules = ["app"]

[[target]]
name    = "orders-c"
kind    = "staticlib"
modules = ["orders"]

[[target]]
name    = "schema-gen"
kind    = "executable"
modules = ["schemagen"]

[dependencies]
"acme/money"    = "2.1"
"acme/web"      = "1.5"
"acme/internal" = { git = "https://example.com/acme/internal.git", rev = "4f1c2a9" }

[dev-dependencies]
"acme/test-containers" = "0.4"

[override]
"acme/json" = "3.1.4"                 # acme/web asks for 3.1.0, which has a known bug

[native]
links = [
  { name = "ssl", kind = "dynamic" },
]

[profile.release]
strip = true

[tasks]
gen-schema = ["bestie", "run", "schema-gen", "--", "schema/orders.sql"]
```

A key that this document does not define is an error, so a misspelled setting is never ignored.

### 4.1 `[project]`

| Field | Required | Meaning |
| ----- | -------- | ------- |
| `name` | ✅ | `owner/name` — the registry identity (§7.1). Lowercase, `a-z0-9-` |
| `version` | ✅ | Semantic version `MAJOR.MINOR.PATCH`, with an optional pre-release part such as `-rc.1` (§5.2) |
| `bestie` | ✅ | The oldest toolchain this project works with. It covers the language, the compiler, **lib, and api** together |
| `description`, `license`, `repository` | for publishing | Registry metadata; `license` is an SPDX expression |
| `processor-budget` | — | Raises the step budget for processors run while building this project (`core/metaprogramming.md` §3.4). Read only from the root project |

**The toolchain is chosen like a dependency:** the lowest version that satisfies the root project. `bestie = "1.2"` uses toolchain 1.2.0, and `bestie = "1.2.3"` uses 1.2.3. The lockfile records it. If it is not installed, the command fails and names the version to install. It never builds with a different one.

**A dependency cannot raise your toolchain.** If one needs a newer toolchain, or another major version, the build fails and names the dependency and the version it needs. You raise `bestie` yourself, or use an older version of the dependency.

`lib` and `api` are **never dependencies**. They ship inside the toolchain. Because the manifest states the oldest toolchain, `@since` (`core/annotations.md`) can reject a symbol that is too new at compile time.

### 4.2 `[[target]]`

| Field | Meaning |
| ----- | ------- |
| `name` | Output name |
| `kind` | `executable`, `library`, `staticlib`, or `dynlib` (`modules-and-packaging.md` §13.1) |
| `modules` | The modules this target builds from. The modules that they depend on are included without being listed. Defaults to every module in the project |
| `flags` | Names for which `target.flag("NAME")` is `true` (`core/constants.md` §1.1). They apply to this project's own code, never to a dependency |
| `static` | Linux only: link musl statically for a dependency-free file (`modules-and-packaging.md` §13.3) |
| `triple` | The target triple. Defaults to the host, or to `--triple`. An OS of `none` makes the target freestanding (`core/freestanding.md` §2) |
| `cpu` | The oldest CPU the program must run on, such as `"x86-64-v3"` or `"cortex-m4"`. See below |
| `entry` | Freestanding: the `export(c)` function the program starts at (`freestanding.md` §3.1) |
| `linker-script` | A linker script passed to the platform linker unchanged (`freestanding.md` §6.3) |
| `link-args` | Extra arguments for the platform linker |
| `float` | `"hard"`, `"soft"`, or `"none"` (`freestanding.md` §10.1) |
| `simd-registers` | `false` forbids all use of vector registers (`freestanding.md` §10.2) |
| `red-zone` | x86-64: `false` by default on freestanding targets (`freestanding.md` §10.3) |
| `stack-size` · `stack-check` · `stack-probes` · `stack-frame-warn` | Stack budget and analysis (`freestanding.md` §8) |

* A hosted `executable` has exactly one `main` in its `modules`. None, or two, is an error.
* A project has at most one `library` target. Its `modules` are the ones that other projects may depend on, and every other module stays inside the project. A `library` takes only `name`, `kind`, `modules`, and `flags`, because the rest is decided by the program that uses it.
* A project with no `[[target]]` table is a single `library` target if it has no `main`, and a single `executable` otherwise.
* A project published to the registry must contain a `library` target — that is what other projects depend on.

**`cpu` decides which instructions the compiler may use.** A newer level gives faster code, and the program no longer runs on older machines:

```toml
[[target]]
name = "server"
kind = "executable"
cpu  = "x86-64-v3"      # needs a CPU with AVX2, made since about 2013
```

* The default is the lowest level of the platform, so that a program runs everywhere: `x86-64`, `armv8-a`, or `apple-m1` for macOS on ARM64. On other platforms the triple states it.
* The value is a level (`x86-64-v2`, `armv8.2-a`) or the name of one CPU. `bestiec --help cpu` lists them, and an unknown name is an error.
* It applies to the whole program, dependencies included, since everything is compiled from source. Code can ask with `target.has("avx2")` (`core/constants.md` §1.2).
* `bestie build --cpu <name>` overrides it. There, `native` means the machine that builds. The manifest does not accept `native`, because the same project would then give a different program on each machine.
* A hosted program checks at its start that the CPU has what it needs. If not, it stops with a message that names the missing feature, instead of failing at some later instruction.

### 4.3 `[dependencies]` and `[dev-dependencies]`

A dependency is a project name and a **minimum version**:

| Form | Meaning |
| ---- | ------- |
| `"acme/money" = "2.1"` | Version `2.1.0` or newer, within major version 2 |
| `"acme/money" = "2.1.3"` | `2.1.3` or newer, within major version 2 |
| `{ registry = "corp", version = "2.1" }` | From a named registry other than the default (§7.5) |
| `{ git = "...", rev = "..." }` | A git repository at an exact commit. A branch or tag name is rejected — it can move |
| `{ path = "..." }` | A project on the local disk, usually a member of the same workspace (§4.9) |

There are no upper bounds, no ranges, and no wildcards. A requirement says "I need at least this", and resolution (§5) chooses the version.

* `git` is for projects that are not published. A project with a `git` dependency cannot be published itself (§7.2).
* **One source for each project.** If two projects in the graph take the same major version of `acme/money` from different places — two commits, two registries, or a commit and a registry — the build fails and names both. It never picks one. The root project settles it with `[override]` (§4.4).

**`[dev-dependencies]`** are for tests. Only the project's `tests/` directory may import them, and a project that depends on this one never sees or fetches them. A generator or another tool that needs dependencies of its own belongs in its own project of the workspace.

**Projects in the reserved `bestie/` namespace** are published by the language maintainers, such as the planned `bestie/tls` (`vision.md` E2). They are ordinary dependencies: versioned separately from the toolchain, and each declares the oldest toolchain it needs.

### 4.4 `[override]`

An override changes a dependency for the **whole graph**, also where you do not depend on it yourself. It is how you fix a dependency of a dependency without waiting for every project in between:

```toml
[override]
"acme/json"  = "3.1.4"                                                      # at least this version
"acme/money" = { git = "https://example.com/me/money.git", rev = "77ab03e" } # your fork
"acme/log"   = { path = "../log" }                                          # a local copy, while you work on it
```

* A **version** is one more minimum. It can raise what the graph selects and never lower it. An entry with no effect is a warning, so an override that is no longer needed gets removed.
* A **`git` or `path`** entry replaces the source of that project. Its manifest must have the same `name`, and its version must satisfy the minimums in the graph.
* An override applies to the major version it names, or to the one in the manifest of the replacement.
* Overriding a project that is not in the graph is an error.
* **Only the root project's overrides count.** A published project may contain some for its own development, and they mean nothing to the projects that use it.

`bestie update acme/json` writes the entry for you when `acme/json` is not a direct dependency.

### 4.5 Modules and the Project Layout

```text
order-service/
  bestie-project.toml
  bestie.lock              committed
  src/
    app/
      module.toml
      main.bst
    orders/
      module.toml
      order.bst
  tests/
    order_test.bst         tests of the exported API
  out/                     build output, not committed
```

Modules are declared by their own descriptors, not in the manifest (`modules-and-packaging.md` §4.2). `bestie` finds every `module.toml` under `src/`.

* **A small project needs no descriptor.** A project with no `module.toml` is one module that holds everything in `src/`. It may import from every project in `[dependencies]`, and `tests/` sees its `public` declarations. A `library` target needs a descriptor, because it has something to export.
* **A dependency's module is used in two steps.** The manifest lists the project, and the descriptor of the importing module lists the module, with its project: `depends = ["acme/web:web"]` (`modules-and-packaging.md` §8.1). The manifest supplies the code, and the descriptor states the architecture.
* **`tests/` is a module of its own**, built only by `bestie test`. It may import everything that the project's modules export, `[dependencies]`, and `[dev-dependencies]`. Tests of `internal` code are written beside that code, under `when (build.test)` (`lib/test.md` §1).
* Where there is no descriptor and two dependencies export a module of the same name, importing it is an error. Add a `module.toml`, in `src/` or in `tests/`, and rename one there.

### 4.6 `[native]`

Native libraries a `foreign fun` resolves against (`api/foreign.md` §11.1), and C sources to compile alongside the project:

```toml
[native]
links = [
  { name = "z",     kind = "static", search = "third_party/zlib/lib" },
  { name = "Cocoa", kind = "framework", when = "target.os == 'macos'" },
]

[[native.compile]]
sources  = ["csrc/fast_crc.c"]
include  = ["csrc/include"]
defines  = { CRC_TABLE = "1" }
when     = "target.arch == 'arm64'"
```

| Field of `links` | Meaning |
| ---------------- | ------- |
| `name` | The library, without prefix or extension |
| `kind` | `dynamic`, `static`, or `framework` (macOS). Always written |
| `search` | A directory to look in, relative to the project |
| `when` | A condition on `target.*` constants (`core/constants.md` §1). Without it, the entry always applies |

`sources` may be C (`.c`), assembly (`.s`, `.S` — preprocessed), or C++ (`vision.md` C3). `native.compile` is **declarative**: the toolchain invokes the target's C compiler with exactly these sources, include paths, and defines. There is no hook to run a program instead. This covers the common reason other ecosystems need build scripts — bundling a C library — without letting a dependency execute arbitrary code on your machine.

**C has one namespace for the whole program.** Two projects that bundle the same C library, or two major versions of one project that does, define the same symbols twice. That is a link error that names the symbol and both projects; the linker never picks one silently. Put a bundled C library in a project of its own, so that everyone shares one copy.

### 4.7 `[profile.*]`

A profile selects build settings. `debug`, `release`, and `safe` always exist. The manifest may change their settings and add profiles of its own:

```toml
[profile.staging]
mode       = "safe"
debug-info = "full"
```

`bestie build --profile staging` uses it.

| Field | Values | Meaning |
| ----- | ------ | ------- |
| `mode` | `debug`, `release`, `safe` | The core build mode — overflow and check behavior (`core/exceptions.md` §4.2, `core/lang.md` §22) |
| `opt` | `none`, `size`, `speed` | Optimization goal |
| `lto` | `true` / `false` | Optimize all modules together in a final step (`compiler/compiler-architecture.md` §5.2) |
| `recording` | A path | How the program is really used, recorded with `bestie run --record`. See below |
| `strip` | `true` / `false` | Remove symbols from the artifact |
| `debug-info` | `none`, `lines`, `full` | Debug information emitted (`tools.md` §5) |
| `panic-info` | `full`, `location`, `none` | What a panic carries — `none` strips every panic message and file name from the binary (`core/freestanding.md` §3.3) |

| Default | `debug` | `release` | `safe` |
| ------- | ------- | --------- | ------ |
| `opt` | `none` | `speed` | `speed` |
| `lto` | `false` | `true` | `true` |
| `strip` | `false` | `false` | `false` |
| `debug-info` | `full` | `lines` | `lines` |
| `panic-info` | `full` | `location` | `full` |

A profile you add must state its `mode`, and takes the defaults of that mode for the rest. `mode` of the three built-in profiles cannot be changed, so `--release` means the same in every project.

The root project's profile applies to the whole build, dependencies included, so a release build is release all the way down. Profiles in a dependency's manifest are ignored.

**Optimizing with a recording.** The compiler cannot see which functions and branches matter most. A recording tells it:

```text
bestie run --release --record perf/server.rec server -- --replay day.log
```

```toml
[profile.release]
recording = "perf/server.rec"
```

* `--record` builds the program with counters, runs it, and writes the file when it ends. The program is somewhat slower while it is recorded. An ordinary build contains no counters.
* The file is part of the project, like a source file. The same sources and the same recording give the same program (§6.2).
* It decides what is inlined and where code is placed. It never changes what the program does, or how its data is laid out (`core/memory-layout.md` §15).
* A recording stays useful while the code changes. A function that has changed since is compiled as if nothing had been recorded for it, and `bestie build` says how much of the recording still applies.

### 4.8 `[tasks]`

Project automation — code generation, asset bundling, deployment steps — is declared as named commands and run with `bestie task <name>`:

```toml
[tasks]
gen-schema = ["bestie", "run", "schema-gen", "--", "schema/orders.sql"]
package    = { cmd = ["tar", "-czf", "orders.tgz", "assets"], after = ["gen-schema"] }
```

* A task is a command and its arguments, run without a shell, so there is nothing for a shell to reinterpret — the same rule as `bestie.api.os.spawn`.
* **A task never runs implicitly.** `bestie build` does not run tasks, and a dependency's tasks are never run by the project that depends on it. Generated code is committed, or generated by an explicit `bestie task` step in CI. Tasks are for generating from **external** inputs (a `.proto` file, a SQL schema). Code generated from Bestie declarations uses processors instead, which run inside the compiler and need no task (`core/metaprogramming.md` §3).
* `after` names tasks to run first. A cycle is an error, and the first task that fails stops the rest.

### 4.9 Workspaces

A repository with several related projects declares a workspace at its root:

```toml
# bestie-workspace.toml
members = ["services/orders", "services/billing", "libs/money"]

[profile.release]
strip = true
```

* Members share one `bestie.lock`, one toolchain (the highest that a member asks for), and one output directory.
* A member depends on another by `path`. `bestie publish` replaces that with the member's version.
* `[profile.*]`, `[override]`, and `[registries]` belong in the workspace file. In a member they are an error, because the members are built together.
* A command run at the root applies to all members, and `-p <name>` selects one.

---

## 5. Dependency Resolution

### 5.1 Minimal Version Selection

Bestie resolves with **minimal version selection** (MVS):

1. Collect every requirement on each project, from the whole graph.
2. For each project, select the **highest of the minimums** anyone asked for — not the newest version in the registry.

```text
app       requires  acme/money ≥ 2.1,  acme/ledger ≥ 1.0
ledger    requires  acme/money ≥ 2.3

selected: acme/money 2.3.0   (highest minimum — even if 2.9.0 exists)
          acme/ledger 1.0.0
```

Why MVS rather than "newest compatible" with a constraint solver:

* **Deterministic without a lockfile.** The versions depend only on the manifests, not on what was published since yesterday. A version that cannot be used is an error, never a reason to choose another one (§7.4).
* **Every selected version is one someone asked for.** A library that says "≥ 2.3" was built against 2.3; MVS never hands it 2.9 that nobody in the graph has tried.
* **Upgrades are explicit.** `bestie update` raises minimums and shows the diff in the manifest and lockfile. Adding a dependency never moves an unrelated one, unless the new one asks for more — and then `bestie add` says so.
* **No solver, no backtracking, no unsatisfiable puzzles.** Resolution is linear in the size of the graph.

### 5.2 Compatible Versions

**A new major version is a different project identity** for resolution. `acme/json` 2.x and 3.x may both appear in one graph — one dependency on each — and both are built. They are distinct modules with distinct types: a `json` 2 value is not a `json` 3 value, which is correct, because a major version is a breaking change. A single project may depend directly on only one major version of a given project.

**Before 1.0, each minor version counts as a major one.** `"0.4"` means `0.4.0` or newer within `0.4`, and `0.4` and `0.5` are as separate as 2.x and 3.x. A young project may therefore change its API without breaking anyone.

**A pre-release is used only when a manifest names it.** `"2.0.0-rc.1"` comes before `2.0.0`. Since resolution selects only versions that someone asked for, nobody gets a pre-release by surprise. `bestie add` and `bestie update` choose finished releases, unless you write the pre-release yourself.

### 5.3 The Lockfile — `bestie.lock`

```toml
[toolchain]
version  = "1.2.0"
checksum = "sha256:51d0…7be2"

[[project]]
name     = "acme/money"
version  = "2.3.0"
source   = "registry+https://registry.example"
checksum = "sha256:9b1c…e04f"
```

The lockfile records the toolchain, and the selected version, source, and **content checksum** of every project in the graph. It is written by `bestie` and is always committed — for executables and libraries alike.

* Every fetched source is verified against its checksum. A mismatch stops the build: either the network or the registry is serving different bytes than before.
* `--locked` fails if resolution would change the lockfile. CI uses it.
* Because MVS is deterministic, the lockfile is a verification record, not the source of truth for *which* version — the manifests are.
* Only the root project's lockfile is used. A dependency's own is ignored.

---

## 6. Building

### 6.1 The Steps

`bestie build` performs, in order:

1. Select the toolchain (§4.1)
2. Resolve the graph (§5) and verify the lockfile
3. Fetch missing sources into the global cache, verifying them (§7.3)
4. Compile modules in dependency order, reusing cached outputs
5. Compile `[[native.compile]]` sources and link the target (`modules-and-packaging.md` §13.3)

Nothing else happens. No step executes code from a dependency.

**What a cached output is keyed by.** A compiled module may be reused only when everything that went into it is the same:

* the toolchain, the triple, the `cpu`, the profile's settings, its recording, and the flags
* the module's own sources
* the **interface** of every module it depends on: the exported declarations, the facts that the compiler recorded about its functions (`compiler/codegen-advantages.md` §2.2), and the bodies that it offers to other modules, which are the generic functions and the functions small enough to inline

The last part matters because code from a dependency ends up inside the modules that use it. It also keeps rebuilds small: a change inside a function that is not offered to others recompiles only its own module, unless it changes one of those facts. With `lto = true`, the final step then runs again for the functions that it affects.

| Location | Contents |
| -------- | -------- |
| `~/.bestie/sources/` | Fetched dependency sources, content-addressed, read-only |
| `~/.bestie/cache/` | Compiled module outputs, shared across projects on the machine |
| `~/.bestie/toolchains/` | Installed toolchains |
| `~/.bestie/config.toml` | Your own settings: `[registries]` (§7.5) |
| `out/<triple>/<profile>/` | This project's artifacts |
| `out/<triple>/<profile>/generated/` | Source written by processors (`core/metaprogramming.md` §3.6) |

### 6.2 What Is Reproducible

Bestie code compiles to the same bytes everywhere. The output contains no time stamp and no absolute path: file names in debug information and panic messages are relative to the project.

An artifact also contains what the platform adds: compiled C sources, static system libraries, and the work of the platform linker. To get identical files on two machines, use the same C compiler, SDK, and linker on both, for example with a container image. A freestanding target with no C sources needs only the same linker.

### 6.3 Other Platforms

`bestie build --triple <triple>` compiles for another platform. Because dependencies are source, every dependency cross-compiles with no extra work. A project with C sources or system libraries also needs a C compiler and an SDK for that platform. A target that states its own `triple` is always built for that one.

---

## 7. The Registry

### 7.1 Names

Every published project is `owner/name`. `owner` is a verified user or organization on the registry, and only its members can publish under it. Namespacing prevents squatting on short names, and makes the publisher visible in every manifest and in every module descriptor that depends on the project.

`bestie/` is reserved for projects published by the language maintainers.

### 7.2 Publishing

`bestie publish`:

1. Requires a clean working tree, a `library` target, and a `license`
2. Requires that every dependency can be fetched by others. A `path` to a member of the same workspace is replaced with that member's version, which must be published already. Any other `path`, and every `git` dependency, is an error
3. Builds and tests the project as a consumer would — from the packaged source, without its `[override]` table
4. Uploads a source archive, the manifest, and checksums, signed with the publisher's key

A published version is **immutable**. The same name and version always mean the same bytes. There is no overwrite and no delete.

### 7.3 Verifying What You Download

The lockfile protects every fetch after the first. The first one is checked against the registry's **log**: a public list of every published version with its checksum and signature, to which entries are only ever added.

When `bestie` fetches a version that the lockfile does not know, it checks that

1. the archive matches the checksum in the log
2. the signature was made with a key that belonged to the `owner` when the version was published
3. the log still contains everything it contained the last time this machine looked

Someone who breaks into a registry can therefore not replace a published version unnoticed: the archive would not match the log, and a changed log is recognized by everyone who has seen it before. A failed check stops the build. There is no option to continue.

### 7.4 Yanking

`bestie yank 2.3.1` withdraws a version from **new** resolution. It is for a release with a serious bug or vulnerability.

* A project whose lockfile already has the version keeps building, so a yank never breaks a build that was working. `bestie audit` reports it.
* If a new resolution selects a yanked version, that is an **error**. It names the lowest later version that is not yanked, and you raise the minimum yourself, in `[dependencies]` or in `[override]`:

```text
error: acme/money 2.3.1 was yanked: "rounds negative amounts wrongly"
  required by acme/ledger 1.0.0
  add to bestie-project.toml:
    [override]
    "acme/money" = "2.3.2"
```

`bestie` does not take 2.3.2 on its own, because then the same manifests would give different versions before and after the yank.

### 7.5 Other Registries and Vendoring

Organizations can run their own registry and name it in the manifest or in `~/.bestie/config.toml`:

```toml
[registries]
corp = "https://registry.corp.example"
```

A dependency comes from the default registry unless it names another one. `bestie` never searches several registries for a name, so nobody can take the place of an internal project by publishing one with the same name elsewhere. When a project is published, the registry's address is written in place of its name, since `corp` means something only to you.

`bestie vendor` copies every dependency into `vendor/`, and builds with `--offline` use only that directory and the local cache — for air-gapped environments and for teams that review every line they build.

---

## 8. Security Model

Supply-chain attacks in other ecosystems mostly come through four doors. Bestie closes each by construction:

| Door | Elsewhere | Bestie |
| ---- | --------- | ------ |
| Code that runs at install | npm `postinstall`, pip `setup.py` | No install step runs code |
| Code that runs at build | Cargo `build.rs`, Gradle plugins | No build scripts; native compilation is declarative (§4.6) |
| Silent upgrades | Newest-compatible resolution pulls a just-published malicious patch | MVS selects only versions someone in the graph asked for (§5.1) |
| A replaced download | The registry is trusted on the first fetch | Signatures and a public log are checked on the first fetch (§7.3), checksums on every other (§5.3) |

Plus: immutable publications (§7.2), names that belong to an owner (§7.1), one registry for each dependency (§7.5), and `bestie audit` (§3). When an advisory concerns a dependency of a dependency, `[override]` fixes it the same day (§4.4).

What remains is the code itself: a dependency still runs with your program's privileges once you run your program. `bestie tree` and `bestie vendor` exist so that what you run can be reviewed.

---

## 9. Intentional Non-Features

| Not in Bestie | Instead |
| ------------- | ------- |
| **Optional features** of a dependency, switched on by the project that uses it | Code you do not use is removed from the program, so an unused part costs nothing. A part with heavy dependencies of its own belongs in a project of its own. Every user then builds the same code that the author tested, not one of many combinations |
| **Dependencies for one platform only** | List the project as usual and use it under `when` (`core/lang.md` §25). On other platforms its code is not compiled into the program |
| **Build and install scripts** | `[[native.compile]]` for C, processors for generated code, `[tasks]` for the rest, run by you |
| **Upper bounds and version ranges** | A minimum. Breaking changes are a new major version (§5.2) |
| **Binary Bestie libraries** | Source and a local cache; a C interface for closed components (`modules-and-packaging.md` §13.2) |

---

## 10. Summary

* **One tool, one manifest.** `bestie` builds, tests, runs tasks, resolves, and publishes from `bestie-project.toml`; `bestiec` stays a pure compiler.
* **The toolchain version covers core, lib, and api together.** Everything else is a dependency.
* **Minimal version selection** gives reproducible graphs without a solver, and never upgrades anything you did not ask to upgrade. `[override]` lets the root project correct any part of the graph.
* **Source distribution, local compiled cache.** No binary Bestie libraries, no ABI breaks; the C ABI is the one stable binary interface.
* **Nothing executes during fetch or build.** Native C code is compiled declaratively, and tasks run only when invoked. Processors (`core/metaprogramming.md`) are not an exception: they are pure compile-time evaluation inside the compiler, with no I/O, like `const` initializers.
* **A project is the unit you publish** — `owner/name`, signed, listed in a public log, immutable once published, yankable but never deleted.
