# Bestie Compiler

These documents describe the reference compiler of the Bestie programming language.

Stages:

- Frontend: parsing, names, types, ownership and views, processors
- MIR: object placement and Bestie's own optimizations
- Final step over the whole program, for optimized builds
- Code generation (native) — by LLVM for optimized builds until Bestie's own backend is as fast (`compiler-architecture.md` §4.4)

Documents:

- `compiler-architecture.md` — pipeline, IRs, optimization strategy, layout obligations
- `backend.md` — how Bestie's own backend makes machine code, and how its quality is measured
- `codegen-advantages.md` — why Bestie can produce faster code and smaller data than C, and the rule behind each advantage
