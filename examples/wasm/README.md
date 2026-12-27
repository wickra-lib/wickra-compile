# Wickra Compile WASM examples

`compile.html` has one button. It compiles an SMA cross with the
[WebAssembly build](../../bindings/wasm) of the compiler, lists each generated file
with its SHA-256 and size, and compiles the same spec again with its keys in another
order to show that the hash stays.

## Build

```bash
wasm-pack build bindings/wasm --target web
```

## Serve

From the repository root, because the page imports `bindings/wasm/pkg/`:

```bash
python -m http.server 8000
# http://localhost:8000/examples/wasm/compile.html
```

## Demos

| Demo | What it shows |
|------|---------------|
| `compile.html` | What a browser can do of the compiler: everything but `cargo build`. CI checks the syntax of its script. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the package for a bundler.
- [`docs/DETERMINISM.md`](../../docs/DETERMINISM.md) — why the order of the keys is irrelevant.
