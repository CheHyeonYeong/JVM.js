# jvm.js

A small Java Virtual Machine experiment written in JavaScript.

The first target is intentionally small: load a simple `.class` file and run basic Java bytecode for loops, integer operations, and console output. This should be enough for examples like star printing before growing the runtime further.

## Current Structure

```text
jvm.js/
  index.html
  style.css
  src/
    parser/
      ClassFileParser.js
  test/
    fixtures/
      Simple.java
```

## Near-Term Scope

- Parse Java `.class` files.
- Extract the `main` method bytecode.
- Implement operand stack and local variables.
- Execute a small instruction set:
  - constants and loads/stores
  - integer arithmetic
  - comparisons and branches
  - `goto`, `iinc`, and `return`
- Add minimal handling for `System.out.print` / `System.out.println`.

## Notes

This repository is still at the early implementation stage. Most files are placeholders until the parser, runtime, and executor are filled in.
