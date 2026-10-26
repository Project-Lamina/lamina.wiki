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
5. [Artery](#artery)
6. [Non-goals](#non-goals)

---

## Status

| Component | Version | Role |
|---|---|---|
| [lamina](https://github.com/SkuldNorniern/lamina) | 0.0.10 | IR, MIR, optimizer, code generation, compiler driver |
| [ras](https://github.com/Project-Lamina/ras) | 0.1.3 | Assembler. An alternative to `as`/GAS |
| [weld](https://github.com/Project-Lamina/weld) | 0.1.1 | Linker. An alternative to `ld`, `lld`, `mold` |
| [lamina-c](https://github.com/SkuldNorniern/lamina) | ABI 0.1.0 | C bindings, versioned separately from the crate |
| [lamina-web](https://github.com/Project-Lamina/lamina-web) | — | Website and documentation |

### What works

A typed SSA IR with a text form and an `IRBuilder` for constructing modules from Rust.
Integers of four widths in both signednesses, `f32` and `f64` with conversions in every
direction between them and the integers, pointers, arrays, structs and tuples, globals
that can start from a string or an element list, `switch`, the memory intrinsics,
function addresses and calls through them, and `@extern` declarations for functions the
module does not define. A separate machine-level IR, which keeps target concerns out of
the layer frontends see. An optimization pipeline from `-O0` to `-O3` covering control
flow, constant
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
| `riscv64_unknown` | Experimental | Assembles under clang, and the argument registers match it. Not executed anywhere |
| `riscv32_unknown` | Experimental | RV32 rejects anything needing 64-bit registers |
| `wasm32_unknown`, `wasm64_unknown` | Experimental | Text output only |
| `arx64_unknown` | Experimental | Bare metal. Integer scalar subset, no floats |
| `powerpc64_*` | Experimental | Assembles under clang for ELFv2. Not executed anywhere |
| `*_artery` | Planned | The OS name parses. Nothing else. See [Artery target](Artery-target) |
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
| ◐ | Fix Windows output | Three separate defects, below. The first is fixed |
| ◐ | Valid RV64G from the RISC-V backend | Every recorded program now assembles under `clang --target=riscv64 -march=rv64g`, and the argument registers match what clang picks for the same signature. What is left is execution: nothing has run an RV64 binary, so the ABI is checked at the call boundary only. [#21](https://github.com/SkuldNorniern/lamina/issues/21) |
| ○ | Deterministic output on every backend | Fixed on x86_64 by ordering register sets. The others need the same audit, because hash-ordered emission is invisible to a test that only compares program output |

The Windows bug ([#20](https://github.com/SkuldNorniern/lamina/issues/20)) is one
symptom with three causes, and all three need fixing:

1. ~~**`writebyte` emits a Linux syscall.**~~ Fixed: the Windows arm routes the byte
   through `putchar`, and `write`, `read` and `writeptr` have Windows arms of their
   own. Every BSD, Redox and later Artery still land on the Linux fallback.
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
| ◐ | Aggregates across a function boundary | x86_64 passes an integer aggregate of any size and returns one, in registers up to 16 bytes and through memory or the hidden pointer above that, checked against clang in both directions. aarch64 passes by reference above 16 bytes but cannot yet return that size. riscv, ppc64, wasm and the gpu backends reject an aggregate parameter by name rather than guess an ABI. Float and mixed aggregates are not classified anywhere |
| ◐ | External function declarations | Done in the text IR: `@extern` on a signature with no body declares a function the module does not define, and calls to it go through the platform ABI. What is left is saying which ABI, and the attributes that go with it. [#7](https://github.com/SkuldNorniern/lamina/issues/7) |

This one unblocks more of the rest than anything else here. It lets the I/O builtins
stop being per-backend intrinsics with a Linux-shaped fallback, it is what WebAssembly
needs before it can do anything observable, and it is how an Artery program will reach
the kernel. See [where the I/O builtins go](#where-do-the-io-builtins-go).

**Toolchain**

| | Item | Detail |
|---|---|---|
| ○ | Move driver work out of `weld` | `weld` stops supplying CRT objects and stops inventing an interpreter path, including the hardcoded `/lib64/ld-linux-x86-64.so.2`. The Lamina driver supplies `crt1.o`, `-lc`, `--dynamic-linker`, and the search paths, derived from the target, the way `gcc` does before invoking `ld`. See [why](#ras-replaces-as-weld-replaces-ld) |
| ○ | `ras` and `weld` as the default on x86_64 Linux | Both already work under `--assembler ras -c weld`. Making them the default is why they were written |
| ○ | Split the toolchain flags | `--assembler` and `--linker` as separate choices. `--compiler` stays as a toolchain alias (`gnu`, `clang`, `msvc`, `lamina`). A named tool beats an alias, an alias beats detection, and an unknown value is an error rather than a silent fallback. Rename `AssemblerBackend::Lld`, which actually picks clang's integrated assembler, to `Clang` |

**Testing.** See [Testing and CI](#testing-and-ci) for what the tier numbers mean.

| | Item | Detail |
|---|---|---|
| ● | Run the testcase suite in CI on three platforms (T1) | The `testcases` workflow compiles, runs and diffs the recorded programs on Linux, Windows and macOS. Linux blocks; the other two report |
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
hand-maintained, and the CI drift check is what stops it going stale.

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
| ○ | Support predicates in `ras` that match the writers | It advertises macOS and non-x86 Windows object support its writers do not have |
| ○ | Differential testing (T2, T3) | Assemble with `ras` and with `as`, link with `weld` and with `ld`, compare. The bar is a program that behaves the same way, not one built from identical bytes |
| ○ | Cross-compilation smoke tests (T6) | Emit assembly for every triple the driver accepts. Unexercised targets are where the panics hide, and the codegen trait makes them cheap to enumerate |

### 0.3 Depth

0.1 is about being correct and 0.2 is about being extensible. This one is about giving
someone a reason to pick Lamina over the alternatives.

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
[Artery](Artery-target) is the driving case.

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

**Most of what catches a miscompilation still runs by hand.** `cargo test` covers the unit
tests and stops there. `testcases/` holds 102 Lamina programs with recorded expected
output, and `run_tests.py` compiles, runs and diffs them. A `testcases` workflow now
calls it on Linux, Windows and macOS; only the Linux leg blocks, because the Win64 ABI
and the AArch64 backend are known to be behind and the point is to watch the number
move rather than hide it.

**What still only runs by hand.** The differential fuzzers that compare generated
programs against `clang`, the cross-backend assemble sweep, and the allocator and
optimization-level matrices all live outside CI. They are what found most of the
miscompilations fixed so far, so they belong in T3 and T5 rather than in a shell
history.

One smaller thing: the rustfmt job runs `cargo fmt` and commits the result
rather than running `cargo fmt --check` and failing. A formatting job that rewrites the
branch hides the thing it exists to report.

### The rule

**A target may be labeled Tested only if a CI job on that operating system compiles and
runs the recorded programs.** No exceptions, and the label comes off if the job goes away.
That turns the target table into a report on CI rather than a statement of intent.

### Tiers, in the order they get added

Each is cheap once the one before it exists, and each catches something the earlier ones
cannot.

| Tier | What it does | What it catches | Milestone |
|---|---|---|---|
| T0 | Unit tests across the workspace | Logic errors inside a function | Have it |
| T1 | Testcase suite: compile, run, diff the 102 recorded programs | Miscompilation, ABI mistakes, bad codegen | 0.1 |
| T4 | Determinism: compile twice, compare assembly bytes | Hash-ordered emission and other irreproducibility | 0.1 |
| T2 | Toolchain matrix: the same programs through `as`+`ld`, `clang`+`lld`, `ras`+`weld` | Divergence between our tools and the ones they replace | 0.2 |
| T3 | Differential against an equivalent C program built by `clang` or `gcc` | Answers that are wrong but self-consistently wrong | 0.2 |
| T6 | Cross-compilation smoke: emit assembly for every recognized triple | Panics and unimplemented arms in targets nobody exercises | 0.2 |
| T5 | Optimization equivalence: `-O0` through `-O3` produce identical output | Passes that change behavior instead of speed | 0.3 |
| T7 | Emulated execution under QEMU | Correctness on targets with no native runner | 0.3 |
| T9 | Compile time, runtime, and binary size recorded per commit | Slow regressions nobody notices | 0.3 |
| T8 | Fuzz the parser and the IR validator | Panics on hostile input | 1.0 |

T5 is the one to add early. It is the cheapest tier here and it catches the most
embarrassing class of bug, since a pass that changes a program's output is always wrong
and stays invisible until a user reports it.

### Platforms

| Runner | Covers | Status |
|---|---|---|
| `ubuntu-latest` | x86_64 Linux, the reference target | Exists, needs T1 |
| `windows-latest` | x86_64 Windows | Missing |
| `macos-latest` | AArch64 macOS | Missing |
| `ubuntu-latest` + QEMU | RISC-V 64, AArch64 Linux | Missing, T7 |

### Growing the suite

The 102 recorded programs cover arithmetic, control flow, calls, memory, composites, and
a set of regression cases named after the bugs that produced them. That last group is
the pattern to keep: **every bug fixed gets a testcase named after it, added in the same
change as the fix.** The suite then grows out of real defects instead of guesses about
what might break.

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

That framing answers a lot of open questions. **A drop-in is judged against the thing it
replaces.** Where the original has a flag, a behavior, or a diagnostic, the replacement
matches it instead of inventing something nicer. Where the original declines to do
something, the replacement declines too.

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
that, passing `-lc` and passing no CRT objects on purpose, with a test asserting their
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

## Artery

Artery is a from-scratch Rust kernel built alongside Lamina, and the reason
[0.4](#04-freestanding-targets) exists. Supporting it means compiling for an
environment with no libc, no startup objects, and no host underneath.

The constraints it imposes, the binary format, how system calls are reached, and the
work items to get there are on their own page: **[Artery target](Artery-target)**.

## Non-goals

- Replacing LLVM for every workload. Lamina is a backend with a small surface, and it
  stays that way on purpose.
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
