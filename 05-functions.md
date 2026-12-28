# 05 Functions

## Functions

- **Block of reusable code** — Performs a specific task using `fn` so you don't repeat the same code.
- **Takes arguments and returns a result** — Accepts typed inputs (parameters), processes them, and returns a value with `-> Type` (or returns `()` unit by default if nothing is specified).

```rust
fn main() {
    let result = add(2, 3);
    println!("result = {result}"); // 5
}

fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

### Practice: Function parameter types and return value

- **Every parameter needs its own type** — In Rust you must write `x: i32, y: i32`; writing `x, y: i32` leaves `x` without a type.
- **No `-> Type` defaults to `()`** — Leaving out `-> i32` makes Rust expect `()`, which triggers `expected (), found i32` on `x + y`.

Broken code (`x` has no type, `-> i32` is missing, and `x + y;` ends with `;`):

```rust
fn main() {
    // Don't modify the following two lines!
    let (x, y) = (1, 2);
    let s = sum(x, y);

    assert_eq!(s, 3);

    println!("Success!");
}

fn sum(x, y: i32) { // ERROR: `x` needs `: i32`, and `-> i32` is missing
    x + y;          // ERROR: `;` suppresses the return value (returns `()`)
}
```

Fix (give `x` its type, add `-> i32`, and remove `;` from `x + y`):

```rust
fn main() {
    // Don't modify the following two lines!
    let (x, y) = (1, 2);
    let s = sum(x, y);

    assert_eq!(s, 3);

    println!("Success!");
}

fn sum(x: i32, y: i32) -> i32 {
    x + y
}
```

### Practice: Fix mismatched return type (`i32` vs `()`)

Broken code (`print` promises `-> i32`, but `println!("Success!");` ends with `;` so it returns `()`):

```rust
fn main() {
    print();
}

// Replace i32 with another type
fn print() -> i32 { // ERROR: expected `i32`, found `()`
    println!("Success!");
}
```

Fix (remove `-> i32` so `print()` defaults to returning `()`; `-> ()` also works):

```rust
fn main() {
    print();
}

// Replace i32 with another type
fn print() {
    println!("Success!");
}
```

---

## Diverging Functions

- **Never return to the caller** — A normal function finishes and goes back to where it was called (returning a value like `-> i32` or `()`). A diverging function never returns at all.
- **Return type is `-> !` (the never type)** — `!` after `->` means "this function never finishes normally," so no value is ever returned.
- **Usable where any type is expected** — Because diverging functions never return, they can be used in places where a value of any type (like `Option<i32>`) is expected.
- **Common examples**:
  - **Panic**: crashing with `panic!("...")`
  - **Looping forever**: an infinite `loop { ... }` with no `break`
  - **Quitting the program**: exiting immediately with `std::process::exit(...)`

```rust
fn fail() -> ! {
    panic!("Something went wrong!");
}

fn run_forever() -> ! {
    loop {}
}

fn quit() -> ! {
    std::process::exit(0);
}
```

### Practice: Diverging function (`never_return`)

Broken code (empty body returns `()`, not `!`; code after `never_return()` triggers an unreachable warning):

```rust
// Solve it in two ways
// DON'T let `println!` work
fn main() {
    never_return();

    println!("Failed!"); // Warning: unreachable statement
}

fn never_return() -> ! { // ERROR: expected `!`, found `()`
    // Implement this function, don't modify the fn signatures
}
```

Fix (exit the process immediately with `std::process::exit(0)` so `println!` never runs):

```rust
// Solve it in two ways
// DON'T let `println!` work
fn main() {
    never_return();

    println!("Failed!");
}

fn never_return() -> ! {
    // Implement this function, don't modify the fn signatures
    std::process::exit(0);
}
```

### Practice: Use a diverging function for any expected type (`never_return_fn`)

Broken code (empty body returns `()`, not `!`):

```rust
fn main() {
    println!("Success!");
}

fn get_option(tp: u8) -> Option<i32> {
    match tp {
        1 => {
            // TODO
        }
        _ => {
            // TODO
        }
    };

    // Rather than returning a None, we use a diverging function instead
    never_return_fn()
}

// IMPLEMENT this function in THREE ways
fn never_return_fn() -> ! { // ERROR: expected `!`, found `()`

}
```

Fix (diverge using any of these three ways inside `never_return_fn`):

```rust
fn main() {
    println!("Success!");
}

fn get_option(tp: u8) -> Option<i32> {
    match tp {
        1 => {
            // TODO
        }
        _ => {
            // TODO
        }
    };

    // Rather than returning a None, we use a diverging function instead
    never_return_fn()
}

// IMPLEMENT this function in THREE ways
fn never_return_fn() -> ! {
    std::process::exit(0); // 1. Exit immediately
    // unimplemented!()    // 2. Panic: not implemented
    // todo!()             // 3. Panic: TODO
}
```

### Practice: Diverging expression in a `match` arm

Fill the blanks:

```rust
fn main() {
    // FILL in the blank
    let b = __;

    let _v = match b {
        true => 1,
        // Diverging functions can also be used in match expression
        false => {
            println!("Success!");
            panic!("we have no value for `false`, but we can panic");
        }
    };

    println!("Exercise Failed if printing out this line!");
}
```

Fix (set `b = false` so `match` prints `"Success!"` and panics before the last `println!`):

```rust
fn main() {
    // FILL in the blank
    let b = false;

    let _v = match b {
        true => 1,
        // Diverging functions can also be used in match expression
        false => {
            println!("Success!");
            panic!("we have no value for `false`, but we can panic");
        }
    };

    println!("Exercise Failed if printing out this line!");
}
```
