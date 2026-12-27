# Wickra Compile — C / C++ examples

Compile an SMA cross into its manifest, from C and from C++. Neither program writes a
file or starts `cargo`: with `dry_run` the compiler only says what it would generate.
The C++ version relies on
[`wickra_compile.hpp`](../../bindings/c/include/wickra_compile.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-compile-c --release
```

The third program of the CMake project, `golden_test`, does start `cargo`. Give it its
target once with `rustup target add thumbv7em-none-eabihf`.

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/compile.c -I bindings/c/include -L target/release -lwickra_compile -lm -o compile
LD_LIBRARY_PATH=target/release ./compile        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/compile.c -I bindings/c/include target/release/wickra_compile.dll -lm -o compile.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `compile.c` | A runnable C example: compile a strategy spec (dry run) through the |
| `compile.cpp` | A runnable C++ example: compile a strategy spec (dry run) and print the raw JSON manifest -- through the C++ hull. |

## Usage shape

Measure, allocate, read: the first call returns the length of the manifest, the second
writes it. Between the two the handle keeps the answer, so a real build is not started
twice. How that works is described under "Once-only execution" in
[`bindings/c/README.md`](../../bindings/c/README.md).
