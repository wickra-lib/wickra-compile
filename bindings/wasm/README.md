<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Compile — compile a strategy spec into a standalone deployable" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/ci.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-compile)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/npm.svg)](https://www.npmjs.com/package/wickra-compile-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/license.svg)](https://github.com/wickra-lib/wickra-compile#license)

# Wickra Compile — WASM

---

**Turn a strategy spec into a project of its own — for WASM: the generator in a page, without the build.**

WebAssembly bindings for the Wickra strategy compiler, built from Rust with
[wasm-bindgen](https://wasm-bindgen.github.io/wasm-bindgen/). A `Compiler` is
driven by command JSONs over a JSON boundary, so a browser front-end runs
against the exact same core — and gets the byte-identical manifest — as every
other Wickra Compile binding.

## Install

```bash
npm install wickra-compile-wasm   # built for bundlers: Vite with vite-plugin-wasm, webpack with asyncWebAssembly
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # for a browser bundler
wasm-pack build --target nodejs   # for node:test / Node.js
```

The output lands in `pkg/`.

## Quick start

```js
import { Compiler } from "wickra-compile-wasm";

const compiler = new Compiler();
const out = JSON.parse(
  compiler.command(
    JSON.stringify({
      cmd: "compile",
      dry_run: true,
      spec: {
        strategy: {
          symbol: "x",
          timeframe: "1h",
          indicators: { f: { type: "Ema", params: [3] } },
          entry: { cross_above: ["f", "f"] },
          exit: { cross_below: ["f", "f"] },
          sizing: { type: "fixed_qty", qty: 1 },
        },
        target: { kind: "wasm" },
        crate_name: "demo",
      },
    }),
  ),
);
console.log(out.manifest.project_hash); // the deterministic manifest hash
```

### Surface

`new Compiler().command(json)` with `cmd` set to `compile` and `dry_run` to `true`
returns the manifest; `targets` fills a select box. `compile` can be called while the
visitor types: an unfinished spec answers `"ok":false` and throws nothing.

### No toolchain in the browser

This binding links `wickra-compile-core` with its `build` feature **off** — a browser
sandbox cannot shell out to `cargo`. Pure codegen and the deterministic manifest
(`compile` with `dry_run: true`, plus `targets` and `version`) work fully. A real
build (`compile` with `dry_run: false`) returns an in-band error, because there
is no toolchain to invoke. The generated files and the manifest are identical to
the native run — the exact cross-language golden invariant.

## Benchmark

Natively a project is generated in 42 to 47 µs. In the browser nobody has measured it
yet; the work is the same templates and hashes
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-compile/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://compile.wickra.org/api/wasm>
- **Example page:** [`examples/wasm/compile.html`](https://github.com/wickra-lib/wickra-compile/blob/main/examples/wasm/compile.html)
- **To build what was generated:** the CLI, or [`wickra-compile`](https://www.npmjs.com/package/wickra-compile) on a server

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
