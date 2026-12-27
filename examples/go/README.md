# Wickra Compile examples — Go

`compile.go` decodes the compiler's answer into a struct and prints what the project
would consist of. It imports [`bindings/go`](../../bindings/go) from this checkout;
put the compiler you built beside it first, here for Linux x86-64:

```bash
cargo build -p wickra-compile-c --release
mkdir -p bindings/go/lib/linux_amd64
cp target/release/libwickra_compile.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `compile.go` | Crate name, file count and `project_hash` of an SMA(10) / SMA(30) cross for WASM. |
