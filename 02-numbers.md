# 02 Numbers

## Integer Types

- **Signed integer** (`i...`): Can hold both **positive** and **negative** whole numbers (plus `0`).
- **Unsigned integer** (`u...`): Only holds **non-negative** whole numbers (`0` and positive).
- **Length** sets how many bits of memory the number uses—more bits hold bigger numbers.
- **`arch` (`isize` / `usize`)** matches your computer's architecture (`32-bit` or `64-bit`), commonly used for indexing and sizes.

| Length | Signed | Unsigned |
| --- | --- | --- |
| 8-bit | `i8` | `u8` |
| 16-bit | `i16` | `u16` |
| 32-bit | `i32` | `u32` |
| 64-bit | `i64` | `u64` |
| 128-bit | `i128` | `u128` |
| arch | `isize` | `usize` |

---

## Default Types

- **Integers default to `i32`** — Writing `let x = 5;` makes `x` an `i32`.
- **Floats default to `f64`** — Writing `let y = 2.5;` makes `y` an `f64` (Rust has `f32` and `f64`, with `f64` as the default).

```rust
fn main() {
    let a = 5;      // i32 by default
    let b = 2.5;    // f64 by default
    let c: u8 = 10; // explicit u8
}
```

---

## Binary Number System

Positional number breakdown (starting from base 10 to see how base 2 works):

- **Base 10 (decimal)** uses powers of `10` (`10^0`, `10^1`, ...):

| Digit | `4` | `2` |
| --- | --- | --- |
| Place Value | `10^1` | `10^0` |

```text
42 = (4 x 10^1) + (2 x 10^0)
   = (4 x 10)   + (2 x 1)
   = 40 + 2
```

- **Base 2 (binary)** works the same way using powers of `2` (`2^0`, `2^1`, `2^2`, ...) and only digits `0` and `1`—which is how integers are stored in memory bits (like `8-bit` in `u8` / `i8`).
