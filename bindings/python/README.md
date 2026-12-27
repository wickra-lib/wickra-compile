<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Compile — turn a strategy spec into a ready-to-build project" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/ci.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-compile)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/pypi.svg)](https://pypi.org/project/wickra-compile/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/license.svg)](https://github.com/wickra-lib/wickra-compile#license)

# Wickra Compile — Python

---

**Turn a strategy spec into a project of its own — for Python. `pip install wickra-compile`.**

Python bindings for [`wickra-compile`](https://github.com/wickra-lib/wickra-compile):
turn a Wickra strategy spec into a Rust project (for a WASM module, a native program or
a `no_std` library) and get a **deterministic manifest** — byte-identical to every
other language binding. For now a built project gives the spec back and leaves running
it to `wickra-backtest`.

## Install

```bash
pip install wickra-compile
```

CPython 3.9 or newer. Python is not needed where the generated project runs, and
neither is this package.

## Quick start

```python
import json
from wickra_compile import Compiler

spec = {
    "strategy": { "symbol": "BTCUSDT", "timeframe": "1h",
        "indicators": {"fast": {"type": "Sma", "params": [10]},
                       "slow": {"type": "Sma", "params": [30]}},
        "entry": {"cross_above": ["fast", "slow"]},
        "exit":  {"cross_below": ["fast", "slow"]},
        "sizing": {"type": "fixed_qty", "qty": 1} },
    "target": {"kind": "wasm"}, "opt_level": "size",
}

c = Compiler()
out = json.loads(c.command(json.dumps({"cmd": "compile", "dry_run": True, "spec": spec})))
print(out["manifest"]["project_hash"])   # deterministic across runs and languages
```

`command` mirrors `Compiler::command_json`: the commands are `compile`,
`targets`, `version`, `artifact_bytes` and `reset`. Domain errors come back
in-band as `{"ok": false, "error": ...}` JSON. A `compile` with `dry_run: true`
needs no toolchain; `dry_run: false` invokes `cargo`.

## Benchmark

Hashing a spec takes about 13 µs and generating the project 43, so a script can
describe thousands of variants of a strategy in a second and build only the one it
keeps. Table: [BENCHMARKS.md](https://github.com/wickra-lib/wickra-compile/blob/main/BENCHMARKS.md).

## Documentation

- **Python API page:** <https://compile.wickra.org/api/python>
- **Example:** [`examples/python/compile.py`](https://github.com/wickra-lib/wickra-compile/blob/main/examples/python/compile.py)
- **The two halves of the dict:** `strategy` follows [STRATEGY_SPEC.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md) of wickra-backtest, the rest [COMPILESPEC.md](https://github.com/wickra-lib/wickra-compile/blob/main/docs/COMPILESPEC.md)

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
