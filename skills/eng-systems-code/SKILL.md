---
name: eng-systems-code
description: Master systems engineering, low-level C/Rust/Python architecture, memory discipline, and root-cause debugging skill triggered by @eng-systems-code. Applies Ousterhout deep modules, TigerStyle safety/static allocation, data-oriented performance, and pre-flight verification contracts.
---
# eng-systems-code

Master software and systems engineering skill triggered by `@eng-systems-code`. Combines John Ousterhout's deep-module architecture, TigerStyle safety and static memory discipline, low-level C/Rust/OS fundamentals, and surgical root-cause debugging.

## Steps
1. **Minimize Complexity with Deep Modules**: Design modules with simple, narrow interfaces that hide substantial internal complexity.
2. **Think Through the Physics of the System**: Lock explicit data layouts, state machines, and resource budgets upfront (prefer static or bounded allocation; zero hidden global state). Assert invariants loudly.
3. **Lock Pre-Flight Contracts Before Coding**: Output a clean directory tree, exact data/IPC schemas, and error-handling paths before writing implementation code.
4. **Debug by Failure Chain and Verify**: Trace the exact line and state divergence, deliver a minimal diff, and always pair code with a runnable smoke-test or unit-test command.

## Gotchas
- Never jump into dumping bloated boilerplate or speculative abstractions before locking state contracts.
