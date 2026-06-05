# 16. Compilation to Native Code (WIP)

The path has been made clear: Abrase will run in VM intrepreter for most of time, for example, developing a video game, writing visualaudios. It's simple to debug and is already 1.3~1.4x better than CPython.

And if we want to ship it to a native bare metal, let's say, a low-end chip with a few MBs memory with no OS. We can then transcompie Polka to rust (`no-std`), and bake it to bare metal from there. This half of work is WIP, but the preparation work is done - compiler, bytecode design are all here.

## Status

Deferred to AOT implementation. Current focus: Myriad VM bytecode execution.
