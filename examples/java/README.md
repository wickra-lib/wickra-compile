# Wickra Compile examples — Java

`Compile.java` needs no build file and no JSON library: it sends a spec as text through
the [Java binding](../../bindings/java) and prints the text that returns.

```bash
cargo build -p wickra-compile-c --release
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Compile.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir="$PWD/target/release" \
     -cp "bindings/java/target/classes:examples/java/out" Compile
```

Windows separates the class path with `;`.

## The examples

| Example | What it does |
|---------|--------------|
| `Compile.java` | Generates nothing on disk; CI checks that its `project_hash` is everybody's. |
