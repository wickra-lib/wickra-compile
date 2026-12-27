# Wickra Compile examples

Runnable, self-contained examples — one per supported language. Every example
compiles the **same** strategy spec in dry-run mode and prints the resulting
`project_hash`. CI runs all but the browser page and fails if one of them prints
another hash.

The Go, C#, Java, R, C and C++ examples need the library built first:

```bash
cargo build --release -p wickra-compile-c
```

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Calls `manifest_of` of the library directly, without a command string. |

## C / C++ — `examples/c/`

```bash
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `compile.c` | Prints the manifest as the JSON it arrives in, using the five functions directly. |
| `compile.cpp` | The same through `wickra_compile.hpp`, which owns the handle and the buffer. |

`golden_test.c` beside them compares with `golden/expected/` and makes one real
build, for which it needs the `thumbv7em-none-eabihf` target.

## C# — `examples/csharp/`

```bash
dotnet run --project examples/csharp/Compile
```

| Example | What it does |
| --- | --- |
| `Compile/Program.cs` | Reads `manifest.project_hash` with `System.Text.Json`. |

## Go — `examples/go/`

```bash
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `compile.go` | Reads the hash from the decoded answer. The library belongs in `bindings/go/lib/`. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r && Rscript examples/r/compile.R
```

| Example | What it does |
| --- | --- |
| `compile.R` | Pastes the spec together as a string and prints the answer. |

## Java — `examples/java/`

The three commands are in [`java/README.md`](java/README.md).

| Example | What it does |
| --- | --- |
| `Compile.java` | One class, one `try`-with-resources block around a `Compiler`. |

## Python — `examples/python/`

```bash
pip install wickra-compile && python examples/python/compile.py
```

| Example | What it does |
| --- | --- |
| `compile.py` | Builds the spec as a dict. |

## Node.js — `examples/node/`

```bash
cd examples/node && npm install && node compile.js
```

| Example | What it does |
| --- | --- |
| `compile.js` | Builds the spec as an object literal. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # http://localhost:8000/examples/wasm/compile.html
```

| Example | What it does |
| --- | --- |
| `compile.html` | Shows files and hashes in a table and compiles a second time with the keys of the spec in another order. |

## Example datasets

The examples have their spec in the source. [`data/`](data/) is for the CLI:

- [`data/specs/`](data/specs/) — ready-to-compile strategy specs
  (`sma_cross`, `ema_trend`, `no_std_blink`).
- [`data/candles/btcusdt.csv`](data/candles/btcusdt.csv) — a small OHLCV series
  for specs that embed a dataset.

```bash
wickra-compile --spec examples/data/specs/sma_cross.json --manifest
```
