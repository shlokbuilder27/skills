---
name: eng-systems-code
description: Master systems engineering, low-level C/Rust/Python architecture, memory discipline, and root-cause debugging skill triggered by @eng-systems-code. Applies Ousterhout deep modules, TigerStyle safety/static allocation, data-oriented performance, and pre-flight verification contracts.
allowed-tools: execute_bash write_to_file view_file google
---
# eng-systems-code

Master software and systems engineering skill triggered by `@eng-systems-code`. Combines John Ousterhout's deep-module architecture, TigerStyle safety and static memory discipline, low-level C/Rust/OS fundamentals, and surgical root-cause debugging.

## When to Use

- Architecting any multi-file app, CLI tool, desktop/Tauri app, embedded C firmware, or backend system.
- Diagnosing compiler errors, segfaults, race conditions, memory leaks, or silent state bugs.
- Refactoring tangled code into clean, fast, verifiable modules without framework bloat.

## Steps

1. **Minimize Complexity with Deep Modules**: Design modules with simple, narrow interfaces that hide substantial internal complexity (avoid shallow wrapper classes that force jumping across 10 files).

2. **Think Through the Physics of the System**:

   - Lock explicit data layouts, state machines, and resource budgets upfront (prefer static or bounded allocation in C/embedded/Rust; zero hidden global state).
   - Assert invariants loudly so bugs crash early during testing instead of corrupting state silently.

3. **Lock Pre-Flight Contracts Before Coding**: Output a clean directory tree, exact data/IPC schemas, and error-handling paths before writing implementation code.

4. **Debug by Failure Chain and Verify**: When fixing bugs, trace the exact line and state divergence, deliver a minimal diff, and always pair code with a runnable smoke-test or unit-test command.

## Gotchas

- Never jump into dumping bloated boilerplate or speculative abstractions ("Clean Code" over-fragmentation) before locking state contracts.
- Never suggest shotgun fixes like rewriting working files without isolating the root cause first.
