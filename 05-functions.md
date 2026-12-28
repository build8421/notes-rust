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

---

## Diverging Functions

- **Never return to the caller** — A normal function finishes and goes back to where it was called (returning a value like `-> i32` or `()`). A diverging function never returns at all.
- **Return type is `-> !` (the never type)** — `!` after `->` means "this function never finishes normally," so no value is ever returned.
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
