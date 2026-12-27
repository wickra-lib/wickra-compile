<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Compile — turn a strategy spec into a ready-to-build project" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/ci.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-compile)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-compile-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/license.svg)](https://github.com/wickra-lib/wickra-compile#license)

# Wickra Compile — Go

---

**Turn a strategy spec into a project of its own — for Go. `go get github.com/wickra-lib/wickra-compile-go`.**

For a build service written in Go: it takes a strategy as JSON, returns a Rust project
with the validated strategy inside, and can call `cargo` to build it. What was built
returns the strategy's spec; it does not trade by it yet.

## Install

```bash
go get github.com/wickra-lib/wickra-compile-go
# cgo and a C compiler; the strategy compiler lies compiled in the module.
# Windows looks for wickra_compile.dll beside your program and on PATH.
# To build the generated projects as well, the machine needs cargo.
```

### Building from this repository (contributors)

```bash
cargo build -p wickra-compile-c --release
mkdir -p bindings/go/lib/linux_amd64            # one directory per GOOS_GOARCH
cp target/release/libwickra_compile.so bindings/go/lib/linux_amd64/
rustup target add thumbv7em-none-eabihf         # the tests build a no_std project
cd bindings/go && go test ./...
```

## Quick start

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-compile-go"
)

func main() {
	c := wickra.New()
	defer c.Close()

	resp, _ := c.Command(`{"cmd":"compile","dry_run":true,"spec":{
		"strategy":{"symbol":"x","timeframe":"1h",
			"indicators":{"f":{"type":"Ema","params":[3]}},
			"entry":{"cross_above":["f","f"]},"exit":{"cross_below":["f","f"]},
			"sizing":{"type":"fixed_qty","qty":1}},
		"target":{"kind":"wasm"},"crate_name":"demo"}}`)
	fmt.Println(resp) // response JSON, including manifest.project_hash
}
```

### Surface

- **`New() *Compiler`** — construct a compiler handle; `Close()` frees it.
- **`(*Compiler).Command(cmdJSON string) (string, error)`** — apply a command
  envelope (`{"cmd":"...", ...}`) and return the response JSON. Commands:
  `compile`, `targets`, `version`, `artifact_bytes`, `reset`.
- **`(*Compiler).ArtifactBytes(path string) ([]byte, error)`** — read the raw
  bytes of a file through the C ABI byte reader.
- **`Version() string`** — the crate version.

`err` is nil for a spec that does not compile; the reason stands in the JSON, beside
`"ok":false`.

### Determinism

The order of the keys in your Go map does not matter: the spec is brought into
canonical form before it is hashed. Same strategy and target, same `project_hash`.

## Benchmark

A `compile` with `dry_run` is about 45 µs of work, cheap enough to run for every
request. Without `dry_run` it lasts as long as `cargo build` does. Details:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-compile/blob/main/BENCHMARKS.md).

## Documentation

- **Go API page:** <https://compile.wickra.org/api/go>
- **Example:** [`examples/go/compile.go`](https://github.com/wickra-lib/wickra-compile/blob/main/examples/go/compile.go)
- **What lands on disk:** [TEMPLATES.md](https://github.com/wickra-lib/wickra-compile/blob/main/docs/TEMPLATES.md)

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
