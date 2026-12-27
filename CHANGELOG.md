# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

The documentation says what a generated project does today: it carries the strategy spec and hands it back, it does not run the strategy yet. Dependencies are refreshed; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.3 ->
  =0.2.4 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say what this repository has.** The WebAssembly quick start read
  `project_hash` from the wrong place and called an `init()` the npm package does not
  export; the first sentence of the root README and of eight binding READMEs was cut
  off.
- **Dependency updates from Dependabot (#107-#109):** `@napi-rs/cli` 3.11.1 in the
  Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0 and thirteen GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and
  `pin-project-lite` 0.2.19:** `cargo deny check` failed on the advisories of
  `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the yanked
  `serde` 1.0.229.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.2 ->
  =0.2.3 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.1 ->
  =0.2.2 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 72 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 7
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; ignore the Python extension maturin develop
  builds; use setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.

## [0.2.1] - 2026-10-28

A maintenance release: the compiler and the firmware it emits are unchanged.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release, reached through the family crates; the `2.0` requirement already
  admitted it. It adds `RunningDrawdown` and updates `MaxDrawdown` in amortised
  O(1) with the same values; nothing here computes differently.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.0 ->
  =0.2.1 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.
- **The ecosystem list quotes the backtest registry's count** (495) for the
  products that resolve indicators through it, and `CITATION.cff` states 495 as
  well: a compiled strategy resolves its indicators through that registry. The
  wickra-radar entry names what radar scans -- open interest, funding,
  order-book and liquidation events -- since it resolves no indicator.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0 and wickra-backtest 0.2.0.** `wickra-core` 2.0, the
  formula-audit release of the indicator core, arrives through wickra-backtest;
  the exact pin on `wickra-backtest` moves from =0.1.9 to =0.2.0; every tracked
  lockfile follows. Indicators the audit corrected return the values of their
  published definitions; wickra's changelog lists them, with the warmup changes
  and the new defaults.

## [0.1.4] - 2026-09-27

A follow-up release: the compiler and the projects it generates are unchanged.
It pins wickra-backtest 0.1.9, whose strategy-spec schema is now generated by
schemars 1.x -- the same schema, still draft 07 -- so schemars 0.8 leaves this
repository's dependency tree.

### Changed

- **Built on wickra-backtest 0.1.9.** The exact pin on `wickra-backtest` moves
  from =0.1.8 to =0.1.9, and every tracked lockfile follows. Besides the family
  crates the locks move `ref-cast` 1.0.27 (new), `ref-cast-impl` 1.0.27 (new),
  `schemars` 0.8.22 -> 1.2.2, `schemars_derive` 0.8.22 -> 1.2.2,
  `serde_derive_internals` 0.29.1 -> 0.30.0.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

## [0.1.3] - 2026-09-23

A maintenance release: the compiler and the projects it generates are
unchanged. It publishes the refreshed dependency tree, toolchain pins and the
Node loader the current napi-rs CLI generates.

### Added

- **The Node binding reports which artifact it loaded.** The loader generated
  by `@napi-rs/cli` 3.10.4 exports `__napiBindingTarget` -- `'native'` for the
  native addon, otherwise the WASI flavor it resolved -- and follows a
  `NAPI_RS_NATIVE_LIBRARY_PATH` override to a WASI loader instead of
  misreporting it as native. Typed in `index.d.ts`.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release, reached through `wickra-backtest`; nothing here names it.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.1.7 ->
  =0.1.8 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 30 crates to their
  newest versions compatible with the Rust floor (this repository resolves
  MSRV-aware), run across the family in one pass so every repository resolves
  the same day's versions. The refresh itself changes no manifest.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Tests

- **The C-ABI byte channel is covered from Rust.** `artifact_bytes` and
  `artifact_handle_bytes` -- how every non-Rust binding takes a compiled
  artifact across the boundary -- are read back through their handle and
  checked against the digest, `reset` releases every handle, and a malformed
  request is answered in-band; the version pair is asserted as well.

## [0.1.2] - 2026-09-17

### Changed

- **Family pins follow the owners' releases:** wickra-backtest =0.1.6 -> =0.1.7. No code of this repository changes; the engine it links is the one those releases ship.
- **wickra-backtest 0.1.6.** The engine, its core and its data crate move from
  the `=0.1.5` pin to the release the family is on; the lock follows. A
  cross-repo scan lined the 24 wickra-lib repositories up and the rest of this
  entry is what this one spelled differently: the six crates that named
  `wickra-compile-core` with their own `path` + `version = "0.1"` now inherit
  the workspace dependency like every sibling, the fuzz job runs the family's
  pinned `nightly-2026-07-01` rather than a rolling nightly, and the example
  job's `dotnet-version` reads `8.0.x`.

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-backtest 0.1.6.** The engine, its core and its data crate move from
  the `=0.1.5` pin to the release the family is on; the lock follows. A
  cross-repo scan lined the 24 wickra-lib repositories up and the rest of this
  entry is what this one spelled differently: the six crates that named
  `wickra-compile-core` with their own `path` + `version = "0.1"` now inherit
  the workspace dependency like every sibling, the fuzz job runs the family's
  pinned `nightly-2026-07-01` rather than a rolling nightly, and the example
  job's `dotnet-version` reads `8.0.x`.

### Fixed

- **The pinned `uv` bootstrap could not verify its download.**
  `scripts/update-lockfiles.sh` named uv 0.12.14 but kept the release
  checksums of 0.12.13, so `WICKRA_BOOTSTRAP_UV=1` fetched the
  archive and then refused it. The pin and all four checksums now name
  0.12.15, taken from the release's `.sha256` files.

## [0.1.1] - 2026-09-15

### Fixed

- **The Go module mirror is usable.** The v0.1.0 mirror carried a `go.mod`
  naming the in-repo path `github.com/wickra-lib/wickra-compile/bindings/go`,
  so `go get github.com/wickra-lib/wickra-compile-go` refused it and
  pkg.go.dev could not index it. The binding, its README and the Go example
  now name the standalone module path, as every released sibling does; the
  next mirror release is the first one Go can fetch.

## [0.1.0] - 2026-09-14

### Fixed

- **The generated `no_std` project could not build.** Its Cargo template
  declared `wickra-backtest`, a std crate (rayon, crossbeam, the loaders), for
  a `thumbv*` target, and the nightly cross-compile smoke had failed on `can't
  find crate for std` since it was first scheduled. The no_std artifact embeds
  the spec text and parses nothing, so its project now depends on nothing at
  all, is allocator-free (`&'static str`, a length and a pointer for a C
  caller) and carries the `#[panic_handler]` a static library for bare metal
  has to provide. A generated project also declares its own `[workspace]`, so
  one written inside another workspace tree is not claimed by it. Both the
  wasm and the binary projects take `wickra-backtest` from crates.io
  (`0.1.5`) instead of git. The golden manifests are re-blessed for the new
  templates; all three targets cross-compile for real.
- **Canonical JSON round-trips exactly.** The fuzz target over the
  canonicaliser -- which the family-level CI runs for the first time -- found a
  number the canonical form printed as `-9.299999999999999e+30` and re-parsed
  as `-9.3e+30`: serde_json's default float parser is fast and may be a ULP
  off, so a spec hash could depend on which neighbour the parser landed on.
  `float_roundtrip` is on; the canonical form is a fixed point again and the
  golden hashes are unchanged.
- **Operating-mode equivalence is tested in the core and in every binding.**
  The manifest a dry run describes must be the manifest a real build builds:
  `operating_modes.rs` compiles the no_std project for real (no dependencies,
  seconds, the `thumbv7em-none-eabihf` target only) and requires the built
  artifact's manifest to equal the dry-run one and the blessed golden; each
  binding that can reach `cargo` checks the same at its own boundary, and the
  WASM build, which carries no toolchain, checks that a spec in any key order
  yields the same manifest. The C suite (`examples/c/golden_test.c`, wired into
  ctest with a CMake-globbed spec list) checks golden parity and the real
  build without a JSON library. The golden tests fail on a missing corpus
  instead of skipping.
- **The binding crates carry the family's names.** `compile-c`, `compile-node`,
  `compile-python` and `compile-wasm` are `wickra-compile-c`,
  `wickra-compile-node`, `wickra-compile-python` and `wickra-compile-wasm`;
  the wasm module is `wickra_compile_wasm.js`.
- **A C++ hull.** `bindings/c/include/wickra_compile.hpp` -- header-only
  C++17, owns the handle, runs the length protocol, returns artifact bytes as
  a vector, turns a negative return into an exception -- ships beside the C
  header and in the release archive; `examples/c/compile.cpp` builds against
  it.
- **Every dependency comes from crates.io, and the engine pin is exact.**
  `wickra-backtest` was a git dependency, which `cargo publish` refuses; it is
  the registry crate at `=0.1.5`, as the released siblings pin it, and
  `deny.toml` no longer allows git sources. `examples/rust` is a workspace
  member and `examples/node` installs the binding from the checkout rather
  than an unpublished registry version.
- **The release front in the family shape.** The tag guard, the version gate,
  idempotent publishing of both crates with CycloneDX SBOMs, the C ABI
  archives with the header and the hull, a Maven Central deploy that skips a
  version already on Central and waits as long as Central takes, the jar
  uploaded for the provenance job to attest, provenance over the nupkg, jar
  and C ABI archives, the Go mirror that builds before it pushes, and a
  `workflow_dispatch` that publishes nothing. The pom carries the release
  profile (sources, javadoc, GPG, the publishing plugin), `<scm>` and
  `<developers>` Central requires.
- **The Python 3.9 CI row runs without pytest.** pytest 9.x requires 3.10, so
  that row could only pin 8.4.2, below the fix for GHSA-6w46-j5rx-g56g with no
  backport. The 3.9 lock carries maturin only, and the row runs the same test
  modules through `bindings/python/tests/run_without_pytest.py`; 3.10 and up
  run them under pytest as before.
- **The R package builds the family way.** `configure` downloads the C ABI
  release archive (or builds it from the tag's source on r-universe's
  WebAssembly image), `configure.win` picks the architecture from
  `R.version$arch`, the exported functions carry generated `man/` pages, a
  shipped smoke test runs inside the tarball, `.Rbuildignore` is regex-safe,
  and `DESCRIPTION` states the R floor.
- CI in the family shape: the binding-surface, links and semver jobs, the
  wheel container smoke, osv-scanner, an Examples job that holds every example
  to the version line, a WASM demo page (`examples/wasm/compile.html`) whose
  module is parse-checked, the four fuzz targets run for a short smoke, the
  bare-metal target installed wherever the operating-mode test builds, CodeQL
  over C#, Java and C/C++ with a config that keeps generated code out,
  timeouts on every job, patch-level pins, Dependabot over every manifest (the
  fuzz crate and the Go and Node examples included), the five
  repository-check scripts, `update-lockfiles.sh`, the detailed issue and PR
  templates, actionlint, CodSpeed with `criterion` aliased to it, zizmor's
  `self-repository` policy, and docs.rs metadata on both crates.
- Licence texts travel with every published package (`LICENSES/`, copies in
  each crate and the Python and npm packages; the binding READMEs link the
  texts absolutely); the README opens with the quickstart, gains the
  ecosystem list and states the toolchain floors the manifests declare;
  `SECURITY.md` names the first release.
- **The core crate carried a name the release could not upload.**
  `compile-core` is outside the org's crates.io token scope, which creates new
  crates under the `wickra-` prefix only; `cargo publish` on it returns 403 at
  upload while `--dry-run` passes, and because the publish jobs run in
  parallel the release would have landed on PyPI, npm, NuGet, Maven Central
  and the Go mirror without ever reaching crates.io. The core is now
  `wickra-compile-core`, the shape of every released sibling. The directory
  keeps its name; only the package and the `wickra_compile_core` path moved.
  The same audit ran across the family (xray paid for this with its first
  tag).

- **`release.yml` copied the CLI's SBOM from a directory that does not
  exist.** It read `crates/synth-cli/wickra-compile.cdx.json`, a path carried
  over from the repository it was templated from; the crate lives in
  `crates/compile-cli/`. The `cp` sits after both uploads, so the job would
  have failed with the crates already published and no `.crate` or SBOM
  attached to the GitHub Release.

### Added

- Repository scaffold: governance, supply-chain configuration (`deny.toml`,
  `lychee.toml`, `osv-scanner.toml`, `repo-metadata.toml`), the Rust workspace
  (`wickra-compile-core`, `compile-cli`, `compile-bench`) with the language-binding
  crates, and the `wickra-backtest` git dependency (the `StrategySpec` source of
  truth embedded into generated projects).
- `wickra-compile-core`: the codegen library — the `CompileSpec` model, canonical JSON,
  the codegen templates, spec/project hashing, the deterministic `Manifest`, and
  the optional `cargo` build driver behind the `build` feature.
- `wickra-compile` CLI: load a spec, override `--target` / `--opt` / `--mcu`,
  and `--manifest` / `--dry-run` / build.
- Ten language bindings — Rust, Python, Node.js and WASM natively, plus C, C++,
  C#, Go, Java and R over the C ABI hub — each forwarding `command_json`
  verbatim so the manifest is byte-identical everywhere.
- Golden corpus: candle data, canonical `CompileSpec`s and blessed `Manifest`
  JSON under `golden/`, with a cross-language conformance test.
- Tests: conformance, golden, canonical-determinism and proptest suites; a
  detached `fuzz` workspace (spec parse, canonical hash, codegen, target parse);
  Criterion micro-benchmarks in `compile-bench`.
- Runnable examples for all ten languages under `examples/`.
- CI/CD: `ci.yml` (fmt, clippy on both feature sets, the 3-OS × 2-feature test
  matrix, MSRV, cargo-deny, CLI smoke, C ABI, the ten bindings, coverage,
  codegen-golden, and a schedule-gated build-targets smoke), plus CodeQL,
  Scorecard, zizmor, link-check, nightly benchmark, metadata audit, and a
  release workflow.
- Documentation: `docs/ARCHITECTURE.md`, `COMPILESPEC.md`, `TARGETS.md`,
  `DETERMINISM.md`, `TEMPLATES.md`, `Cookbook.md`, per-binding READMEs, and
  measured `BENCHMARKS.md` figures.

[Unreleased]: https://github.com/wickra-lib/wickra-compile/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-compile/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-compile/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-compile/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-compile/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-compile/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/wickra-lib/wickra-compile/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-compile/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-compile/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-compile/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-compile/releases/tag/v0.1.0
