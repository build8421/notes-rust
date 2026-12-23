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

---

## Shadowing

- **You can reuse the same variable name with a new `let`** — The new variable hides ("shadows") the old one.
- **Inner shadowing stays inside its block** — Once the `{ ... }` block ends, the outer variable comes back with its old value.
- **Shadowing makes a fresh variable** — It is immutable again unless you add `mut`, and it can have a completely different type (like `i32` -> `&str`).

### Practice: Track shadowed values across scopes

Broken code (`assert_eq!` checks the wrong values):

```rust
// Only modify `assert_eq!` to make `println!` print `42`
fn main() {
    let x: i32 = 5;
    {
        let x = 12;
        assert_eq!(x, 5);  // Wrong: inner `x` is 12 here
    }

    assert_eq!(x, 12);     // Wrong: inner block ended, so `x` is 5 again

    let x = 42;
    println!("{}", x);
}
```

Fix (check `12` inside the block, `5` after the block, then shadow with `42`):

```rust
fn main() {
    let x: i32 = 5;

    {
        let x = 12;
        assert_eq!(x, 12);
    }

    assert_eq!(x, 5);

    let x: i32 = 42;
    println!("{}", x); // Prints "42"
}
```

### Practice: Shadowing + mutability + changing types

Broken code (`let x = x;` makes `x` immutable again, so `x += 3;` fails):

```rust
// Remove a line in the code to make it compile
fn main() {
    let mut x: i32 = 1;
    x = 7;
    // Shadowing and re-binding
    let x = x;
    x += 3; // ERROR: `x` is not mutable anymore

    let y = 4;
    // Shadowing
    let y = "I can also be bound to text!";

    println!("Success!");
}
```

Fix (either remove `let x = x;`, or add `mut` like shown here):

```rust
fn main() {
    let mut x: i32 = 1;
    x = 7; // x = 7
    // Shadowing and re-binding
    let mut x = x; // 7 (add `mut` so it can change again)
    x = x + 3;

    let y: i32 = 4;
    // Shadowing can change the type too (`i32` -> `&str`)
    let y: &str = "I can also be bound to text!";

    println!("Success!");
}
```

---

## Unused Variables

- **Rust warns when a variable is never used** — Your code still compiles and runs, but the compiler shows a warning (`#[warn(unused_variables)]` is on by default).
- **Two ways to silence the warning** — Put `_` in front of the name (like `_x`) for one variable, or add `#[allow(unused_variables)]` above the function.

### Practice: Silence an unused variable warning

Broken code (shows a warning; don't delete `let x = 1`):

```rust
fn main() {
    let x = 1; // Warning: unused variable: `x`
}
```

Fix 1 (prefix the variable name with `_`):

```rust
fn main() {
    let _x = 1;
}
```

Fix 2 (allow unused variables for the whole function):

```rust
#[allow(unused_variables)]
fn main() {
    let x = 1;
}
```

---

## Destructuring

- **Split a tuple into separate variables with `let`** — Write a matching pattern like `let (x, y) = (1, 2);` to unpack each value into its own variable.
- **Add `mut` per variable in the pattern** — Inside `(mut x, y)`, only `x` can change while `y` stays fixed.

### Practice: Destructure a tuple and mutate one variable

Broken code (`x` is immutable by default, so `x += 2;` fails):

```rust
fn main() {
    let (x, y) = (1, 2);
    x += 2; // ERROR: `x` is immutable

    assert_eq!(x, 3);
    assert_eq!(y, 2);

    println!("Success!");
}
```

Fix (mark `x` as `mut` inside the tuple pattern):

```rust
fn main() {
    let (mut x, y) = (1, 2);
    x += 2;

    assert_eq!(x, 3);
    assert_eq!(y, 2);

    println!("Success!");
}
```

---

## Destructuring Assignments

- **Use patterns on the left side of `=` (Rust 1.59+)** — You can unpack tuples, slices/arrays, and structs into already-declared variables without `let`.
- **Use `..` to skip values you don't need** — `(x, ..)` grabs only the first value; `[.., y]` grabs only the last value.

### Practice: Assign into declared variables with patterns

Fill the blanks:

```rust
fn main() {
    let (x, y);
    (x,..) = (3, 4);
    [.., y] = [1, 2];
    assert_eq!([x,y], __);

    println!("Success!");
}
```

Fix (`x` gets `3` from `(3, 4)` and `y` gets `2` from `[1, 2]`):

```rust
fn main() {
    let (x, y);
    (x,..) = (3, 4);
    [.., y] = [1, 2];
    assert_eq!([x,y], [3,2]);

    println!("Success!");
}
```
