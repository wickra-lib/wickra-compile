<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Compile — turn a strategy spec into a ready-to-build project" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/ci.svg)](https://github.com/wickra-lib/wickra-compile/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-compile)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-compile)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-compile/license.svg)](https://github.com/wickra-lib/wickra-compile#license)

# Wickra Compile — Java

---

**Turn a strategy spec into a project of its own — for Java. `org.wickra:wickra-compile` on Maven Central.**

What comes out is Rust, not Java: a small project for WASM, a server or a
microcontroller that contains one strategy as data and can return it, but not run it
yet. The JVM side only sends the spec and receives the manifest, or the bytes of what
was built.

## Requirements

JDK 22 or newer, started with:

```bash
java --enable-native-access=ALL-UNNAMED ...
```

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-compile</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-compile:0.2.3")
```

Working on this repository, `cargo build -p wickra-compile-c` puts a compiler of your
own into `target/debug/`, where the Maven build takes it from.

## Quick start

```java
import org.wickra.compile.Compiler;

try (Compiler compiler = new Compiler()) {
    String response = compiler.command("""
        {"cmd":"compile","dry_run":true,"spec":{
          "strategy":{"symbol":"x","timeframe":"1h",
            "indicators":{"f":{"type":"Ema","params":[3]}},
            "entry":{"cross_above":["f","f"]},"exit":{"cross_below":["f","f"]},
            "sizing":{"type":"fixed_qty","qty":1}},
          "target":{"kind":"wasm"},"crate_name":"demo"}}
        """);
    System.out.println(response); // response JSON, including manifest.project_hash
}
```

### Surface

Two methods do the work. `command(String)` compiles, lists the `targets` or resets;
`artifactBytes(String)` hands you the finished `.wasm` or binary as a `byte[]`, ready
for an HTTP response. Close the `Compiler` when you are done.

Whether it worked stands in the answer: `"ok":false` with an `error` for a spec that
is refused, and no exception is thrown for it.

### Determinism

Two JVMs that compile the same spec get the same manifest, file hashes included. The
finished binary may still differ; that depends on `cargo` and its toolchain.

## Benchmark

The compiler needs 43 µs for a WASM project and 46 to describe one without
materialising its files. For throughput the `cargo build` is what counts
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-compile/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://compile.wickra.org/api/java>
- **Example:** [`examples/java/Compile.java`](https://github.com/wickra-lib/wickra-compile/blob/main/examples/java/Compile.java)
- **What exactly is hashed:** [DETERMINISM.md](https://github.com/wickra-lib/wickra-compile/blob/main/docs/DETERMINISM.md)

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
