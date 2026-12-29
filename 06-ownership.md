# 06 Ownership

## Ownership Concept

- **Unique to Rust** — Rust's ownership system sets it apart from other programming languages (no garbage collector like Java/Python, and no manual `free()` calls like C/C++).
- **Rules that govern memory management** — Ownership is a set of rules tracking who owns each piece of data in memory and when it gets cleaned up.
- **Enforced at compile time** — The Rust compiler checks these rules before your program ever runs (zero runtime cost).
- **Violating a rule stops compilation** — If any ownership rule is broken, the program won't compile.

```rust
fn main() {
    let s1 = String::from("hello"); // `s1` owns the String
    let s2 = s1;                    // Ownership moves from `s1` to `s2`

    // println!("{s1}");            // ERROR: `s1` no longer owns the value
    println!("{s2}");               // Works: `s2` is the owner now
}
```

---

## Three Rules of Ownership

- **1. Each value in Rust has an owner** — Every value is tied to a variable or data structure that owns it.
- **2. There can only be one owner at a time** — Assigning or passing ownership to something else moves ownership; two variables cannot own the same value at once.
- **3. When the owner goes out of scope, the value will be dropped** — As soon as the owning variable leaves its `{ ... }` block, Rust automatically frees its memory (`drop`).
- **What is an Owner?** — The variable or data structure that holds a value and is responsible for allocating and freeing the memory used to store that data.

```rust
fn main() {
    {
        let s = String::from("rust"); // Rule 1: `s` owns the String
        let s2 = s;                   // Rule 2: only `s2` owns it now (`s` moved)
        println!("{s2}");
    }                                 // Rule 3: `s2` goes out of scope -> value is dropped
}
```

---

## Scope

- **Range where an item is valid** — Scope is the part of a program where a variable or item exists and can be used.
- **Global scope**:
  - Accessible throughout the entire program (e.g., `const` or `static` declared at the top level outside any function).
- **Local scope**:
  - Accessible only within a particular function or `{ ... }` block of code.
  - Not accessible outside that function or block (once the block ends, local variables go out of scope and are dropped).

```rust
const MAX_POINTS: u32 = 100; // Global scope: usable anywhere

fn main() {
    let outer = 10;          // Local to `main`

    {
        let inner = 5;       // Local to this `{ ... }` block
        println!("{MAX_POINTS}, {outer}, {inner}");
    }                        // `inner` goes out of scope here

    // println!("{inner}");  // ERROR: `inner` is not accessible outside its block
}
```

```rust
{                      // s is not valid here, it's not yet declared
    let s = "hello";   // s is valid from this point forward

    // do stuff with s
}                      // this scope is now over, and s is no longer valid
```

- **Validity window & general rule**:
  - When a variable (`s`) comes into scope, it is valid and remains valid until it goes out of scope.
  - **General rule**: Scope ends where the block of code ends (curly brackets `{ ... }`).

---

## Memory

- **Stores data and instructions** — Computer component that holds data and instructions for the processor (CPU) to execute.
- **Random Access Memory (RAM) is volatile** — When power is turned off, all contents stored in RAM are lost.
- **Two runtime regions in RAM** — Programs use two memory regions while running: **Stack memory** and **Heap memory**.

```rust
fn main() {
    let n = 5;                    // Fixed size -> stored on the stack
    let s = String::from("rust"); // Growable text -> stored on the heap
}
```
