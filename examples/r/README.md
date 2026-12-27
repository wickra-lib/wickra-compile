# Wickra Compile examples — R

`compile.R` writes a spec with `paste0`, compiles it and prints the whole manifest.
Install `wickracompile` from r-universe, or the [binding](../../bindings/r) next door
with a compiler of your own:

```bash
cargo build -p wickra-compile-c --release
export WKCOMPILE_INC="$PWD/bindings/c/include" WKCOMPILE_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKCOMPILE_LIB:$LD_LIBRARY_PATH"
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/compile.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `compile.R` | A dry run for WASM. To write and build the project, set `"dry_run":false`; that needs `cargo`. |
