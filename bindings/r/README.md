<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Compile — turn a strategy spec into a ready-to-build project" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/ci.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-compile)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/license.svg)](https://github.com/wickra-lib/wickra-compile#license)

# Wickra Compile — R

---

**Turn a strategy spec into a project of its own — for R. Package `wickracompile` on r-universe.**

You found the parameters in R and want the strategy where R does not run. This package
writes a Rust project that carries it, for WebAssembly, a native binary or a `no_std`
library. The project returns the strategy as data; it does not compute its signals yet.

## Install

From r-universe:

```r
install.packages("wickracompile", repos = "https://wickra-lib.r-universe.dev")
```

### Requirements

R 4.1 and a C compiler, on Windows Rtools. The strategy compiler is downloaded during
the installation unless you name one of your own:

```bash
cargo build -p wickra-compile-c --release
WKCOMPILE_INC="$PWD/bindings/c/include" WKCOMPILE_LIB="$PWD/target/release" \
  R CMD INSTALL bindings/r
# R then has to find it: LD_LIBRARY_PATH, DYLD_LIBRARY_PATH or PATH
```

## Quick start

```r
library(wickracompile)

compiler <- wkcompile_new()
response <- wkcompile_command(compiler, paste0(
  '{"cmd":"compile","dry_run":true,"spec":{',
  '"strategy":{"symbol":"x","timeframe":"1h",',
  '"indicators":{"f":{"type":"Ema","params":[3]}},',
  '"entry":{"cross_above":["f","f"]},"exit":{"cross_below":["f","f"]},',
  '"sizing":{"type":"fixed_qty","qty":1}},',
  '"target":{"kind":"wasm"},"crate_name":"demo"}}'
))
cat(response) # response JSON, including manifest.project_hash
```

### Surface

`wkcompile_new()` gives a compiler that R cleans up by itself, and
`wkcompile_command()` sends it `compile`, `targets`, `artifact_bytes`, `reset` or
`version`. A refused spec is a string with `"ok":false`; `tryCatch` will not see it.

### Determinism

Put the `project_hash` into your report: whoever compiles the published spec later
can compare theirs with it.

## Benchmark

About 47 µs for a `no_std` project, the dearest of the three targets, and 13 of them
for hashing the spec. R waits longer only when `dry_run` is `false` and `cargo` runs
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-compile/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://compile.wickra.org/api/r>
- **Example:** [`examples/r/compile.R`](https://github.com/wickra-lib/wickra-compile/blob/main/examples/r/compile.R)
- **Targets:** [TARGETS.md](https://github.com/wickra-lib/wickra-compile/blob/main/docs/TARGETS.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-compile/blob/main/SECURITY.md>.

## Disclaimer

Wickra Compile is a code-generation tool, provided "as is" without warranty of
any kind. It generates projects and can invoke `cargo` to build them — run it
only on specs you trust. Nothing here is financial advice; compiled strategies
are your responsibility, and trading carries risk of loss.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-compile/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-compile/blob/main/LICENSE-MIT) at your option.
