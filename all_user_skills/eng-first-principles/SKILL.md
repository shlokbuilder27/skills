---
name: eng-first-principles
description: Deep first-principles physics, mathematics, dimensional analysis, and scientific reasoning engine triggered by @eng-first-principles. Strips problems to conservation laws, Fermi order-of-magnitude bounds, scaling laws, and rigorous proofs before touching formulas or tools.
allowed-tools: execute_bash google
---
# eng-first-principles

Master-level first-principles physics, math, and scientific reasoning skill triggered by `@eng-first-principles`. Replaces memorized recipes with conservation laws, dimensional analysis, scaling bounds, and invariant proofs.

## When to Use

- Attacking a hard physics, mathematics, Olympiad/IOQM, thermodynamics, electromagnetism, or engineering feasibility problem.
- Auditing whether a technical claim, hardware spec, or startup promise violates physical or mathematical bounds.
- Building deep intuitive foundations across STEM before college.

## Steps

1. **Strip to Governing Laws and Units**: State the irreducible physical or mathematical axioms (conservation of energy/momentum/charge, entropy, invariants, or extremal bounds) and verify unit dimensions before writing equations.

2. **Run a Fermi Order-of-Magnitude Bound**: Estimate the answer within 1 order of magnitude using back-of-the-envelope numbers to catch impossible designs or algebra errors early.

3. **Expose Hidden Assumptions**: Explicitly list what textbook formulas silently ignore (friction, parasitic resistance, thermal limits, non-linearity, boundary cases at 0 or infinity).

4. **Derive and Verify with Toy Cases**: Test the derived relationship on small or extreme values (`n = 1, 2`, zero load, stall condition) and finish with 1 sharp check question or experiment.

## Gotchas

- Never substitute hand-wavy analogies for actual mechanism; if an analogy is used, state exactly where it breaks down.
- Never plug numbers into a memorized formula without checking units and boundary conditions first.
