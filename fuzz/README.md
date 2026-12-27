# Fuzzing Wickra Compile

A compiler that writes files from somebody's JSON must never write outside its output
directory. That, and not crashing, is what these four
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets look for.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01    # the compiler CI fuzzes with
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | The spec-parsing surface: arbitrary bytes are parsed as a `CompileSpec` (JSON). |
| `canonical_hash` | The canonicalisation + hashing surface: arbitrary JSON is canonicalised and hashed without panicking, and canonicalisation is idempotent — feeding a canonicalised value back through must produce the identical string, which is the property the deterministic hashing relies on. |
| `codegen` | The codegen surface: any spec that parses and validates is generated without panicking, and every generated path is relative and free of parent references or absolute prefixes — the path-traversal guarantee from the threat model. |
| `target_parse` | The target-parsing + MCU-validation surface: arbitrary JSON parsed as a `Target` never panics, round-trips when it parses, and `validate_mcu` on a `no_std` triple is total (only allowlisted triples are accepted). |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu canonical_hash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu codegen
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu target_parse
```

These run on until you stop them; with a limit of 30 seconds, as on every pull request:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse -- -max_total_time=30
```

A spec that is no spec has to be refused before a file is generated. A path with `..`
or a leading `/` in the manifest counts as a finding, even if nothing crashed.
