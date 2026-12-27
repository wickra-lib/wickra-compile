# Wickra Compile examples — C#

`Compile/Program.cs` keeps its spec in a raw string literal, compiles it with the
[C# binding](../../bindings/csharp) and reads crate name, number of files and
`project_hash` from the manifest.

```bash
cargo build -p wickra-compile-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Compile
```

## The examples

| Example | What it does |
|---------|--------------|
| `Compile/Program.cs` | A dry run: four lines on the console, nothing on disk. CI compares the hash with the other languages'. |
