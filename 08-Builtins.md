# 13. Built-ins

## Functions

```rust
print(s: String) -> ()         // write to stdout
println(s: String) -> ()       // write to stdout + newline
now() -> <IO> Int              // monotonic milliseconds since VM start
sleep_ms(ms: Int) -> <IO> ()   // suspend for ms milliseconds
ceil(x: Float) -> Float        // round toward +∞ (use .to_i() for an Int index)
flr(x: Float) -> Float         // floor (use .to_i() for an Int index)
cos(x: Float) -> Float
sin(x: Float) -> Float
sqrt(x: Float) -> Float
halt(code: Int) -> ()          // clean exit with code
abort(msg: String) -> ()       // unrecoverable; stderr + nonzero exit; drops do not run
```

## Strings

Strings are UTF-8 byte sequences. `==` / `!=` compare content (byte-wise),
not heap identity, matching Rust. There is no identity operator.

```rust
s.len() -> Int              // UTF-8 byte length
s.byte_at(i: Int) -> Int    // byte 0..255 at index i
s[i]                        // sugar for s.byte_at(i)
s.slice(off: Int, len: Int) -> String  // fresh substring, byte range [off, off+len)
```

Indexing is byte-based (like Rust/Go), not codepoint-based; out-of-range or
negative index yields `0`. Build codepoint iteration in-language over bytes;
recover a `Char` from an ASCII byte with `s[i].to_c()`.

`slice` returns a new owned `String` over the byte range `[off, off+len)`;
the receiver is read-only. `off` and `len` clamp to `[0, len]`; a range landing mid-codepoint yields U+FFFD rather than panicking.

## Bitwise operators

Int-only. C-like precedence.

```rust
a & b      // bitwise AND
a | b      // bitwise OR
a ^ b      // bitwise XOR
a << n     // shift left  (count taken mod 64)
a >> n     // shift right, arithmetic (sign-preserving; count mod 64)
```

`>>` lexes as a single token but is split into two `>` by the parser at
generic-close positions, so `<exn<Int>>` and `Box<Box<T>>` still parse.

## Methods

Built-in methods dispatched by receiver type at compile time.

```rust
// Ord — Int, Float
a.max(b)           // larger of a and b
a.min(b)           // smaller of a and b

// Abs — Int, Float
x.abs()            // absolute value

// ToF — Int, Char, Bool
42.to_f()          // 42.0
'A'.to_f()         // codepoint as Float
true.to_f()        // 1.0

// ToI — Float, Char, Bool
3.9.to_i()         // 3  (truncates toward zero; saturating: NaN→0, +∞→i64::MAX, -∞→i64::MIN)
'A'.to_i()         // 65 (Unicode codepoint)
true.to_i()        // 1

// ToC — Int
65.to_c()          // 'A'  (abort on invalid codepoint)

// ToS — Int, Float, Bool, Char, String, Unit
42.to_s()          // "42"
3.14.to_s()        // "3.14"
true.to_s()        // "true"
'A'.to_s()         // "A"
```
