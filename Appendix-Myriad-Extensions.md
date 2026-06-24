# Myriad Extensions

Anything beyond the compute core (`Appendix-Myriad-Runtime-Spec.md`) and the standard environment (`Appendix-Myriad-Standard-Environment.md`) is an extension. State slots, graphics, audio, input, networking, storage — each is its own spec.

A host registers imports through `register_native(name, fn)` + `register_host_fn(decl)`; an unregistered name fails load with `unresolved import: <name>`. This contract is execution-mode-agnostic: an AOT-transpiled binary is also a host and binds the same registry (the native set is host-defined, never part of the core), so a cart's importable set is identical interpreted or compiled.

An extension that introduces effects allocates its `effect_id`s in `0xFF00`–`0xFFFE`; collisions between extensions a cart depends on are the extension specs' problem to resolve.

A portable extension is defined by a separate spec fixing a namespace, signatures, and rc / lifetime rules. Carts that touch no extension run on a bare core + standard environment host.
