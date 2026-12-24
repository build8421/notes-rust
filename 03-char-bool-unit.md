# 03 Char, Bool and Unit

## Char

- **Always 4 bytes (32 bits)** — Every `char` takes 4 bytes in memory, whether it's `'a'`, `'中'`, or an emoji like `'🦀'`.
- **Uses single quotes `' '`** — Write a single character with single quotes (`'a'`), not double quotes (`"a"` is a string).
- **Holds Unicode scalar values** — Supports almost every character in Unicode (letters, non-English scripts, symbols, emojis: `U+0000`–`U+D7FF` and `U+E000`–`U+10FFFF`; only invalid surrogate codes are excluded).
- **`std::mem::size_of_val(&x)`** — Returns how many bytes a value uses in memory.

### Practice: Size of a `char` in memory

Broken code (`1` and `3` are UTF-8 byte sizes, not Rust's `char` size):

```rust
use std::mem::size_of_val;

fn main() {
    let c1 = 'a';
    assert_eq!(size_of_val(&c1),1); // ERROR: char is 4 bytes, not 1

    let c2 = '中';
    assert_eq!(size_of_val(&c2),3); // ERROR: char is 4 bytes, not 3

    println!("Success!");
}
```

Fix (every `char` is `4` bytes):

```rust
use std::mem::size_of_val;

fn main() {
    let c1: char = 'a'; // 4 bytes
    assert_eq!(size_of_val(&c1),4);

    let c2: char = '中';
    assert_eq!(size_of_val(&c2),4);

    println!("Success!");
}
```
