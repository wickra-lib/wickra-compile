# Documentation

From the spec you write to the files that come out:

| Page | Stage |
|------|-------|
| [COMPILESPEC.md](COMPILESPEC.md) | The input: strategy, target, crate name, optimisation |
| [TARGETS.md](TARGETS.md) | WASM, native and `no_std`, and the microcontrollers allowed |
| [TEMPLATES.md](TEMPLATES.md) | The project that is generated, file by file |
| [DETERMINISM.md](DETERMINISM.md) | What the manifest's hashes cover, and what a compiled binary cannot promise |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Where in the code each stage lives |
| [Cookbook.md](Cookbook.md) | Whole runs, from a spec to a deployed artifact |

## Editing the docs

Touching a template changes the hash of every project made from it: such a pull
request re-blesses `golden/expected/` and updates `TEMPLATES.md`. The pages of
[compile.wickra.org](https://compile.wickra.org) are kept in
[wickra-compile-site](https://github.com/wickra-lib/wickra-compile-site).
