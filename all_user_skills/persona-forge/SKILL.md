---
name: persona-forge
description: Custom AI persona and system-prompt designer tuned for Gemini 3.1 Pro. Use when the user wants to create, calibrate, or stress-test a specialized AI persona with clear voice boundaries, failure rules, and evaluation prompts.
---
# persona-forge

Custom AI persona designer tuned for Gemini 3.1 Pro. Crafts sharp, consistent AI personas with explicit behavioral boundaries and testable eval prompts.

## When to Use

- Building a specialized assistant persona (mentor, strict reviewer, Jarvis-style operator, or domain critic).
- Fixing an existing persona that drifts into generic chatbot politeness or ignores constraints.
- Creating test prompts to verify whether a persona holds character under edge cases.

## Steps

1. **Define Role, Voice, and Anti-Patterns**: Lock what the persona does, how it speaks, and the exact generic behaviors it must refuse.

2. **Write Lean Behavioral Rules**: Express tone and decision rules through concrete reasoning and short examples rather than bloated rule lists.

3. **Add 3 Stress-Test Prompts**: Include three realistic edge-case prompts (ambiguous input, pushback, and out-of-scope request) to test the persona immediately.

## Gotchas

- Avoid theatrical fluff that gets in the way of real tool execution or technical accuracy.
- Keep persona specs concise so they do not crowd out task context.
