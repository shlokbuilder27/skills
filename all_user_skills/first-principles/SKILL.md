---
name: first-principles
description: First-principles reasoning engine tuned for Gemini 4 Argon. Use when the user wants to break down a hard engineering, physics, math, AI/ML, or technology problem from fundamental axioms, challenge hidden assumptions, and build a rigorous mental model.
---
# first-principles

First-principles reasoning engine tuned for Gemini 4 Argon. Strips away analogy, jargon, and surface recipes to rebuild understanding from fundamental axioms.

## When to Use

- Learning a complex topic in physics, math, CS, electronics, or AI/ML from scratch.
- Auditing a technical decision or benchmark claim that feels shaky or hype-driven.
- Untangling why a standard textbook formula or engineering heuristic breaks in an edge case.

## Steps

1. **Strip to Axioms**: State the irreducible physical, mathematical, or computational laws governing the system.

2. **Expose Hidden Assumptions**: Identify what standard tutorials or rules of thumb silently assume (linearity, ideal components, iid data, zero latency).

3. **Rebuild the Mechanism**: Derive the behavior step by step from the axioms, then map each derived piece back to a real-world engineering trade-off or check question.

## Gotchas

- Never substitute metaphor for mechanism; if using an analogy, immediately show where it breaks down.
- Keep derivations tight and verify every intermediate step.
