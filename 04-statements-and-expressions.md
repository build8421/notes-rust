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
