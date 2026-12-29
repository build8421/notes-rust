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

---

## Stack Memory

- **Last in, first out (LIFO)** — Like a stack of plates: you push new data onto the top and pop the top item off first.
- **Known, fixed size required** — All data stored on the stack must have a known, fixed size at compile time (like integers, floats, `char`, `bool`, etc.).
- **Faster than the heap** — Pushing to the stack is faster than allocating on the heap because the location for new data is always at the top of the stack.
- **Unknown-size types keep a pointer on the stack** — Types of unknown size will get allocated to the heap and a pointer to the value is pushed to the stack, because a pointer is fixed size (`usize`).

```rust
fn main() {
    let x: i32 = 5;              // Fixed size -> pushed onto the stack
    let ok: bool = true;         // Fixed size -> pushed on top of `x`
    let s = String::from("hi");  // Text on heap -> fixed-size pointer (`usize`) on stack
}
```

```text
Stack (LIFO — top grows/shrinks)     Heap
+-------------------------------+
| s: ptr (usize), len, cap  ----|----> "hi"
| ok: bool = true               |
| x: i32   = 5                  |
+-------------------------------+
```

- **Function call frames on the stack** — Calling a function pushes its parameters and local variables onto the top of the stack; when it returns, that frame is popped off (LIFO).

```rust
fn main() {
    let x = 42;
    let y = 10;
    let z = add_numbers(x, y);

    println!("The result is {}", z);
}

fn add_numbers(a: i32, b: i32) -> i32 {
    let c = a + b;
    c
}
```

```text
Stack while inside `add_numbers()`:
| add_numbers(): a, b, c | <-- pushed when called; popped on return
|------------------------|
| main():        x, y, z | <-- popped when `main()` ends
+------------------------+
```

---

## Heap Memory

- **No known, fixed size** — Data of no known, fixed size belongs on the heap (like `String` or `Vec`).
- **Allocation returns a pointer** — Allocating data on the heap returns a pointer (an address to the location where the data was allocated), which gets stored on the stack.
- **Allocating on the heap is slower** — Slower than pushing to the stack because the allocator must find a free spot large enough to hold the data.
- **Scattered blocks of different sizes** — Unlike the stack's neat top-to-bottom order, heap items sit in different-sized blocks scattered across separate memory addresses (like `0x0014`, `0x00FE`, `0x0125`).
- **Accessing heap data is also slower** — On the stack, the value sits right in front of you. On the heap, you have to follow a memory address (pointer) first to reach the data:
  - **Stack (`let x = 5;`)**: The number `5` sits directly on the stack — read it right away (**no pointer to follow**).
  - **Normal heap value (`let s = String::from("hello");`)**: The stack only holds the address of `"hello"` (**1 pointer**). Follow that one address and you land straight on `"hello"`.
  - **Nested heap value (`Vec<String>`)**: A list of strings needs **2 pointers** — the first address leads to the list on the heap, and each `String` inside that list holds its own address pointing to its text on the heap.

```rust
fn main() {
    // 1 pointer: `s` on stack -> `"hello, world!"` on heap
    let mut s = String::from("hello");
    s.push_str(", world!");
    println!("{s}");

    // 2 pointers: `v` on stack -> Vec list on heap -> each String -> its text on heap
    let v = vec![String::from("hi"), String::from("rust")];
    println!("{}", v[0]);
}
```

---

## The String Type

- **All types covered so far were fixed size** — Types like integers, floats, `bool`, and `char` have a fixed size known at compile time and live on the stack (while string literals like `"hello"` are hardcoded and cannot change).
- **`String` is mutable** — Unlike a string literal (`&str`), a `String` can be changed in place (when marked `mut`).
- **`String` size can change at runtime** — Its text can grow or shrink while the program runs, so its size is not fixed at compile time.
- **`String` is stored on the stack with a pointer to the heap** — On the stack, a `String` holds three `usize` fields (`ptr`, `len`, `capacity`), taking **24 bytes** (`3 * 8 bytes` on a 64-bit system):
  - **`ptr`**: Pointer to data stored on the heap.
  - **`len`**: Data size in bytes (how much memory the text currently uses).
  - **`capacity`**: Total amount of memory received from the allocator (in bytes).
- **Value of `String` is stored on the heap** — The actual text bytes live on the heap so they can grow or shrink as needed.

```text
let s1 = String::from("hello");

Stack (`s1`: 24 bytes = 3 * 8 bytes)            Heap
+----------+-------+                            +-------+-------+
| name     | value |                            | index | value |
+----------+-------+                            +-------+-------+
| ptr      |   o---|--------------------------->|   0   |   h   |
| len      |   5   |                            |   1   |   e   |
| capacity |   5   |                            |   2   |   l   |
+----------+-------+                            |   3   |   l   |
                                                |   4   |   o   |
                                                +-------+-------+
```

```rust
fn main() {
    let s1 = String::from("hello");
    println!("len = {}, capacity = {}", s1.len(), s1.capacity()); // 5, 5

    let mut s2 = String::from("hello");
    s2.push_str(", world!"); // Size changes at runtime
    println!("{s2} (len = {}, capacity = {})", s2.len(), s2.capacity());
}
```

---

## Copy vs. Move

- **Scalar values with fixed sizes get copied on the stack** — Types with a fixed size (like `i32`, `f64`, `bool`, `char`) are copied automatically when assigned, which is cheap. Both variables stay usable.
- **Dynamically sized data is moved, not copied** — For heap-backed types like `String`, copying the whole heap data automatically would be too expensive, so Rust moves ownership instead.
- **Only the stack data is copied during a move** — On `let s2 = s1;`, `s1`'s stack fields (`ptr`, `len`, `capacity`) are copied into `s2`, **not** the text on the heap.
- **Why `s1` becomes unusable** — If both `s1` and `s2` stayed valid and pointed to the same heap location, it would break the **one owner at a time** rule (and risk freeing the same heap memory twice / dangling pointers). So Rust invalidates `s1` as soon as `s2` takes ownership.
- **How `s1` "disappears" internally (compile time vs. runtime)**:
  - **At compile time (compiler checklist):**
    1. `let s1 = String::from("hello");` → Compiler marks `s1` as **alive** (owns `"hello"`).
    2. `let s2 = s1;` → Compiler marks `s1` as **moved / uninitialized**, and marks `s2` as **alive** (owns `"hello"`). (`drop()` is **not** called on `s1` — otherwise `"hello"` would be freed right away.)
    3. Because `s1` is now marked **moved**:
       - **Reads blocked:** If any line after that touches `s1`, the compiler stops with an error and refuses to build.
       - **Cleanup skipped:** When `}` (end of scope) is reached, the compiler only generates `drop()` for `s2` — not for `s1` — so `"hello"` is freed once.
  - **At runtime:** Nothing wipes `s1`'s old stack bytes in RAM — they are simply ignored as dead bytes (or in optimized builds, the compiler reuses the same slot/registers as `s2` with zero copy), while `"hello"` stays untouched on the heap.

```text
let s1 = String::from("hello");
let s2 = s1; // `s1` moves into `s2` and can no longer be used

Stack                                      Heap
s1 (moved — invalid)
+----------+-------+
| ptr      |   X   |  (used to point to 0, now invalid)
| len      |   5   |
| capacity |   5   |                       +-------+-------+
+----------+-------+                       | index | value |
                                           +-------+-------+
s2 (active owner)                    +---->|   0   |   h   |
+----------+-------+                 |     |   1   |   e   |
| ptr      |   o---|-----------------+     |   2   |   l   |
| len      |   5   |                       |   3   |   l   |
| capacity |   5   |                       |   4   |   o   |
+----------+-------+                       +-------+-------+
```

```rust
fn main() {
    // Copy (fixed size on the stack): both `x` and `y` work
    let x = 5;
    let y = x;
    println!("x = {x}, y = {y}");

    // Move (heap data): ownership moves from `s1` to `s2`
    let s1 = String::from("hello");
    let s2 = s1;
    // println!("{s1}"); // ERROR: borrow of moved value: `s1`
    println!("s2 = {s2}");
}
```

---

## Deep Copy

- **Use `.clone()` when you truly want a full copy** — Calling `s1.clone()` makes a **deep copy**: it copies the stack fields *and* duplicates the data in heap memory.
- **Both variables point to separate heap memory** — `s1` and `s2` each own their own heap buffer, so both `s1` and `s2` remain valid and independent.
- **Deep copying is expensive** — It must allocate a new block on the heap and copy every byte of data over, so Rust makes you ask for it explicitly with `.clone()`.

```text
let s1 = String::from("hello");
let s2 = s1.clone();

Stack (`s1`)                  Heap (address A)
+----------+-------+          +-------+-------+
| ptr      |   o---|--------->|   0   |   h   |
| len      |   5   |          |   1   |   e   |
| capacity |   5   |          |   2   |   l   |
+----------+-------+          |   3   |   l   |
                              |   4   |   o   |
                              +-------+-------+

Stack (`s2`)                  Heap (address B — separate copy)
+----------+-------+          +-------+-------+
| ptr      |   o---|--------->|   0   |   h   |
| len      |   5   |          |   1   |   e   |
| capacity |   5   |          |   2   |   l   |
+----------+-------+          |   3   |   l   |
                              |   4   |   o   |
                              +-------+-------+
```

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();

    println!("s1 = {}, s2 = {}", s1, s2); // Both are valid
}
```
