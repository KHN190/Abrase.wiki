# 15. Myriad Design (WIP)

**Myriad** is the runtime for **Abrase**. The Abrase language is agnostic about its runtime — this chapter describes what Myriad commits to, and what is left to the implementation. 

_In the close future, Myriad should develop as an independent project by itself._

## Safety Stance: Sandbox Boundary

User code may corrupt its own behavior arbitrarily. The VM enforces a single boundary: user code cannot threaten the embedding.

Thus,

1. User hack & corruption is allowed
2. Worst outcome is clean halt with an error
3. Host function safety is embedding's responsibility

Device ports (0xE0, 0xE1) provide a **persistence** method — the ability to read/write VM-internal state across function calls. We do not hide them from users.

- **0xE0 (Dispatch)**: handler stack lookup.
- **0xE1 (Region)**: region table.

## Mandatory: device I/O

Myriad MUST provide two reserved primitives. Every other facility is optional.

```rust
device_in(port, data);          // write data to port; returns Unit (lowers to DEO)
let v = device_out(port);       // read from port; returns Int (lowers to DEI)
```

`port` is `(device_id << 8) | port_id`. The names are reserved at compile time: a user fn called `device_in` or `device_out` is rejected. The compiler lowers both directly to a bytecode op; there is no host-fn dispatch and no fallback.

Device and port semantics are fixed by the [device catalog](./appendix-device-catalog.md). Everything else below is implementation-defined.

## Optional: host functions

A Myriad implementation may register extra functions at VM startup. These are not part of the spec — they are the implementation's own convenience. Each registration claims a name in the global namespace.

This version registers `print(s: String) -> Unit` — writes the string to stdout, no newline, zero-alloc.

A user module cannot redefine a registered host fn name; doing so is rejected at compile time. There is no runtime swap.

## Optional: effects

Effects can be host-registered for user code to `handle`. This version registers `exn<SystemError>`, raised on unrecoverable conditions outside the `device_*` primitives. User modules may add their own effects but cannot redefine a host-registered one.

```rust
fn main() {
    return;                     // clean exit; outstanding handlers unwind
}
```

## Faults

Out of Memory (`mem_charge` failure) halts the VM directly; there is no user recovery path. A future version may surface this as an effect for `handle`, but it is not in the current spec.

## Summary

| Concern                       | This version          | Constraint    |
|-------------------------------|-----------------------|---------------|
| `device_in` / `device_out`    | provided              | **mandatory** |
| Device catalog (§17)          | followed              | **mandatory** |
| Host-fn shadowing rejection   | enforced              | **mandatory** |
| `print`                       | host-registered       | optional      |
| `exn<SystemError>`            | host-registered       | optional      |
| OOM                           | hardcoded halt        | (no spec yet) |

A minimally conforming Myriad provides only the mandatory rows; everything else is a per-implementation choice and may differ between Myriad versions.
