# 16. Compilation to Native Code (WIP)

The sandboxing principle — user code may corrupt its own behavior, but cannot threaten embedding — currently relies on _bytecode execution_ within Myriad.

When compiling Abrase to native code (AOT), this protection dissolves:

```rust
Bytecode (safe):
  deo value, 0xE0           // Only way to access VM state
  // User cannot: mov rax, [arbitrary_address]

Native Code (unsafe):
  mov rax, [arbitrary_address]    // Direct memory access
  jmp arbitrary_address           // Direct code jump
  // VM sandbox does not exist
```

Thus opens problem:

1. Read/write arbitrary memory outside its heap
2. Call any function at any address
3. Corrupt embedding's data structures
4. Crash or compromise the host process

_We do not want to compile Myriad runtime into native because of performance, which is the only reason we compile to native_.

## Relation to Bytecode Safety

Even bytecode loaded from disk can be corrupted or hand-modified. A capability system thus applies to **both** bytecode and native code:

- **Bytecode + Myriad VM:** Device ports are already capability-gated (embedding decides which devices are available)
- **Native Code:** Compiler injects explicit checks; manifest is the capability declaration

## Status

Deferred to AOT implementation. Current focus: Myriad VM bytecode execution.
