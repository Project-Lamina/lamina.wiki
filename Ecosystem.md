# Ecosystem

Projects that consume Lamina, and what building on it currently looks like.

Lamina is a backend, so what sits on top matters. Right now that is three projects at
very different stages. Saying which is which is more use than a longer list would be.

## Artery

A from-scratch Rust kernel and operating system, developed alongside Lamina by the same
author. Its architecture names Lamina as a compiler backend and an LLVM alternative, held
at arm's length: an external, versioned dependency the OS is never required to use, so
that any language targeting Artery stays free to pick LLVM, GCC, or an interpreter
instead.

For Lamina it is the most demanding target on the horizon. Freestanding, soft float, no
red zone, no unwinding, script-driven layout, and a container binary format reached
through an ELF converter. None of it is wired up yet beyond the OS name parsing.

Artery's own compiler plan reaches past being a target: a C subset frontend on Lamina, a
frontend SDK with a stable IR builder and a diagnostics API, and eventually building
user-space tools with Lamina and comparing the output against Clang and GCC.

See [Artery as a target](Roadmap#artery-as-a-target) for the work items and what
acceptance looks like.

## brainfuck-lamina

A Brainfuck frontend, published as `bfina`. Source to AST to Lamina IR through
`IRBuilder`, then out to assembly or an executable. It is the smallest complete example
of the shape a frontend takes.

Treat it as a demonstration rather than a finished compiler. The implementation
simulates the tape at compile time and executes loop bodies a fixed number of times,
which is not general Brainfuck semantics, and its test claims have not been reconciled
across the notes in the repository. It has still found real bugs in typed GEP and
pointer handling.

## Building a frontend on Lamina

The path all three take is the same:

1. Parse your language into whatever AST suits it.
2. Walk the AST and emit Lamina IR with `IRBuilder`, or generate IR text if that is
   easier to debug.
3. Hand the module to Lamina for optimization and code generation.

`IRBuilder` covers modules, functions, basic blocks, instructions in SSA form, types,
memory, and control flow. From C, the same surface is available through the
[C bindings](https://lamina.sh/docs/c-bindings) with opaque handles and explicit
ownership.

What is missing today, and what a frontend author will hit first: no way to declare an
external function, so calling into libc or any other library is awkward. That is
[the first language item in 0.1](Roadmap#01-correct-on-the-targets-we-claim). Debug
information is not there either, so anything built on Lamina is currently hard to debug
at source level. That one is [0.3](Roadmap#03-depth).

Neither is a reason not to start. Both are things to know before you do.

## Adding to this page

If you build something on Lamina, open an issue on
[SkuldNorniern/lamina](https://github.com/SkuldNorniern/lamina/issues) and it can go
here. A short description of what it does and which parts of Lamina it leans on is
enough.
