# 03 Char, Bool and Unit

## Char

- **Always 4 bytes (32 bits)** — Every `char` takes 4 bytes in memory, whether it's `'a'`, `'中'`, or an emoji like `'🦀'`.
- **Uses single quotes `' '`** — `'a'` is a `char`; `"a"` is a `&str` string.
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

---

## Bool

- **`bool`** holds `true` or `false` (**1 byte** in memory).

---

## Unit

- **Empty tuple `()` of size `0 bytes`** — Takes zero memory (`size_of_val(&()) == 0`).
- **Used to return "nothing"** — Functions with no `-> ReturnType` automatically return `()`.

### Practice: Function returning unit `()`

Broken code (`implicitly_ret_unit()` returns `()`, which doesn't match `(2, 3)`):

```rust
fn main() {
    let _v: () = ();

    let v = (2, 3);
    assert_eq!(v, implicitly_ret_unit()); // ERROR: expected (i32, i32), found ()

    println!("Success!");
}

fn implicitly_ret_unit() {
    println!("I will return a ()");
}
```

Fix (compare with `_v: ()`, which matches `implicitly_ret_unit()`'s return type):

```rust
fn main() {
    let _v: () = ();

    let v: (i32, i32) = (2, 3);
    assert_eq!(_v, implicitly_ret_unit());

    println!("Success!");
}

fn implicitly_ret_unit() {
    println!("I will return a ()");
}
```

- `_v` and `v` are two completely separate variables (`_` in `_v` is just part of the name to silence unused-variable warnings). A lone `_` (`let _ = ...;`) discards the value without creating a variable.

### Practice: Size of the unit type

Broken code (`()` is not 4 bytes):

```rust
use std::mem::size_of_val;

fn main() {
    let unit: () = ();
    assert!(size_of_val(&unit) == 4); // ERROR: unit is 0 bytes

    println!("Success!");
}
```

Fix (change `4` to `0`):

```rust
use std::mem::size_of_val;

fn main() {
    let unit: () = ();
    assert!(size_of_val(&unit) == 0);

    println!("Success!");
}
```
