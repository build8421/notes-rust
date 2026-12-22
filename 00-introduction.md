# 00 Introduction

## Course Goals

What this Rust course covers:

- **Getting familiar with core concepts and syntax** — Variables (`let`, `let mut`), functions, `if`/`loop`, and running projects with Cargo.
- **Data Types & Data Structures** — Basic values (numbers, booleans, text, arrays, tuples) and custom types (`struct`, `enum`).
- **Ownership & Borrowing** — How Rust tracks who owns each value and safely shares references (`&` and `&mut`).
- **Allocating data to memory and accessing data from memory** — Putting data on the stack or heap and reading it safely without a garbage collector.
- **Standard Library** — Built-in tools you use every day: `Option`, `Result`, `Vec`, `String`, `HashMap`, iterators, and I/O.
- **Generics, Traits, Lifetimes, and much more...**
  - **Generics**: Code that works with many types instead of just one.
  - **Traits**: Shared rules/behaviors that different types can implement (like interfaces).
  - **Lifetimes**: Making sure references stay valid as long as you use them.

---

## Why learning Rust?

- **Fastest language after C** — Runs directly as machine code with C-like speed.
- **Rich type system** — Catches wrong types and missing cases (`Option`, `Result`) before your code runs.
- **No garbage collector (faster runtime)** — Rust cleans up memory at compile time instead of pausing while your program runs.
- **Useful compiler output** — The compiler tells you what broke, points right at the line, and often suggests the fix.
- **Memory safety** — Blocks null crashes, dangling pointers, and data races before your code even builds.
- **Most beloved programming language since 2016 (Stack Overflow)** — Top-voted "most loved/admired" language in Stack Overflow surveys since 2016.
- **Fast adoption in various branches** — Used heavily in systems tools, CLIs, web backends, WebAssembly, embedded devices, cloud, and OS code.
