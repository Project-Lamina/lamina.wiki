# Releases and the nightly feature

What the version numbers mean, how builds get published, and what turning on `nightly`
actually changes.

## Versioning

Every component versions independently.

| Component | Version | Notes |
|---|---|---|
| `lamina` | 0.0.10 | The compiler |
| `lamina-ras` | 0.1.2 | Assembler |
| `lamina-weld` | 0.1.1 | Linker |
| `lamina-ir`, `lamina-mir`, `lamina-codegen`, `lamina-platform` | 0.1.x | Workspace members, published so `lamina` can depend on them |
| `lamina-c` | ABI 0.1.0 | Deliberately independent of the crate version |

The C ABI version is separate on purpose. It describes the shape of the `lia_*` symbols
and the headers, not the compiler behind them, and those two have no reason to move
together.

**Nothing here is stable yet.** Under 1.0 a minor bump may change the IR text form, the
Rust API, or the CLI. [1.0](Roadmap#10-stable-ir-and-abi) is the point where that stops
being true, and it is deliberately far out: the promise is only worth making once every
tested target has an end-to-end path and a correctness suite behind it.

Minimum supported Rust is 1.85, on edition 2024.

## Release channels

Two workflows publish, and they mean different things.

**Development builds.** Every push to `main` publishes a GitHub release tagged `latest`,
marked prerelease, titled `Development Build (date)`. The tag is rolling: it is reused,
so `latest` always points at the most recent build of `main` and never at a fixed
commit. Treat it as a snapshot for trying something out, not as something to pin.

**Tagged releases.** Pushing a version tag publishes a normal, non-prerelease GitHub
release. These are the ones to depend on.

The website reads both. The homepage shows the newest tagged release, and separately
picks up C SDK archives from the rolling `latest` tag, which is why the SDK download can
be newer than the compiler version shown next to it.

## The `nightly` feature

`nightly` is a Cargo feature, not a Rust toolchain requirement. Lamina builds on stable
Rust either way. Enabling it on the `lamina` crate turns it on across `lamina-ir`,
`lamina-platform`, `lamina-mir`, and `lamina-codegen` together, so the layers cannot
disagree about what exists.

It gates roughly 200 places in the source. Broadly:

| Area | What is behind the gate |
|---|---|
| SIMD | Vector types, vector instructions, the builder surface for them, and host SIMD capability detection |
| Atomics | Atomic operations in the IR builder |
| Annotations | Part of the function and variable annotation surface |
| Instructions | A set of IR and LUMIR instructions not considered settled |
| Targets | `artery`, `riscv128`, and `lisa` as recognized operating systems and architectures |
| JIT | Parts of the runtime compilation path, and the C bindings' JIT extension |

The rule for anything behind the gate: it may change or disappear in any release, with
no deprecation period. If you need something from it, pin an exact version.

### A known inconsistency

The documentation describes the JIT as nightly-only, and the C bindings genuinely split
that way, with a separate `lamina_nightly.h` and separate archives. The CLI does not
match: `--jit` and `--sandbox` are parsed and printed unconditionally, and the runtime
modules are not gated as a whole. This is tracked in
[0.1](Roadmap#01-correct-on-the-targets-we-claim) under making the story consistent. For
now, take the C bindings' split as the accurate description of what is experimental.

## C bindings channels

The SDK ships in two archives per target.

**Stable** carries `lamina.h` and the AOT surface: build IR through the owned builder,
compile to assembly, read errors, free everything explicitly.

**Nightly** adds `lamina_nightly.h` and the JIT: compile into executable memory, call
through typed helpers, release the JIT handle. Kept in a separate header so a stable
consumer cannot reach an experimental entry point by accident.

Header generation is hand-maintained rather than produced by cbindgen, because cbindgen
does not yet understand `#[unsafe(no_mangle)]` under the Rust 2024 edition. A CI check
that rebuilds the C examples is what keeps the headers and the exports from drifting
apart. See [0.1](Roadmap#01-correct-on-the-targets-we-claim).

## What "tested" means on a release

A target being listed does not mean a release was verified on it. Today CI runs on Linux
only, so the Windows and macOS entries in the
[target table](Roadmap#status) rest on manual checks. Fixing that is the first item in
[0.1](Roadmap#testing-and-ci), and after it lands the Tested label will mean a CI job on
that operating system ran the suite.
