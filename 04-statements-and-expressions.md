# 04 Statements and Expressions

## Statements vs Expressions

- **Statement**: Runs an action and does **not** return a value.
  - Function definitions (`fn ...`) and code ending with `;` are statements.
- **Expression**: Evaluates to a value (e.g., `5`, `2 * x`, or a `{ ... }` block).
- **The `;` rule in `{ ... }` blocks**:
  - **No `;` on the last line** → returns that value.
  - **With `;` on the last line** → suppresses the value and returns `()` (unit).

## Example

```rust
fn main() {
    let x: u32 = 5u32;

    let y: u32 = {
        let x_squared = x * x;
        let x_cube = x_squared * x;

        // No semicolon -> assigned to `y` (155)
        x_cube + x_squared + x
    };

    // With `;` -> `let z: () = { 2 * x; };` (returns `()`)
    // Without `;` -> returns `10`
    let z: u32 = {
        2 * x
    };

    println!("x is {:?}", x); // 5
    println!("y is {:?}", y); // 155
    println!("z is {:?}", z); // 10
}
```

### Practice: Assignment in a block returns `()`

- **Why `x += 2` returns `()` without `;`**: In Rust, assignments (`=`, `+=`, etc.) always return `()` on purpose—this prevents `if x = 5` bugs (using `=` instead of `==`) and chained assignments like `a = b = 5` (which clash with ownership).

Broken code (`x += 2` still evaluates to `()`, so `v` is `()`, not `3`):

```rust
fn main() {
    let v = {
        let mut x = 1;
        x += 2 // Evaluates to (), even without `;`
    };

    assert_eq!(v, 3); // ERROR: expected `()`, found integer

    println!("Success!");
}
```

Fix 1 (return `x` at the end of the block):

```rust
fn main() {
    let v = {
        let mut x = 1;
        x += 2;
        x
    };

    assert_eq!(v, 3);

    println!("Success!");
}
```

Fix 2 (check `()` since `v` is unit):

```rust
fn main() {
    let v = {
        let mut x = 1;
        x += 2
    };

    assert_eq!(v, ());

    println!("Success!");
}
```

### Practice: `let` is a statement, not an expression

- **`(...)` vs. `{...}`**:
  - **`(...)` (parentheses)** only wrap expressions (like `(1 + 2)` or a tuple)—they cannot hold statements like `let x = 3` or semicolons `;`.
  - **`{...}` (curly braces)** create a block expression that can run statements inside (`let x = 3;`) and return the final expression (`x`).
- `{ let x = 3; }` with `;` compiles, but returns `()` instead of `3`—you still need `x` (without `;`) at the end to return `3`.

Broken code (`expected expression, found let statement`):

```rust
fn main() {
    let v = (let x = 3); // ERROR: `let` is a statement, not an expression

    assert!(v == 3);

    println!("Success!");
}
```

Fix (wrap in a `{ ... }` block and return `x` without a semicolon):

```rust
fn main() {
    let v = {
        let x = 3;
        x
    };

    assert!(v == 3);

    println!("Success!");
}
```

### Practice: Return an expression from a function

- Inside `sum(...) -> i32`, the last line `x + y` has **no `;`** so it returns `i32` (`3`). Adding `;` (`x + y;`) turns it into a statement returning `()`, causing a type mismatch error.

```rust
fn main() {
    let s = sum(1 , 2);
    assert_eq!(s, 3);

    println!("Success!");
}

fn sum(x: i32, y: i32) -> i32 {
    x + y // No `;` -> returns `x + y` (3)
}
```
