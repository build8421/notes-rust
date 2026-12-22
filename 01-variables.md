# 01 Variables

## Core Concepts

- **Assigned using `let` keyword** — Make variables with `let`. They can't change by default (add `mut` if you want to change the value later).
- **Print to standard output by `print!()` or `println!()`** — Both print text to the screen (`!` means macro). `println!()` adds a new line at the end; `print!()` does not.
- **Scope of a variable is defined by the block of code in which it is declared** — A variable only exists inside the `{ ... }` block where you created it.
- **Function is a named block of code that is reusable** — Write a block once with `fn` and call it by name whenever you need it.
- **Shadowing allows a variable to be re-declared in the same scope with the same name** — Use `let` again with the same name to replace the old variable (you can even change its type, unlike `mut`).

```rust
fn main() {
    // `let` is fixed by default; `mut` lets you change it
    let x = 5;
    let mut count = 1;
    count += 1;

    // `print!()` stays on the same line; `println!()` adds a new line
    print!("count = {count}, ");
    println!("x = {x}");

    // Scope: `inner` only exists inside `{ ... }`
    {
        let inner = 10;
        println!("inside block: {inner}");
    }

    // Shadowing: re-declare `x` in the same scope (can change type too)
    let x = x + 1;      // 6
    let x = "shadowed"; // &str
    println!("shadowed x = {x}");

    // Call a reusable function
    greet("Rust");
}

fn greet(name: &str) {
    println!("Hello, {name}!");
}
```

---

## Binding and Mutability

- **A variable must have a value before you use it** — Reading a variable that has no value gives a compiler **error**.
- **Unused variables only give a warning** — If a variable has no value and you never use it, Rust only warns you (prefix it with `_`, like `_y`, to hide the warning).
- **Use `mut` to mark a variable as mutable** — Variables can't change by default. Add `mut` after `let` when you need to update the value later.

### Practice: Fix uninitialized variable

Broken code:

```rust
fn main() {
    let x: i32; // No value, but used -> ERROR
    let y: i32; // No value, and unused -> Warning only

    assert_eq!(x, 5);
    println!("Success!");
}
```

Fix (`x` needs a value before `assert_eq!`):

```rust
fn main() {
    let x: i32 = 5; // Give `x` a value so it works
    let _y: i32;    // Prefix `_` to silence the unused warning

    assert_eq!(x, 5);
    println!("Success!");
}
```

### Practice: Make a variable mutable

Fill the blanks:

```rust
fn main() {
    let __ __ = 1;
    __ += 2;

    assert_eq!(x, 3);
    println!("Success!");
}
```

Fix (mark `x` as `mut` so it can change):

```rust
fn main() {
    let mut x: i32 = 1;
    x = x + 2; // 3

    assert_eq!(x, 3);
    println!("Success!");
}
```

---

## Scope

- **A scope is the range in your program where a variable is valid** — Inner blocks (`{ ... }`) can see variables from outer blocks, but outer code cannot use variables made inside an inner block.

### Practice: Fix out-of-scope variable

Broken code (`y` only lives inside `{ ... }`):

```rust
fn main() {
    let x: i32 = 10;
    {
        let y: i32 = 5;
        println!("The value of x is {} and value of y is {}", x, y);
    }
    println!("The value of x is {} and value of y is {}", x, y); // ERROR: `y` not in scope
}
```

Fix (move `y` to the outer scope so both `println!` lines can use it):

```rust
fn main() {
    let x: i32 = 10;
    let y: i32 = 5;

    {
        println!("The value of x is {} and value of y is {}", x, y);
    }

    println!("The value of x is {} and value of y is {}", x, y);
}
```

### Practice: Variable inside another function (`define_x`)

Broken code (`x` lives inside `define_x`, so `main` cannot see it):

```rust
fn main() {
    println!("{}, world", x); // ERROR: `x` is not in `main`'s scope
}

fn define_x() {
    let x = "hello";
}
```

Fix (print inside `define_x` where `x` lives, and call `define_x()` from `main`):

```rust
fn main() {
    define_x();
}

fn define_x() {
    let x: &str = "hello";

    println!("{}, world", x);
}
```
