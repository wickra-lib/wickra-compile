<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Compile — turn a strategy spec into a ready-to-build project" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/status.svg)](https://github.com/wickra-lib/wickra-compile)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/ci.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codeql.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-compile)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/release.svg)](https://github.com/wickra-lib/wickra-compile/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/crates.svg)](https://crates.io/crates/wickra-compile)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/pypi.svg)](https://pypi.org/project/wickra-compile/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/npm.svg)](https://www.npmjs.com/package/wickra-compile)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/nuget.svg)](https://www.nuget.org/packages/Wickra.Compile)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-compile)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-compile-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-compile)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/best-practices.svg)](https://www.bestpractices.dev/projects/18852)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/provenance.svg)](https://github.com/wickra-lib/wickra-compile/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/docs.svg)](https://compile.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/verified.svg)](golden/)
[![Deterministic manifest](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/manifest.svg)](#determinism)

---

**Turn a strategy spec into a Rust project that is ready to build — for WebAssembly,
as a native program, or as a `no_std` library for a microcontroller — with the
validated spec built in.**

It takes the [`StrategySpec`](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md)
that `wickra-backtest` runs, checks it, and writes the project around it. What the
generated code does today is hand the spec back, from inside the module, the program or
the library. It does not run the strategy yet; that is the first open item on the
[roadmap](ROADMAP.md).

Each language's calls are on **[compile.wickra.org](https://compile.wickra.org)**, the indicators a spec can name on [docs.wickra.org](https://docs.wickra.org/Indicators-Overview).

Wickra Compile is the **output** side of strategy authoring: instead of wrestling
a Pine-like input language, you write your strategy as a `StrategySpec` (data),
and the compiler generates a standalone Rust project that embeds it verbatim and
targets WASM, a native binary, or bare metal. The generated **manifest** — the
list of files with their hashes plus the canonical spec hash — is
**byte-identical across all ten language bindings** and reproducible across runs.

```bash
# Print the deterministic manifest for a strategy spec — no toolchain needed.
cargo run -p wickra-compile -- --spec golden/specs/sma_cross.json --manifest

# Generate the project without building it, then inspect it.
cargo run -p wickra-compile -- --spec golden/specs/sma_cross.json --dry-run --out ./out
```

## Status

**0.2.3 — the current release.** WASM, native and `no_std` projects are generated
and, for wasm32 and thumbv7em, built every night.

## Documentation

- [ARCHITECTURE.md](docs/ARCHITECTURE.md) — the crates and the codegen pipeline.
- [COMPILESPEC.md](docs/COMPILESPEC.md) — the input schema.
- [TARGETS.md](docs/TARGETS.md) — WASM / binary / `no_std` and the MCU allowlist.
- [DETERMINISM.md](docs/DETERMINISM.md) — why the manifest is reproducible.
- [TEMPLATES.md](docs/TEMPLATES.md) — codegen and injection safety.
- [Cookbook.md](docs/Cookbook.md) — practical recipes.

## How it works

A `CompileSpec` names a `StrategySpec`, a `target` (`wasm` / `binary` /
`no_std`), an optimisation level and optional embedded data. The codegen core:

1. validates the spec (the strategy round-trips as a `wickra_backtest::StrategySpec`;
   the crate name and MCU triple are checked against an allowlist);
2. renders a generated Rust project from embedded templates (the spec is embedded
   as **data**, never run through the template engine);
3. emits a deterministic **manifest** — every file's SHA-256 and length, the
   canonical spec hash, and the project hash — in stable path order;
4. optionally invokes `cargo` (argv, never a shell) to build the artifact.

## Determinism

The manifest is the golden moat: `BTreeMap` everywhere in the output path, stable
path-sorted file lists, no RNG, no timestamps, canonical spec serialisation
before hashing. The same `CompileSpec` + `target` produces a byte-identical
manifest on every run and in every language binding. (The compiled *binary*
bytes are only reproducible with a reproducible-build toolchain — that is
best-effort and separate from the manifest guarantee.)

## Quickstart

```bash
# Print the deterministic manifest for a strategy spec — no toolchain needed.
wickra-compile --spec golden/specs/sma_cross.json --manifest

# Generate the project without building it, then inspect it.
wickra-compile --spec golden/specs/sma_cross.json --dry-run --out ./out

# Retarget the same spec without editing it.
wickra-compile --spec golden/specs/sma_cross.json --target wasm --opt size
```

## Use in any language

A build service in Go, a notebook in Python and a page in the browser can all ask
the compiler for a project; they send it the same `compile` command:

```python
import json
from wickra_compile import Compiler

spec = open("golden/specs/sma_cross.json").read()
out = json.loads(Compiler().command(f'{{"cmd":"compile","dry_run":true,"spec":{spec}}}'))
print(out["manifest"]["project_hash"])  # identical in every binding
```

With `"dry_run":false` the native packages also run `cargo`; the WebAssembly one
cannot. [`examples/`](examples/) has this program for Rust, C, C++, C#, Go, Java,
JavaScript and R as well.

## Project layout

```
crates/compile-core   the library: spec, canonical JSON, codegen, manifest
crates/compile-cli    the wickra-compile CLI
crates/compile-bench  criterion micro-benchmarks
bindings/*            ten language surfaces (c, python, node, wasm, csharp, go, java, r)
golden/               specs + blessed manifests (the cross-language corpus)
examples/             one runnable example per language
docs/                 architecture, spec, targets, determinism, templates, cookbook
```

## Building everything from source

```bash
cargo build --workspace
cargo test  --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo run -p wickra-compile -- --spec golden/specs/sma_cross.json --manifest
```

The operating-mode test builds the generated `no_std` project for real, so run
`rustup target add thumbv7em-none-eabihf` before `cargo test`. The language packages
are built separately, as their READMEs under `bindings/` describe.

## Testing

Run the suites with the commands in
[Building everything from source](#building-everything-from-source).

- **`wickra-compile-core`** — unit tests per template and target, canonical
  determinism (a spec in any key order hashes the same), property tests over
  specs and the command envelope, and the operating-mode check: the manifest a
  dry run describes is the manifest a real build builds (the `no_std` project,
  which has no dependencies and compiles in seconds). The golden fixtures in
  `golden/` are the anchor: every spec must produce the same manifest bytes
  here as in every binding.
- **Every binding** compares its manifests with `golden/expected/` and builds the
  `no_std` project once, to see that the dry run told the truth. The WASM package
  has no toolchain to do that with; it checks instead that the key order of a spec
  does not matter.
- **Examples** — CI runs nine of them and compares the `project_hash` each prints;
  of the browser page it checks the script.
- **Real builds** — the nightly build-targets job cross-compiles a generated
  project per target family (wasm32, thumbv7em) with the CLI.
- **Fuzz** — `fuzz/` holds libFuzzer targets over spec and target parsing, the
  canonical hash and the codegen; CI runs each for a short smoke.

## Requirements

| To | You need |
|----|----------|
| generate a project | the CLI or a package: Python 3.9, Node.js 22, .NET 8, Go 1.23, Java 22 or R 4.1, or later |
| build it afterwards | `cargo` and the project's target: `wasm32-unknown-unknown`, a `thumbv*` one, or your own machine |
| build this repository | Rust 1.86, 1.88 for the Node addon |
| build the C and C++ examples | a C11 / C++17 compiler, CMake 3.15 |

## Benchmarks

Generating a whole project takes about 43 µs for WASM, 42 for a native binary and 47
for `no_std`: it fills templates and hashes them. What you wait for is the
`cargo build` afterwards, which depends on your toolchain and is not in these
figures. [BENCHMARKS.md](BENCHMARKS.md) splits them up;
`cargo bench -p compile-bench` measures them again.

## Ecosystem

Before you compile a strategy you will want to know what it does, and that is another
repository's work:

- [**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest) — runs the same
  `StrategySpec` over history. The spec you compile is checked against its types, and
  a generated WASM or native project lists it as a dependency.
- [**wickra-darwin**](https://github.com/wickra-lib/wickra-darwin) — finds such a spec
  by evolution, if you do not have one yet.
- [**wickra-embed**](https://github.com/wickra-lib/wickra-embed) and
  [**wickra-pico**](https://github.com/wickra-lib/wickra-pico) — the way to a
  microcontroller by hand: indicators without an allocator, and firmware that uses
  them.

There is more at [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). The
compiler generates code and can invoke `cargo` on it — run it only on trusted
specs.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Compile is a code-generation tool, provided "as is" without warranty of
any kind. It generates projects and can invoke `cargo` to build them — run it
only on specs you trust. Nothing here is financial advice; compiled strategies
are your responsibility, and trading carries risk of loss.

---

<p align="center">
  <a href="https://github.com/wickra-lib/wickra-compile">
    <img alt="GitHub stars" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/stars.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-compile/network/members">
    <img alt="GitHub forks" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/forks.svg">
  </a>
  <a href="https://github.com/wickra-lib/wickra-compile/issues">
    <img alt="GitHub issues" src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/issues.svg">
  </a>
</p>

<p align="center">
  Built on <a href="https://github.com/wickra-lib/wickra">Wickra</a>. If it saved you time, the cheapest way to say thanks is to ⭐ the repo.
</p>

<p align="center">
  <img alt="wickra-compile star history" width="640"
       src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/star-history.svg">
</p>
