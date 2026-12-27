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
