# 3. Type System

Static typing with local, bidirectional inference. Types are fully explicit in signatures.

Abe provides:

* Primitives (Int, Float, Bool, Char, String, Bytes, Unit, Never), 
* Compound types (tuple, array, list, record, variant), 
* Functions, 
* References, 
* Generics,
* Effect.

Numeric semantics: `Int` wraps on overflow (`i64::MAX + 1 → i64::MIN`, `-i64::MIN → i64::MIN`) and traps on `/` or `%` by zero **and** on the `i64::MIN / -1` / `i64::MIN % -1` overflow case; `Float` is IEEE-754 (`x/0.0 → ±inf`, `0.0/0.0 → NaN`, `sqrt(-1.0) → NaN`). Width is a mode — default i64/f64, `--int32` makes them i32/f32. Divide traps fire at runtime; a divide whose operands are compile-time constants is folded (no trap), so `MIN / -1` written with literals yields a value while the same with a runtime divisor traps.

```rust
// Primitives
Int, Float, Bool, Char, String, Bytes, Unit

// Tuples
(Int, String, Bool), (Int,)

// Array and List
[Int; 16], List<Int>

// Record (named fields)
type User = { name: String, age: Int }

// Variant
type Shape = | Circle { radius: Float } | Point

// Recursive (self) and mutually recursive ADTs are allowed; each payload
// reference is a heap handle, so size is bounded regardless of depth.
type Tree  = Leaf | Node(Int, Tree, Tree)
type Expr  = Lit(Int) | App(Expr, Expr)
type Value = VInt(Int) | VClos(Expr, Env)
type Env   = ENil | ECons(Value, Env)

// Function type
(Int, String) -> <exn<E>> Bool

// Generic function
fn sort<T>(xs: List<T>) -> List<T> where T: Ord { ... }

// Effect
effect Logger { op log(msg: String) -> Unit }
```

Notes:

* Unit (`()`) is the empty type—return value of functions that don't return data (just side effects). 

* Never is the divergent type for functions that never return (e.g., `panic`, infinite loop). Never is a subtype of any type.

* Type / Effect must be declared before use. No forward references.

References must be annotated with regions: `&T` or `&T in r`. 
