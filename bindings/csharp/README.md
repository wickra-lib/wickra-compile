<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Compile — turn a strategy spec into a ready-to-build project" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/ci.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-compile)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/nuget.svg)](https://www.nuget.org/packages/Wickra.Compile)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/license.svg)](https://github.com/wickra-lib/wickra-compile#license)

# Wickra Compile — C#

---

**Turn a strategy spec into a project of its own — for C#. `dotnet add package Wickra.Compile`.**

Generate from .NET a Rust project that carries one strategy: for a WebAssembly module, a
native program or a `no_std` library. `Compiler` returns the list of files with their
hashes, and writes and builds them if you ask it to. The result hands the strategy's
spec back; running it is not built in yet.

## Install

```bash
dotnet add package Wickra.Compile     # .NET 8 or later
```

To try a compiler you built yourself, run `cargo build -p wickra-compile-c --release` and the test project copies the
library from `target/release` next to the assembly (see the `<Content>` items in
`WickraCompile.Tests`).

## Quick start

```csharp
using Wickra.Compile;

using var compiler = new Compiler();

var response = compiler.Command("""
    {"cmd":"compile","dry_run":true,"spec":{
      "strategy":{"symbol":"x","timeframe":"1h",
        "indicators":{"f":{"type":"Ema","params":[3]}},
        "entry":{"cross_above":["f","f"]},"exit":{"cross_below":["f","f"]},
        "sizing":{"type":"fixed_qty","qty":1}},
      "target":{"kind":"wasm"},"crate_name":"demo"}}
    """);

Console.WriteLine(response); // response JSON, including manifest.project_hash
```

### Surface

`Compiler` is `IDisposable`. Its `Command(string)` understands `compile`, `targets`
(what can be compiled for), `artifact_bytes`, `reset` and `version`; the static
`Compiler.Version()` needs no instance.

A spec the compiler cannot use does not throw. Check the answer for `"ok":false`
before you read `manifest` from it.

### Determinism

Keep the `project_hash` of what you generated: generating the same spec again, on
another machine or from the CLI, has to give that hash, and a different one means
that spec, target or compiler version changed.

## Benchmark

Generating a native project takes some 42 µs, of which about 13 go into the hash of
the spec and 10 into that of the files. `cargo` afterwards takes seconds to minutes
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-compile/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://compile.wickra.org/api/csharp>
- **Example:** [`examples/csharp/Compile/Program.cs`](https://github.com/wickra-lib/wickra-compile/blob/main/examples/csharp/Compile/Program.cs)
- **All fields of a spec:** [COMPILESPEC.md](https://github.com/wickra-lib/wickra-compile/blob/main/docs/COMPILESPEC.md)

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
