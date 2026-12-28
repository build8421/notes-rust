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
