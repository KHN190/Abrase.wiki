# 13. Built-ins

## Functions

```rust
print(s: String) -> ()         // write to stdout
println(s: String) -> ()       // write to stdout + newline
now() -> <IO> Int              // monotonic milliseconds since VM start
sleep_ms(ms: Int) -> <IO> ()   // suspend for ms milliseconds
rand() -> <nondet> Float       // f64 in [0, 1)
srand(seed: Float) -> <nondet> ()
ceil(x: Float) -> Int          // round toward +∞
flr(x: Float) -> Int           // floor
cos(x: Float) -> Float
sin(x: Float) -> Float
sqrt(x: Float) -> Float
halt(code: Int) -> ()          // clean exit with code
abort(msg: String) -> ()       // unrecoverable; stderr + nonzero exit; drops do not run
```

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
3.9.to_i()         // 3  (truncates toward zero)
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
