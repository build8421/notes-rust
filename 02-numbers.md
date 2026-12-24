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

- **Base 2 (binary)** uses powers of `2` (`2^0`, `2^1`, ..., `2^7`) and only digits `0` and `1` (this is how numbers live in memory bits):

| Bit | `0` | `0` | `1` | `0` | `1` | `0` | `1` | `0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Power | `2^7` | `2^6` | `2^5` | `2^4` | `2^3` | `2^2` | `2^1` | `2^0` |
| Value | `128` | `64` | `32` | `16` | `8` | `4` | `2` | `1` |

```text
42 = (1 x 2^5) + (1 x 2^3) + (1 x 2^1)
   = (1 x 32)  + (1 x 8)   + (1 x 2)
   = 32 + 8 + 2
```

---

## Range of Unsigned Integers

- **Smallest value** = all bits are `0` → **`0`**
- **Largest value** = all bits are `1` → **`2^n - 1`** (where `n` is the number of bits)

| Type | Bits | Min (all `0`s) | Max (all `1`s) |
| --- | --- | --- | --- |
| `u8` | 8-bit | `0` (`00000000`) | `255` (`11111111`) |
| `u16` | 16-bit | `0` (`00000000 00000000`) | `65,535` (`11111111 11111111`) |

---

## Signed Integers (Two's Complement)

Rust stores negative integers using **two's complement**. To turn a positive number negative (like `42` → `-42`):

1. **Start with the positive binary number** (`42`)
2. **Flip every bit** (`0` → `1`, `1` → `0`)
3. **Add `1`**

```text
  42:   0 0 1 0 1 0 1 0
flip:   1 1 0 1 0 1 0 1
 + 1: +               1
-----------------------
 -42:   1 1 0 1 0 1 1 0
```

- Because one bit handles the sign (`0` = positive/zero, `1` = negative), an `n`-bit signed integer goes from **`-2^(n-1)`** to **`2^(n-1) - 1`** (e.g., `i8` is `-128` to `127`).

---

## Integer Ranges

Exact `MIN` and `MAX` values for Rust's fixed-size integer types (also available in code via `Type::MIN` and `Type::MAX`):

### Signed (`i...`)

| Type | Min | Max |
| --- | --- | --- |
| `i8` | `-128` | `127` |
| `i16` | `-32768` | `32767` |
| `i32` | `-2147483648` | `2147483647` |
| `i64` | `-9223372036854775808` | `9223372036854775807` |
| `i128` | `-170141183460469231731687303715884105728` | `170141183460469231731687303715884105727` |

### Unsigned (`u...`)

| Type | Min | Max |
| --- | --- | --- |
| `u8` | `0` | `255` |
| `u16` | `0` | `65535` |
| `u32` | `0` | `4294967295` |
| `u64` | `0` | `18446744073709551615` |
| `u128` | `0` | `340282366920938463463374607431768211455` |

### Practice: Check max values of `i8` and `u8`

Fill the blanks:

```rust
fn main() {
    assert_eq!(i8::MAX, __);
    assert_eq!(u8::MAX, __);

    println!("Success!");
}
```

Fix (`i8` max is `127`, `u8` max is `255`):

```rust
fn main() {
    assert_eq!(i8::MAX, 127);
    assert_eq!(u8::MAX, 255);

    println!("Success!");
}
```

---

## `usize` & `isize`

- **Depends on your CPU architecture** — Size changes based on the machine your code runs on:
  - **32-bit system**: `32-bit` (4 bytes)
  - **64-bit system**: `64-bit` (8 bytes)
- **Pointer-sized integer** — Matches the size of a memory address / one **word** on that platform (`isize` is signed, `usize` is unsigned).

---

## What is a Word?

- **A CPU reads 1 word at a time from memory**, not 1 byte at a time (1 byte = 8 bits).
- **32-bit CPU**: Reads **4 bytes** (`32 bits`) at a time.
- **64-bit CPU**: Reads **8 bytes** (`64 bits`) at a time.
- **`usize` always fits any pointer or offset** — Because it matches the platform's word size, it is guaranteed to be big enough to hold any memory address or offset in a data structure.

```text
32-bit CPU reads 4 bytes (1 word) in one go:

  Address  | Data (1 byte)
  ---------+--------------
  0x0001   | 0000 0001  \
  0x0002   | 0000 0010   | 1 word (4 bytes)
  0x0003   | 0000 0011   | read at once
  0x0004   | 0000 0100  /
  0x0005   | 0000 0101
```

---

## Floating Point

Numbers with decimals (`f32` and `f64`, both signed):

- **`f32`** — 32 bits (single precision).
- **`f64`** — 64 bits (double precision, and Rust's **default** float type).
- **IEEE-754 standard** — Stored using the standard IEEE-754 floating-point format.

### Practice: Check default float type

Fill the blanks:

```rust
fn main() {
    let x = 1_000.000_1; // ?
    let y: f32 = 0.12;   // f32
    let z = 0.01_f64;    // f64

    assert_eq!(type_of(&x), "__".to_string());
    println!("Success!");
}

fn type_of<T>(_: &T) -> String {
    format!("{}", std::any::type_name::<T>())
}
```

Fix (floats without a type default to `f64`):

```rust
fn main() {
    let x: f64 = 1_000.000_1;
    let y: f32 = 0.12;
    let z: f64 = 0.01_f64;

    assert_eq!(type_of(&x), "f64".to_string());
    println!("Success!");
}

fn type_of<T>(_: &T) -> String {
    format!("{}", std::any::type_name::<T>())
}
```

### Practice: Float precision (`0.1 + 0.2 == 0.3`)

- In `f64` (default), `0.1 + 0.2` equals `0.30000000000000004`—slightly off from `0.3` because binary floats can't store `0.1` and `0.2` exactly.
- Using `f32` works here because its lower precision rounds both sides to the same `f32` value.

Broken code (`assertion failed` in `f64`):

```rust
fn main() {
    assert!(0.1+0.2==0.3); // ERROR: 0.1 + 0.2 is 0.30000000000000004 in f64

    println!("Success!");
}
```

Fix 1 (use `_f32` suffixes):

```rust
fn main() {
    assert!(0.1_f32+0.2_f32==0.3_f32);

    println!("Success!");
}
```

Fix 2 (cast to `f32` with `as f32`):

```rust
fn main() {
    assert!(0.1 as f32+0.2 as f32==0.3 as f32);

    println!("Success!");
}
```

---

## Type Inference

- **Rust guesses ("infers") types when you leave them out** — If you don't write `: Type`, the compiler picks the type from how the variable is used (or defaults to `i32` for integers).
- **No mixing integer types directly** — Assigning an `i32` into a `u32` gives a type mismatch error.

### Practice: Fix mismatched integer types

Broken code (`x` is `i32` and `y` is `u32`, so `y = x;` fails):

```rust
// Remove something to make it work
fn main() {
    let x: i32 = 5;
    let mut y: u32 = 5;

    y = x; // ERROR: mismatched types (`u32` vs `i32`)

    let z = 10; // Type of z ?

    println!("Success!");
}
```

Fix (remove `: u32` so Rust infers `y` as `i32`; `z` defaults to `i32`):

```rust
fn main() {
    let x: i32 = 5;
    let mut y = 5; // i32

    y = x;

    let z: i32 = 10; // Type of z is i32

    println!("Success!");
}
```

### Practice: Check a variable's type (`type_of`)

Broken code (`x` defaults to `i32`, so `type_of(&x)` returns `"i32"` instead of `"u32"`):

```rust
// Modify `assert_eq!` to make it work
fn main() {
    let x = 5;
    assert_eq!("u32".to_string(), type_of(&x));

    println!("Success!");
}

// Get the type of given variable, return a string representation of the type, e.g. "i8"
fn type_of<T>(_: &T) -> String {
    format!("{}", std::any::type_name::<T>())
}
```

Fix (give `x` type `u32` as shown in the lesson; changing `"u32"` to `"i32"` in `assert_eq!` also works):

```rust
fn main() {
    let x: u32 = 5;
    assert_eq!("u32".to_string(), type_of(&x));

    println!("Success!");
}

fn type_of<T>(_: &T) -> String {
    format!("{}", std::any::type_name::<T>())
}
```

- `std::any::type_name::<T>()` returns the name of a type as text (like `"i32"` or `"u32"`).

---

## Type Suffixes & Casting (`as`)

- **What `38_u8` means**: It is the number `38` with its type (`u8`) attached directly to the number.
  - Normally `38` defaults to `i32`, so `38_u8` tells Rust right away that this number is a `u8`.
  - The `_` is just for readability (Visual Separator) (`38u8` means the exact same thing; `_` also works inside big numbers like `1_000`).
- **Convert types with `as`**: Rust doesn't auto-convert `u8` into `u16` (`let v: u16 = 38_u8;` gives a type mismatch error). Use `as` to cast it explicitly (`38_u8 as u16`).
- **The number must still fit its suffix type**: `256_u8 as u16` fails (`error: literal out of range for u8`), because `u8` only fits `0..=255`—even though `256` fits in `u16`.

### Practice: Cast a `u8` number to `u16`

Fill the blanks:

```rust
fn main() {
    let v: u16 = 38_u8 as __;

    println!("Success!");
}
```

Fix (cast `38_u8` to `u16` using `as u16`):

```rust
fn main() {
    let v: u16 = 38_u8 as u16;

    println!("Success!");
}
```

---

## Integer Overflow & `checked_add`

- **Overflow** happens when a result is too big for its integer type (like `251 + 8 = 259` in `u8`, whose max is `255`).
- **`checked_add(a, b)`** adds two numbers safely and returns an `Option`:
  - `Some(result)` if the sum fits in that type (e.g., `i16::checked_add(251, 8)` → `Some(259)`).
  - `None` if it overflows (e.g., `u8::checked_add(251, 8)` → `None`).
- **`.unwrap()`** gets the number out of `Some(value)`—and crashes (**panics**) if it gets `None`.

### Practice: Fix integer overflow errors

Broken code (`251 + 8 = 259` overflows `u8`, and `251` doesn't even fit in `i8`):

```rust
// Fix errors and panics to make it work
fn main() {
    let v1 = 251_u8 + 8;                    // ERROR/panic: max for u8 is 255
    let v2 = i8::checked_add(251, 8).unwrap(); // ERROR: max for i8 is 127
    println!("{},{}",v1,v2);
}
```

Fix (switch to bigger types `u16` and `i16` so `259` fits):

```rust
fn main() {
    let v1: u16 = 251_u16 + 8;
    let v2: i16 = i16::checked_add(251, 8).unwrap();
    println!("{},{}",v1,v2); // Prints "259,259"
}
```

---

## Different Number Systems

- **Same type underneath** — `10` (decimal), `0xA` (hex), `0o12` (octal), and `0b1010` (binary) are all the exact same integer (`i32` by default), just written differently—so you can add or compare them freely.
- **`_` is only a visual separator** — `1_024` is `1024`, and `0b1111_1111` is `0b11111111`.

| System | Prefix | Example | Decimal Value |
| --- | --- | --- | --- |
| Decimal (base 10) | *(none)* | `1_024` | `1024` |
| Hex (base 16) | `0x` | `0xff` | `255` |
| Octal (base 8) | `0o` | `0o77` | `63` |
| Binary (base 2) | `0b` | `0b1111_1111` | `255` |

### Practice: Add numbers written in different bases

Broken code (`1579` is the wrong sum):

```rust
// Modify `assert!` to make it work
fn main() {
    let v = 1_024 + 0xff + 0o77 + 0b1111_1111;
    assert!(v == 1579);

    println!("Success!");
}
```

Fix (`1024 + 255 + 63 + 255 = 1597`):

```rust
fn main() {
    let v = 1_024 + 0xff + 0o77 + 0b1111_1111; // 1024 + 255 + 63 + 255
    assert!(v == 1597);

    println!("Success!");
}
```

---

## Range

- **`a..b` (excludes `b`)** — Loops from `a` up to, but not including, `b` (e.g., `-3..2` is `-3, -2, -1, 0, 1`).
- **`a..=b` (includes `b`)** — Loops from `a` all the way through `b` (e.g., `'a'..='z'` includes `'z'`).
- **`c as u8`** — Converts a `char` into its ASCII number (`'a'` is `97`, `'z'` is `122`).

### Practice: Sum a range and print ASCII numbers

Broken code (wrong `sum` check, and prints letters instead of `97`..`122`):

```rust
fn main() {
    let mut sum = 0;
    for i in -3..2 {
        sum += i
    }

    assert!(sum == -3); // ERROR: -3 + -2 + -1 + 0 + 1 = -5

    for c in 'a'..='z' {
        println!("{}",c); // Prints 'a'..'z', not 97..122
    }
}
```

Fix (change `-3` to `-5`, and cast `c as u8`):

```rust
fn main() {
    let mut sum = 0;
    for i in -3..2 {
        sum += i
    }

    assert!(sum == -5);

    for c in 'a'..='z' {
        print!("{} ",c as u8); // Prints 97 98 ... 122
    }
}
```

### Practice: `Range` vs `RangeInclusive`

- `1..5` is shorthand for `std::ops::Range { start: 1, end: 5 }` (excludes `5`).
- `1..=5` is shorthand for `std::ops::RangeInclusive::new(1, 5)` (includes `5`).

Fill the blanks:

```rust
use std::ops::{Range, RangeInclusive};
fn main() {
    assert_eq!((1..__), Range{ start: 1, end: 5 });
    assert_eq!((1..__), RangeInclusive::new(1, 5));

    println!("Success!");
}
```

Fix (use `1..5` for `Range` and `1..=5` for `RangeInclusive`):

```rust
use std::ops::{Range, RangeInclusive};
fn main() {
    assert_eq!((1..5), Range{ start: 1, end: 5 });
    assert_eq!((1..=5), RangeInclusive::new(1, 5));

    println!("Success!");
}
```

---

## Computations

- **Signed vs. unsigned subtraction**: Unsigned types (`u8`) can't hold negative numbers—`1u8 - 2` fails, while `1i8 - 2 == -1` works.
- **Float division precision**: `9.6 / 3.2 == 3.0` fails in `f64` (gives `2.9999999999999996`), so use `f32` (`9.6f32 / 3.2f32 == 3.0f32`).
- **Bitwise & format specifiers**:
  - `&` (AND), `|` (OR), `^` (XOR), `<<` (left shift), `>>` (right shift)
  - `{:04b}` prints 4-bit binary (`0001`, `0111`, `0110`), `{:x}` prints hex (`0x20`)

### Practice: Math, boolean logic, and bitwise ops

Fill the blanks and fix the errors:

```rust
fn main() {
    // Integer addition
    assert!(1u32 + 2 == __);

    // Integer subtraction
    assert!(1i32 - 2 == __);
    assert!(1u8 - 2 == -1); // ERROR: u8 can't be negative

    assert!(3 * 50 == __);

    assert!(9.6 / 3.2 == 3.0); // ERROR in f64

    assert!(24 % 5 == __);
    // Short-circuiting boolean logic
    assert!(true && false == __);
    assert!(true || false == __);
    assert!(!true == __);

    // Bitwise operations
    println!("0011 AND 0101 is {:04b}", 0b0011u32 & 0b0101);
    println!("0011 OR 0101 is {:04b}", 0b0011u32 | 0b0101);
    println!("0011 XOR 0101 is {:04b}", 0b0011u32 ^ 0b0101);
    println!("1 << 5 is {}", 1u32 << 5);
    println!("0x80 >> 2 is 0x{:x}", 0x80u32 >> 2);
}
```

Fix (use `1i8` for negative result, `f32` for exact float division, and fill the values):

```rust
fn main() {
    // Integer addition
    assert!(1u32 + 2 == 3);

    // Integer subtraction
    assert!(1i32 - 2 == -1);
    assert!(1i8 - 2 == -1);

    assert!(3 * 50 == 150);

    assert!(9.6f32 / 3.2f32 == 3.0f32);

    assert!(24 % 5 == 4);
    // Short-circuiting boolean logic
    assert!(true && false == false);
    assert!(true || false == true);
    assert!(!true == false);

    // Bitwise operations
    println!("0011 AND 0101 is {:04b}", 0b0011u32 & 0b0101); // 0001
    println!("0011 OR 0101 is {:04b}", 0b0011u32 | 0b0101);  // 0111
    println!("0011 XOR 0101 is {:04b}", 0b0011u32 ^ 0b0101); // 0110
    println!("1 << 5 is {}", 1u32 << 5);                     // 32
    println!("0x80 >> 2 is 0x{:x}", 0x80u32 >> 2);           // 0x20
}
```

---

## Boolean Logic

- Works with `true` or `false` (or `1` and `0`).
- Three basic operations: **AND** (`&&`), **OR** (`||`), **NOT** (`!`):
  - **AND**: `true` only if **both** inputs are `true`.
  - **OR**: `true` if **at least one** input is `true`.
  - **NOT**: flips the value (`!false` → `true`, `!true` → `false`).

| `A` | `B` | AND (`&&`) | OR (`\|\|`) |
| --- | --- | --- | --- |
| `false` | `false` | `false` | `false` |
| `false` | `true` | `false` | `true` |
| `true` | `false` | `false` | `true` |
| `true` | `true` | `true` | `true` |

---

## Bitwise Operations

- Work on **each individual bit** (`0` or `1`) of a binary number one bit at a time: **AND (`&`)**, **OR (`|`)**, **XOR (`^`)**, and **bit shifting (`<<`, `>>`)**.
- **AND (`&`)**: `1` only when **both** bits are `1`.
- **OR (`|`)**: `1` when **at least one** bit is `1` (`0` only when both are `0`).
- **XOR (`^`)** (*exclusive OR*): `1` when bits are **different**, `0` when they are the **same**.

| `A` | `B` | AND (`&`) | OR (`\|`) | XOR (`^`) |
| --- | --- | --- | --- | --- |
| `0` | `0` | `0` | `0` | `0` |
| `0` | `1` | `0` | `1` | `1` |
| `1` | `0` | `0` | `1` | `1` |
| `1` | `1` | `1` | `1` | `0` |

### Bitwise Shifting (`<<` and `>>`)

- **Left shift (`<<`)** — Slides all bits left (fills empty right spots with `0`). Each step multiplies by `2`.
  - `1 << 5` → `00000001` shifted left 5 times → `00100000` = **`32`** (`1 * 2^5`)
- **Right shift (`>>`)** — Slides all bits right (fills empty left spots with `0` for unsigned numbers). Each step divides by `2`.
  - `0x80 >> 2` (`128 >> 2`) → `10000000` shifted right 2 times → `00100000` = **`0x20` (`32`)** (`128 / 2^2`)

```text
Left shift (1 << 5):
  0 0 0 0 0 0 0 1   (1)
  <-- 5 steps ---
  0 0 1 0 0 0 0 0   (32)

Right shift (0x80 >> 2):
  1 0 0 0 0 0 0 0   (128 / 0x80)
  -- 2 steps -->
  0 0 1 0 0 0 0 0   (32 / 0x20)
```

### Full Adder

- Logic gates combine into a **full adder** circuit: it takes two bits (`A`, `B`) plus a carry-in (`C_in`) and outputs a sum (`S`) and carry-out (`C_out`). This is how CPUs add binary numbers in hardware (the slide shows this built from 9 NAND gates).

```mermaid
flowchart LR
    A(["A"]) --> X1["XOR (A ^ B)"]
    B(["B"]) --> X1
    A --> A1["AND (A & B)"]
    B --> A1

    X1 --> X2["XOR"]
    Cin(["C_in"]) --> X2
    X2 --> S(["S (Sum)"])

    X1 --> A2["AND"]
    Cin --> A2

    A2 --> O1["OR"]
    A1 --> O1
    O1 --> Cout(["C_out (Carry)"])
```

| `A` | `B` | `C_in` | `S` (Sum) | `C_out` (Carry) |
| --- | --- | --- | --- | --- |
| `0` | `0` | `0` | `0` | `0` |
| `0` | `0` | `1` | `1` | `0` |
| `0` | `1` | `0` | `1` | `0` |
| `0` | `1` | `1` | `0` | `1` |
| `1` | `0` | `0` | `1` | `0` |
| `1` | `0` | `1` | `0` | `1` |
| `1` | `1` | `0` | `0` | `1` |
| `1` | `1` | `1` | `1` | `1` |
