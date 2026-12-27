# Security policy

## Supported versions

Security fixes land on `main` and ship in the next release. Only the latest release,
`0.2.4`, is supported.

| Version | Supported |
|---------|-----------|
| 0.2.4 (latest) | ✅ |

## Reporting a vulnerability

Please report suspected vulnerabilities privately via
[GitHub Security Advisories](https://github.com/wickra-lib/wickra-compile/security/advisories/new),
not in public issues. We acknowledge a report within 5 working days and coordinate a
fix and disclosure timeline with you.

## Codegen note (read before running the build step)

Wickra Compile **generates code** and can **invoke `cargo` on it**. Treat it like
any code generator that runs a compiler:

- Run it only on **trusted specs**. A spec becomes source that a build step
  compiles and runs (`build.rs`, proc-macros, the resulting artifact).
- Code generation itself does **no network access** and spawns no processes; only
  the optional build step (the `build` feature, or the CLI without `--dry-run`)
  invokes `cargo`, which then fetches and builds dependencies.
- Compile untrusted third-party specs in a sandbox with no secrets and restricted
  network/file-system access.

See [THREAT_MODEL.md](THREAT_MODEL.md) for the full analysis.

## Checking the compiler you downloaded

What this repository releases is attested, crate by crate and archive by archive
(crates, wheels and sdist, NuGet package, jar, C ABI archives; not the CLI archives):

```bash
gh attestation verify <file> --repo wickra-lib/wickra-compile
```

What you generate with it carries no attestation; that is yours to add. The npm
packages, the signed tags and the dependency policy are described in
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain).
