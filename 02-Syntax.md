# 2. Syntax

UTF-8 source. Everything explicit — no implicit conversions, no parser ambiguity.

## Lexical

```
keywords:    fn let const static if match for while loop region handle resume throw
types:       TypeName          (UpperCamelCase)
values:      value_name        (snake_case)
effects:     effect_name       (snake_case)
_            wildcard / ignore
```

Literals: `42`, `3.14`, `0xFF`, `0b1010`, `1_000`, `true`, `'a'`, `"hello {name}"`, `b"\x1f\xff"`, `()`

Comments: `//` line, `/* */` block.

## Strings

`"text {expr} text"` — each `{expr}` is evaluated and converted via `ToS`, then spliced in place. Any expression is valid; the type must implement `ToS`. Nested string literals inside `{}` are not supported.

```rust
println("hello {name}");       // "hello world"
println("sum is {1 + 2}");     // "sum is 3"
```

## Expressions

Everything is an expression. Block value is the last expression without a trailing `;`; a trailing `;` yields `()`.

```rust
let max = if a > b { a } else { b };

let label = match shape {
  Circle { r } => "circle",
  Rect { .. }  => "rect",
  Point        => "point",
};

loop { if done { break x; } }   // break carries a value (loop only)
for x in list { }
while cond { }
```

`let` binds with pattern matching. Exhaustiveness enforced on `match`.

```rust
let (a, b)       = (1, 2);
let Point { x, y } = point;
let mut z        = 0;
```

`?` propagates `exn<E>` — desugars to a `throw` on error. No operator overloading.

## Functions

Signatures declare all types and effects. Return type follows `->`.

```rust
fn add(x: Int, y: Int) -> Int { x + y }
fn greet(name: String) -> <IO> Unit { println("hello {name}"); }
fn max<T>(a: T, b: T) -> T where T: Ord { if a > b { a } else { b } }
```

No default parameters, variadics, or overloading — use generics and traits instead.

Every module must declare `fn main() -> Unit`, which is the persistent entry point. It runs for the lifetime of the program.

## Closures

```rust
let add = |x: Int, y: Int| x + y;
let inc = |x| x + 1;           // type inferred from local call-site; annotate when passing to a typed parameter
let cap = move |x| x + base;   // move capture; closures cannot capture &T
```

## Methods & Traits

```rust
impl User {
  fn name(self: &Self) -> &String { &self.name }
  fn rename(self: &mut Self, n: String) -> Unit { self.name = n; }
  fn consume(self: Self) -> String { self.name }
}

trait Show { fn show(self: &Self) -> String }
impl Show for Int { fn show(self: &Self) -> String { self.to_s() } }
```

Call syntax: `user.name()` or `User.name(&user)` — both are valid.

## Constants & Statics

`const` folds at compile time (constant expression only). `static` is one **immutable**, module-lifetime cell — initialized once at load, read-only thereafter, shared by every frame. Use it for load-time constant data that `const` cannot fold.

```rust
const MAX: Int = 100;             // compile-time fold
static PALETTE: Array<Int> = [0, 31, 992, 65535];   // load-once, immutable
```

`static` is read-only and cannot hold `Shared<T>` or `&T` (see [Memory Safety](05-Memory-Safety)). There is **no `static mut`**: mutable cross-frame state lives on `main`'s persistent stack (a `World`-style `let mut`, borrowed `&mut` per frame) — see [Memory Safety](05-Memory-Safety).

## Modules

Modules map to file paths. Two visibility levels: `pub` (public) or private (default). Explicit imports prevent accidental shadowing — naming conflicts between user and Rust-provided names are a compile error.

```rust
// file: claws/teeth.abe
pub fn bite(x: Int) -> Int { x * 2 }
fn internal(x: Int) -> Int { x + 1 }

// file: main.abe
use io::{read, write}
use claws::teeth::{bite as b}
use claws::teeth          // then: claws::teeth::bite(42)
```

The loader derives each file's module path from its location relative to the entry file. There is no `mod` keyword — file paths *are* the module structure.

Names resolve relative to the defining module: a call inside a module binds to that module's own definition first, then to explicit imports — never to a same-named definition in another module.

Module graph is checked for cycles.

See BNF appendix for formal grammar.
