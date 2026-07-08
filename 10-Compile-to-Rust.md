# 16. Compilation to Rust (WIP)

Dev runs in the VM interpreter (simple debug, ~1.3-1.4× CPython). To ship bare-metal (low-end chip, few MB, no OS), transcompile Polka → Rust (`no_std`) and bake from there. Compiler + bytecode are ready; the `no_std` board glue is the remaining WIP.

## Status

`polka-rustc` transpiles a Polka module to standalone Rust (`abrc` for `.pk`, `abrase transpile` for `.abe`). Differential oracle: interpreter = truth, output must match value + heap live-count.

Two backends, per module:

- **Native** — modules without effects compile to plain Rust (registers → locals, `myriad::Heap` for allocation). Covers arithmetic/float/heap/calls/strings/regions and the scalar math builtins. Hot builtins (float math, `Int` conversions, and the `String`/`Bytes` natives — `len`, `byte_at`, `slice`, `to_bytes`, `==`) emit inline Rust rather than a `host.call` indirection.

- **Hybrid** — modules with effects embed the VM, so *every* `.abe` transpiles today, correct by construction. Hybrid still compiles the pure functions to native Rust, leaving only effect/handler code interpreted.

A host embedder supplies its own devices via `impl AotNatives`; the emitted `main` is a `std` verification shim that hardcodes the reference host. `no_std` bare-metal emit awaits board glue (panic handler, entry, output device — the cart allocator is now self-hosted, see below).

## Self-hosted heap

The cart heap — allocation, reference counting, regions — is written in abrase itself, against raw-memory intrinsics gated behind the `<core>` effect (abrase's `unsafe`). The same source runs in the interpreter (the differential oracle) and AOT-compiles to standalone `no_std` Rust, so the runtime heap is self-hosted and pinned by differential fuzzing against the prior hand-written one.

The transpiled heap runs within a few percent of the hand-written Rust heap, so it serves as the production heap, not just a bare-metal fallback. This takes the cart allocator off the `no_std` board-glue list; the VM's own runtime state still needs a `global_allocator` for fully alloc-free bare metal.

## Performance

`-O` AOT vs CPython vs Node, single sample:

| program  | AOT   | CPython | Node (V8) |
|----------|-------|---------|-----------|
| fib(35)  | 0.50s | 1.27s   | 0.12s     |
| ack(3,8) | 0.07s | 0.17s   | 0.05s     |

`pc`-dispatch emits one match arm per basic block (leaders = branch targets, branch fallthrough, `@cart` resume), so LLVM recovers native branch shape: `ack(3,10)` ~1.0s → ~0.30s (~3.4×). Remaining V8 gap = scalar constants still routed through a runtime table, not literals (open, see todo).
