<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Compile — turn a strategy spec into a ready-to-build project" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/ci.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-compile)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/npm.svg)](https://www.npmjs.com/package/wickra-compile)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/license.svg)](https://github.com/wickra-lib/wickra-compile#license)

# Wickra Compile — Node.js

---

**Turn a strategy spec into a project of its own — for Node.js. `npm install wickra-compile`.**

Node.js bindings for [`wickra-compile`](https://github.com/wickra-lib/wickra-compile),
powered by Rust via [napi-rs](https://napi.rs/): turn a Wickra strategy spec into a
Rust project that is ready to build and get a **deterministic manifest** —
byte-identical to every other language binding. The project holds the spec and hands it
back; it does not execute it so far.

## Install

```bash
npm install wickra-compile     # Node.js 22 or newer; cargo only if you want to build what it generates
```

## Quick start

```js
const { Compiler } = require("wickra-compile");

const spec = {
  strategy: { symbol: "BTCUSDT", timeframe: "1h",
    indicators: { fast: { type: "Sma", params: [10] }, slow: { type: "Sma", params: [30] } },
    entry: { cross_above: ["fast", "slow"] },
    exit:  { cross_below: ["fast", "slow"] },
    sizing: { type: "fixed_qty", qty: 1 } },
  target: { kind: "wasm" }, opt_level: "size",
};

const c = new Compiler();
const out = JSON.parse(c.command(JSON.stringify({ cmd: "compile", dry_run: true, spec })));
console.log(out.manifest.project_hash);  // deterministic across runs and languages
```

`command` mirrors `Compiler::command_json`: the commands are `compile`,
`targets`, `version`, `artifact_bytes` and `reset`. Domain errors come back
in-band as `{ ok: false, error: ... }`. A `compile` with `dry_run: true` needs no
toolchain; `dry_run: false` invokes `cargo`.

## Benchmark

With `dry_run: true` a command is through in about 45 µs and may run on the event
loop. A real build blocks it for as long as `cargo` runs; put that into a worker
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-compile/blob/main/BENCHMARKS.md)).

## Documentation

- **API page:** <https://compile.wickra.org/api/node>
- **Example:** [`examples/node/compile.js`](https://github.com/wickra-lib/wickra-compile/blob/main/examples/node/compile.js)
- **From spec to a module on your page:** [Cookbook.md](https://github.com/wickra-lib/wickra-compile/blob/main/docs/Cookbook.md)
- **Inside the browser:** [`wickra-compile-wasm`](https://www.npmjs.com/package/wickra-compile-wasm) generates, without building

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
