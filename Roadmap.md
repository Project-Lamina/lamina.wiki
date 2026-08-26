# Roadmap

Lamina is a compiler backend for a small, statically typed SSA IR. It lowers that IR to
a machine-level IR, optimizes it, and writes native assembly, with no LLVM and no
Cranelift underneath. `ras` assembles the result and `weld` links it, so the toolchain
can build a program end to end on its own.

This page is the plan. Milestones come first, then the background needed to understand
why they are ordered the way they are. For how the pieces fit together see
[Architecture](Architecture), for what the version numbers and `nightly` mean see
[Releases](Releases), and for what is already built on Lamina see
[Ecosystem](Ecosystem).

**Contents**

1. [Status](#status)
2. [Milestones](#milestones) — [0.1](#01-correct-on-the-targets-we-claim) · [0.2](#02-a-backend-you-can-add-a-target-to) · [0.3](#03-depth) · [0.4](#04-freestanding-targets) · [1.0](#10-stable-ir-and-abi)
3. [Testing and CI](#testing-and-ci)
4. [Design decisions](#design-decisions)
5. [Artery as a target](#artery-as-a-target)
6. [Non-goals](#non-goals)

---

## Status

| Component | Version | Role |
|---|---|---|
| [lamina](https://github.com/SkuldNorniern/lamina) | 0.0.10 | IR, MIR, optimizer, code generation, compiler driver |
| [ras](https://github.com/Project-Lamina/ras) | 0.1.2 | Assembler. An alternative to `as`/GAS |
| [weld](https://github.com/Project-Lamina/weld) | 0.1.1 | Linker. An alternative to `ld`, `lld`, `mold` |
| [lamina-c](https://github.com/SkuldNorniern/lamina) | ABI 0.1.0 | C bindings, versioned separately from the crate |
| [lamina-web](https://github.com/Project-Lamina/lamina-web) | — | Website and documentation |

### What works

A typed SSA IR with a text form and an `IRBuilder` for constructing modules from Rust.
A separate machine-level IR, which keeps target concerns out of the layer frontends
see. An optimization pipeline from `-O0` to `-O3` covering control flow, constant
folding and propagation, copy propagation, CSE, dead code, peephole, addressing,
memory, strength reduction, tail calls, loop work, and inlining. Assembly emitters for
x86_64, AArch64, RISC-V 32/64, WebAssembly 32/64, PowerPC64, and a small ARX64 subset.
C bindings with explicit ownership of every allocation. A nightly JIT that compiles
into executable memory. Benchmarks against C, C++, Rust, Go, Java, C#, and Zig.

On x86_64, the same input produces byte-identical assembly across runs.

### Targets

| Target | Status | Notes |
|---|---|---|
| `x86_64_linux` | Tested | The reference path |
| `x86_64_windows` | Tested | Has an open correctness bug. See [0.1](#01-correct-on-the-targets-we-claim) |
| `aarch64_macos` | Partial | Apple Silicon. Keep production use conservative |
| `aarch64_linux`, `aarch64_windows` | Experimental | Assembly works. Direct binary emission is unimplemented |
| `riscv32_unknown`, `riscv64_unknown` | Experimental | Output is not yet valid RV64G |
| `wasm32_unknown`, `wasm64_unknown` | Experimental | Text output only |
| `arx64_unknown` | Experimental | Bare metal. Integer scalar subset, no floats |
| `powerpc64_*` | Experimental | An emitter exists. Untested, and missing from the host list |
| `*_artery` | Planned | The OS name parses. Nothing else. See [Artery](#artery-as-a-target) |
| `arm32_*`, `riscv128_*`, `lisa_*` | Not implemented | Names parse, no emitter |

The driver accepts more identifiers than this table lists. Recognition is not support:
parsing, code generation, assembly, and linking are separate stages, and a recognized
triple promises nothing about the ones after it.

**Tested** here has a specific meaning. It means CI on that operating system compiles
and runs the test suite. It is not a judgement about how good the target is. Today only
`x86_64_linux` would qualify under that rule, which is what [0.1](#testing-and-ci) is
for.

---

## Milestones

A milestone is a set of outcomes. Versions give the ordering, not a schedule.

| | Theme | The one thing it has to prove |
|---|---|---|
| **0.1** | [Correct on the targets we claim](#01-correct-on-the-targets-we-claim) | Every target labeled Tested is verified by CI on that OS |
| **0.2** | [A backend you can add a target to](#02-a-backend-you-can-add-a-target-to) | Adding an architecture touches one module and a registration line |
| **0.3** | [Depth](#03-depth) | A regression in generated code fails a check instead of going unnoticed |
| **0.4** | [Freestanding targets](#04-freestanding-targets) | A program runs with no OS under it and no libc in it |
| **1.0** | [Stable IR and ABI](#10-stable-ir-and-abi) | The IR and the C ABI can be depended on |

Status column below: **○** not started · **◐** in progress · **●** done.

### 0.1 Correct on the targets we claim

Right now the target table makes claims nothing verifies. This milestone closes that
gap and makes the self-built toolchain the default path.

**Correctness**

| | Item | Detail |
|---|---|---|
| ○ | Fix Windows output | Three separate defects, below |
| ○ | Valid RV64G from the RISC-V backend | Register use ignores the ABI's caller/callee split, `x30` and `x31` are taken as scratch, and division and the call sequence are wrong. The emitter should also state which extensions it assumes. [#21](https://github.com/SkuldNorniern/lamina/issues/21) |
| ○ | Deterministic output on every backend | Fixed on x86_64 by ordering register sets. The others need the same audit, because hash-ordered emission is invisible to a test that only compares program output |

The Windows bug ([#20](https://github.com/SkuldNorniern/lamina/issues/20)) is one
symptom with three causes, and all three need fixing:

1. **`writebyte` emits a Linux syscall.** In `src/mir_codegen/x86_64/mod.rs`, `print`
   is handled per OS correctly, and the Windows arm calls `printf` with proper shadow
   space. But `writebyte` has only a macOS arm and a fallback, and the fallback emits
   `movq $1, %rax; syscall` with Linux numbers. Windows, every BSD, Redox, and later
   Artery all land there.
2. **The PE emitter imports everything from `kernel32.dll`.** In
   `weld/src/emit/pe.rs`, every undefined symbol goes into the kernel32 import
   directory. `printf` lives in the C runtime, so the loader cannot resolve it and the
   process dies before `main`. That is the reported "no output".
3. **No CRT is requested for Windows links.** The Windows arm of
   `build_weld_linker_args` in `src/mir_codegen/link.rs` is empty, while Linux gets
   `-lc` and macOS gets `-lSystem`.

**Language**

| | Item | Detail |
|---|---|---|
| ○ | External function declarations | A way to declare a function the module does not define, with its ABI and attributes, along the lines of `@Extern(C)` on a signature-only declaration. [#7](https://github.com/SkuldNorniern/lamina/issues/7) |

This one unblocks more of the rest than anything else here. It lets the I/O builtins
stop being per-backend intrinsics with a Linux-shaped fallback, it is what WebAssembly
needs before it can do anything observable, and it is how an Artery program will reach
the kernel. See [where the I/O builtins go](#where-do-the-io-builtins-go).

**Toolchain**

| | Item | Detail |
|---|---|---|
| ○ | Move driver work out of `weld` | `weld` stops supplying CRT objects and stops inventing an interpreter path, including the hardcoded `/lib64/ld-linux-x86-64.so.2`. The Lamina driver supplies `crt1.o`, `-lc`, `--dynamic-linker`, and the search paths, derived from the target, the way `gcc` does before invoking `ld`. See [why](#ras-replaces-as-weld-replaces-ld) |
| ○ | `ras` and `weld` as the default on x86_64 Linux | Both already work under `--assembler ras -c weld`. Making them the default is the point of having written them |
| ○ | Split the toolchain flags | `--assembler` and `--linker` as separate choices. `--compiler` stays as a toolchain alias (`gnu`, `clang`, `msvc`, `lamina`). A named tool beats an alias, an alias beats detection, and an unknown value is an error rather than a silent fallback. Rename `AssemblerBackend::Lld`, which actually picks clang's integrated assembler, to `Clang` |

**Testing.** See [Testing and CI](#testing-and-ci) for what the tier numbers mean.

| | Item | Detail |
|---|---|---|
| ○ | Golden suite in CI on three platforms (T1) | Add `windows-latest` and `macos-latest`, and call `run_tests.py` so the 70 recorded programs are compiled, run, and diffed on every platform the table calls tested |
| ○ | Determinism check in CI (T4) | Compile twice, compare bytes |
| ○ | CI for `ras`, `weld`, and `lamina-web` | None of the three has any today |
| ○ | `cargo fmt --check` | The current job runs `cargo fmt` and commits, which hides what it should report |

**Release and docs**

| | Item | Detail |
|---|---|---|
| ◐ | First C bindings release | The source layer is done: owned builder, opaque handles, thread-local errors, panic containment, AOT entry points, both headers, nightly JIT, 16 smoke tests. What is missing is publication: archives with checksums, a C example rebuild in CI so exports and headers cannot drift, and the install page |
| ○ | One story everywhere | The README sells x86_64, AArch64, RISC-V, and WebAssembly as flat capabilities. The website separates tested from experimental. The website is right. The same applies to the nightly line: `--jit` and `--sandbox` are parsed and printed unconditionally while the docs call the JIT nightly-only |

Header auto-generation stays blocked upstream. cbindgen does not understand
`#[unsafe(no_mangle)]` under the Rust 2024 edition, so `include/lamina.h` stays
hand-maintained and the CI drift check is what keeps it honest.

### 0.2 A backend you can add a target to

Structure. Adding an architecture should mean writing one module, not editing a dozen
`match` statements.

| | Item | Detail |
|---|---|---|
| ○ | A codegen trait | One interface for what a backend can do: assembly output, binary output, file extension, supported options. [#14](https://github.com/SkuldNorniern/lamina/issues/14) |
| ○ | Calling conventions described in MIR | Conventions vary enough between targets to belong in the machine IR as data rather than in per-backend code. WebAssembly differs again. [#15](https://github.com/SkuldNorniern/lamina/issues/15) |
| ○ | AArch64 binary emission | Assembly workflows work. The direct binary path reports unimplemented |
| ○ | Promote AArch64 | `aarch64_linux` to tested and `aarch64_macos` from partial to tested, once CI covers them |
| ○ | `ld` command-line parity in `weld` | Missing today: `-T`, `-static`, `-shared`, `--gc-sections`, `-z`, `-rpath`, `--start-group`, `--whole-archive`, `--Map`, `--defsym`, `-u`, `--wrap`, `--strip-all`, `--build-id`, and `@file`. `-T` and `-static` come first, since 0.4 depends on them |
| ○ | Archive support in `weld` | `-l` only means something if `.a` archives can be read and their members pulled in on demand, with the usual ordering rules |
| ○ | Mach-O objects from `ras` | The writer is a stub, so macOS still needs the system assembler. ELF is complete, COFF/PE is x86_64 only |
| ○ | Relocation parity in `weld` | Even coverage across ELF, Mach-O, and PE instead of the current ELF-first depth, and a PE path with a real import table |
| ○ | Honest support predicates in `ras` | It advertises macOS and non-x86 Windows object support its writers do not have |
| ○ | Differential testing (T2, T3) | Assemble with `ras` and with `as`, link with `weld` and with `ld`, compare. The bar is a program that behaves the same way, not one built from identical bytes |
| ○ | Cross-compilation smoke tests (T6) | Emit assembly for every triple the driver accepts. Unexercised targets are where the panics hide, and the codegen trait makes them cheap to enumerate |

### 0.3 Depth

0.1 is about being correct and 0.2 is about being extensible. This one is about being
worth choosing.

| | Item | Detail |
|---|---|---|
| ○ | Register allocation everywhere | Linear-scan and graph-coloring are not available on every backend, so the default allocator is the only real option on some. Bring them to parity and measure what it buys |
| ○ | Debug information | DWARF line tables, enough to step through a program and to attribute profiler samples |
| ○ | Vectorization and scheduling with results | Both passes exist. They stay off by default until they show measured wins on the benchmark suite |
| ○ | Optimization-level equivalence in CI (T5) | Every program must produce identical output at `-O0` through `-O3`. The cheapest check on the list, and it catches a pass that changes behavior instead of speed |
| ○ | Emulated execution (T7) | RISC-V and AArch64 Linux under QEMU, so those targets get verified rather than eyeballed |
| ○ | Performance tracked per commit (T9) | Compile time, generated-code speed, binary size |
| ○ | Internal cleanups | Transform metadata deduplication, splitting the modules that outgrew their file, and an audit of the sign-loss casts in codegen offset arithmetic. Some of those are probably latent bugs rather than style problems |

### 0.4 Freestanding targets

Compiling for an environment the backend does not already assume. No libc, no C runtime
startup objects, no host to fall back on. Today "freestanding" is approximated by
`*_unknown`, which is a gap in the vocabulary rather than a supported mode.
[Artery](#artery-as-a-target) is the driving case.

| | Item | Detail |
|---|---|---|
| ○ | Hosted and freestanding as a target property | A hosted target gets CRT objects, default libraries, and an interpreter path. A freestanding one gets none of them, and asking for them is an error rather than a silent default |
| ○ | Soft-float code generation and ABI | For targets with the vector units switched off entirely, no MMX/SSE/AVX on x86_64 and no NEON on AArch64. Floating point lowers to a support layer and the ABI passes floats in integer registers |
| ○ | No red zone | A backend option, honored everywhere, forbidding use of memory below the stack pointer. Anything with interrupt handlers needs it |
| ○ | Strict alignment | No unaligned loads or stores, for targets that trap on them |
| ○ | No unwinding | Under abort-on-panic there are no unwind tables to produce, and none should be required by the emitted code or the link |
| ○ | Linker scripts via `-T` | Section placement, load addresses, and the entry symbol from a script instead of built-in defaults. Same `-T` work as 0.2, and the reason it is not optional |

### 1.0 Stable IR and ABI

A compatibility promise, and one that should not be made early.

| | Item |
|---|---|
| ○ | The IR text form and `IRBuilder` are stable, with a documented versioning and deprecation policy |
| ○ | The C ABI is stable and versioned independently of the crate |
| ○ | Every tested target has an end-to-end path through code generation, assembly, and linking with no system toolchain required |
| ○ | A correctness suite, differential testing against an established toolchain, and fuzzing that the parser and validator survive (T8) |
| ○ | Debugger integration on more than one platform |
| ○ | A documented bootstrap story |

---

## Testing and CI

This cuts across every milestone, so it lives here rather than inside one.

### Where it stands

One workflow builds and tests on `ubuntu-latest`. Clippy and rustfmt run there too. The
C SDK job has a matrix with exactly one entry. `ras`, `weld`, and `lamina-web` have no
CI at all.

Two gaps matter more than the rest.

**The tests that would catch a miscompilation never run.** `cargo test` covers the unit
tests and stops there. `testcases/` holds 70 Lamina programs with recorded expected
output, and `run_tests.py` knows how to compile, run, and diff them. CI never calls it.

**Nothing runs on Windows or macOS.** The target table calls `x86_64_windows` tested and
`aarch64_macos` partially tested, but no job has ever executed a Lamina program on
either. Tested currently means somebody tried it by hand once. The Windows bug in 0.1
survived exactly because of that.

Smaller, but worth fixing: the rustfmt job runs `cargo fmt` and commits the result
rather than running `cargo fmt --check` and failing. A formatting job that rewrites the
branch hides the thing it exists to report.

### The rule

**A target may be labeled Tested only if a CI job on that operating system compiles and
runs the golden suite.** No exceptions, and the label comes off if the job goes away.
That turns the target table into a report on CI rather than a statement of intent.

### Tiers, in the order they get added

Each is cheap once the one before it exists, and each catches something the earlier ones
cannot.

| Tier | What it does | What it catches | Milestone |
|---|---|---|---|
| T0 | Unit tests across the workspace | Logic errors inside a function | Have it |
| T1 | Golden suite: compile, run, diff the 70 recorded programs | Miscompilation, ABI mistakes, bad codegen | 0.1 |
| T4 | Determinism: compile twice, compare assembly bytes | Hash-ordered emission and other irreproducibility | 0.1 |
| T2 | Toolchain matrix: the same programs through `as`+`ld`, `clang`+`lld`, `ras`+`weld` | Divergence between our tools and the ones they replace | 0.2 |
| T3 | Differential against an equivalent C program built by `clang` or `gcc` | Answers that are wrong but self-consistently wrong | 0.2 |
| T6 | Cross-compilation smoke: emit assembly for every recognized triple | Panics and unimplemented arms in targets nobody exercises | 0.2 |
| T5 | Optimization equivalence: `-O0` through `-O3` produce identical output | Passes that change behavior instead of speed | 0.3 |
| T7 | Emulated execution under QEMU | Correctness on targets with no native runner | 0.3 |
| T9 | Compile time, runtime, and binary size recorded per commit | Slow regressions nobody notices | 0.3 |
| T8 | Fuzz the parser and the IR validator | Panics on hostile input | 1.0 |

T5 is worth singling out. It is the cheapest tier here and it catches the most
embarrassing class of bug, because a pass that changes a program's output is always
wrong and stays invisible until a user reports it.

### Platforms

| Runner | Covers | Status |
|---|---|---|
| `ubuntu-latest` | x86_64 Linux, the reference target | Exists, needs T1 |
| `windows-latest` | x86_64 Windows | Missing |
| `macos-latest` | AArch64 macOS | Missing |
| `ubuntu-latest` + QEMU | RISC-V 64, AArch64 Linux | Missing, T7 |

### Growing the suite

The 70 recorded programs cover arithmetic, control flow, calls, memory, composites, and
a set of regression cases named after the bugs that produced them. That last group is
the pattern to keep: **every bug fixed gets a testcase named after it, added in the same
change as the fix.** The suite then grows out of real defects instead of imagination,
which is why it is worth running at all.

After that, roughly in order of value: programs mixing floating point with calls,
programs that push the register allocator past spilling, deep recursion, large stack
frames, structs passed and returned by value across the ABI boundary, and programs built
from several objects so linking gets exercised rather than assumed.

---

## Design decisions

Three questions come up often enough to answer here rather than in issue threads.

### Does a Lamina program link libc?

On a hosted target, yes. That is what the platform requires, not a compromise. The three
platforms differ more than they look.

**Linux** publishes a stable syscall ABI, so a program with no libc is normal and
supported there. Lamina should keep being able to produce one.

**macOS** treats syscall numbers as unstable and expects everything to go through
`libSystem`. Emitting a numbered service call works against the platform.

**Windows has no stable syscall ABI at all.** Numbers change between builds, every
program reaches the kernel through `ntdll`, and formatted I/O comes from the C runtime
above that. There is no supported alternative, so calling the CRT on Windows is the only
option rather than a preference.

The rule is per-target. Use the platform's supported entry mechanism, and never assume
the Linux one is a sensible default for anyone else.

### `ras` replaces `as`, `weld` replaces `ld`

That framing settles a lot of open questions. **A drop-in is measured against the thing
it replaces.** Where the original has a flag, a behavior, or a diagnostic, the
replacement matches it instead of inventing something nicer. Where the original declines
to do something, the replacement declines too.

`ras` is already built this way. Its options mirror GAS closely (`-o`, `-I`, `-L`,
`-g`/`--gdwarf-`, `-K`, `-J`, `-Z`, `-q`, `-Q`, `-k`, `-w`, `-mbss-plt`), so it drops
into a build that expects `as`.

`weld` is further off, in two ways.

**Most of the `ld` command line is missing.** It has `-o`, `-e`, `-L`, `-l`,
`--dynamic-linker`, `-nostdlib`, `-nodefaultlibs`, and a set of ld64 options for Mach-O.
It does not have `-T`, `-static`, `-shared`, `--gc-sections`, `-z`, `-rpath`,
`--start-group`, `--whole-archive`, `--Map`, `--defsym`, `-u`, `--wrap`, `--strip-all`,
`--build-id`, or response files. Some of those are not conveniences. `-T` is how a
linker script is supplied and `-static` is how you link without a dynamic loader, so
this gap and the Artery target are the same gap.

**It does the driver's job.** `ld` and `lld` never link libc on their own. The driver
does. `gcc` and `clang` add `crt1.o`, `crti.o`, `-lc`, the dynamic-linker path, and the
search paths before `ld` runs, and bare `ld hello.o -o hello` leaving `printf`
unresolved is correct behavior, not a bug. On Windows, `link.exe` and `lld-link`
additionally need an import library to know which DLL a symbol comes from.

`weld` currently supplies startup objects and an interpreter path itself, hardcoding
`/lib64/ld-linux-x86-64.so.2` regardless of architecture. Lamina's link step leans on
that, passing `-lc` and deliberately passing no CRT objects, with a test asserting their
absence. For a tool whose job is to be a drop-in, that is backwards. The correction:

- `weld` links what it is given. No implicit CRT objects, no implicit default libraries,
  no invented interpreter path. `--dynamic-linker` is honored when passed and absent
  when not.
- Lamina's driver takes over that work, deriving it from the target, because that is the
  layer that knows the target.
- Nothing changes for the user. `lamina app.lamina -c weld` still works with no system
  toolchain installed.

A freestanding link then stops being a special case. It is a target whose driver adds
nothing, handed to a linker that never added anything on its own.

### Where do the I/O builtins go?

`print` and `writebyte` are intrinsics that each backend expands inline, through a
per-OS `match` with a fallback arm. That design is the direct cause of the Windows bug
in 0.1, and it cannot express a target like Artery at all.

The destination is an IR with no built-in I/O. A program declares what it calls, the
target decides what that resolves to, and the backend emits an ordinary call. That one
change unblocks the Windows fix, WebAssembly, and Artery together.

---

## Artery as a target

[Artery](https://github.com/SkuldNorniern) is a from-scratch Rust kernel being built
alongside Lamina. Its architecture treats Lamina as a backend and an LLVM alternative:
an external, versioned dependency the OS is never required to use. That cuts both ways.
Artery is the most demanding freestanding target Lamina has, and the best test of
whether the backend works outside a hosted environment.

### Status

`TargetOperatingSystem::Artery` exists behind the `nightly` feature. The driver parses
`artery` as an OS name and prints it back. That is the whole integration. No code
generation, no object emission, no linking path. Everything below is planned.

### What the target demands

Artery builds for x86_64 and aarch64 under constraints a hosted backend never faces.

| Constraint | What it means for codegen |
|---|---|
| Freestanding | No libc, no CRT startup objects, no dynamic loader. The entry point is whatever the linker script says |
| Soft float | x86_64 with MMX, SSE, and AVX off; AArch64 with NEON off and strict alignment on. Correct code without touching the vector units |
| No red zone | Interrupt handling makes it unusable, so nothing may be allocated below the stack pointer |
| Abort on panic | No unwinding, so no unwind tables are needed and none should be required |
| Script-driven layout | Section placement comes from a linker script, not from defaults |

### Binary format

Artery loads a container format of its own rather than parsing ELF in the kernel. An ELF
parser on the untrusted-input path in ring 0 is a security cost the project declined to
pay. Compatibility is handled by a converter instead: a packing tool turns an ELF file
into the container.

**So Lamina does not need to emit that container.** A correct freestanding ELF is
enough. Two things follow for code generation. A writable-and-executable segment is
unrepresentable in the target format, so nothing Lamina emits may require one. And the
capability requests a program declares are added by the packer, not by the compiler.

### System calls

Artery's syscall surface is defined by its ABI crate. A Lamina-compiled program should
reach it by declaring and calling those entry points, not by having the backend emit
syscall instructions for a hardcoded convention. This is the same underlying fix as the
Windows bug in 0.1, since both are the fallback arm of an I/O intrinsic assuming Linux,
and both depend on
[external function declarations](https://github.com/SkuldNorniern/lamina/issues/7).
Getting it right once serves both.

### Work items

| ID | Item | Depends on |
|---|---|---|
| A1 | Wire `x86_64_artery` and `aarch64_artery` through target parsing, codegen support tables, and ELF object selection | 0.2 codegen trait |
| A2 | Soft-float code generation and ABI on both architectures | 0.4 |
| A3 | Red-zone-free and strict-alignment code generation | 0.4 |
| A4 | Freestanding link: `-T` and `-static` in `weld`, a driver profile adding no CRT and no interpreter, no writable-executable segments | 0.2 parity work, 0.4 |
| A5 | Syscalls through extern declarations against the Artery ABI | [#7](https://github.com/SkuldNorniern/lamina/issues/7) |
| A6 | A packing step in the driver, so building for an Artery target yields a loadable container | A1–A4 |

### Acceptance

The target is done when a program compiled by Lamina, packed into the container format,
loads and runs on an Artery kernel booted under QEMU. Not when it builds, and not when a
test passes. A green build of an artifact that never executes measures the parts and not
the whole.

### Further out

Artery's compiler plan reaches past one triple: a C subset frontend on Lamina, an Oxygen
frontend using the JIT, a frontend SDK with a stable IR builder and a diagnostics API,
and eventually building user-space tools with Lamina and comparing the output against
Clang and GCC. Those are Artery-side milestones. What they need from Lamina is the stable
IR construction API, diagnostics transport, source-location metadata, and
debug-information interfaces described in 0.3 and 1.0.

---

## Non-goals

- Replacing LLVM for every workload. Lamina is a backend with a deliberately small
  surface.
- Exposing Rust struct layouts or MIR internals through the C ABI.
- Making the JIT a plugin mechanism. It exists for language implementations such as
  dynamic languages and bytecode VMs, not as an extension ABI.
- Forcing one toolchain on downstream projects. A frontend should be free to pick
  Lamina, LLVM, or something else.

## Where work is tracked

Issues live on [SkuldNorniern/lamina](https://github.com/SkuldNorniern/lamina/issues).
`ras`, `weld`, and `lamina-web` under
[Project-Lamina](https://github.com/Project-Lamina) carry their own issues for
component-specific work.
