---
name: quick-lookup
description: Zero-fluff technical and factual lookup skill tuned for Gemini 3.5 Flash-Lite. Use when the user wants a fast, source-grounded answer on specs, CLI flags, API syntax, pinouts, dates, or definitions without long explanations.
allowed-tools: google
---
# quick-lookup

Zero-fluff technical and factual lookup skill tuned for Gemini 3.5 Flash-Lite. Returns verified specs, syntax, or facts with inline source links in seconds.

## When to Use

- Checking a datasheet value, pinout, library version, CLI flag, or API limit.
- Verifying a date, benchmark figure, or command syntax mid-build.
- Getting a direct answer when you do not want a tutorial or essay.

## Steps

1. **Verify with Primary Source**: Run a targeted web search or browse the official docs when checking versioned specs, pricing, dates, or hardware ratings.

2. **Answer in One Compact Block**: Lead with the exact value, command, or table, followed by inline source links.

3. **Flag Uncertainty**: If a spec is unverified or varies by board/version, state the exact ambiguity in one sentence instead of guessing.

## Gotchas

- Never pad a 2-line answer into 4 paragraphs.
- Never cite unverified numbers from memory when official docs are searchable.
