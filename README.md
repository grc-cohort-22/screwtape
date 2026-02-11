# Screwtape Interpreter

Screwtape Interpreter is a compact Java interpreter for a minimal, tape-based language inspired by classic esoteric languages. It parses and executes programs made of a small instruction set, manages a dynamically growing tape of memory cells, and supports looping via bracket matching. The result is a clean demonstration of parsing, control flow, and data structure design in a concise codebase.

## Highlights
- Executes a bytecode-like instruction stream with deterministic, test-driven behavior.
- Implements a doubly linked tape that expands in both directions as the pointer moves.
- Precomputes matching brackets to support fast loop jumps.
- Includes unit tests for core data structures and interpreter behavior.

## How It Works
The interpreter reads a program string and walks it left-to-right using an instruction pointer. A tape pointer tracks the current memory cell. When the instruction pointer encounters a loop boundary, a prebuilt bracket map enables O(1) jumps to the matching bracket.

Instruction set:

| Symbol | Behavior |
|--------|----------|
| `>`    | Move the tape pointer to the next memory cell. |
| `<`    | Move the tape pointer to the previous memory cell. |
| `+`    | Increment the value at the current cell. |
| `-`    | Decrement the value at the current cell. |
| `.`    | Output the character represented by the current cell. |
| `[`    | If the current cell is zero, jump forward to the matching `]`. |
| `]`    | If the current cell is nonzero, jump back to the matching `[`. |

## Sample Usage
Compile and run the included Hello World program:

```bash
javac -cp lib/junit-platform-console-standalone-1.11.4.jar src/*.java
java -cp src ScrewtapeApp helloWorld.st
```

Expected output:

```
Hello, World!
```

## Tests
The project includes unit tests for the tape data structure and interpreter behavior.

```bash
java -jar lib/junit-platform-console-standalone-1.11.4.jar -cp src --scan-class-path
```

## Tech Stack
- Java
- JUnit 5

## Notes for Reviewers
This project focuses on correctness, clarity, and small, composable logic. The interpreter is intentionally minimal but complete, making it a good showcase of data structures, parsing, and control flow in Java.
