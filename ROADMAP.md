# Roadmap

Wickra Compile is released and pre-1.0. Direction, not a promise.

## Shipped

- The codegen core: `CompileSpec` → validated, canonical, deterministic manifest.
- Three targets: `wasm` (module), `binary` (native executable), `no_std` (static
  library for an MCU allowlist). Each has the spec built in and hands it back.
- The `wickra-compile` CLI (generate / build / manifest).
- Ten language bindings over the C ABI hub, all returning the byte-identical
  manifest.
- The golden harness: one `CompileSpec` → one manifest, replayed across every
  binding.

## Next

- **Run the strategy in the generated project.** Today it carries the spec and returns
  it; it neither takes prices nor computes a signal.

## Later

- Reproducible **binary** builds (pinned toolchain, `--remap-path-prefix`), so the
  artifact bytes join the manifest in the determinism guarantee.
- More MCU triples in the allowlist as they are verified.
- A `wasm-pack`-free WASM path and size-optimised `no_std` templates.
- Optional signing / provenance attestation of the emitted artifact.
