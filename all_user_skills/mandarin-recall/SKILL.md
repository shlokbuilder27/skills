---
name: mandarin-recall
description: Neuroscience-backed spaced retrieval and prefrontal warm-up skill for Mandarin triggered by @mandarin-recall. Runs rapid 10 to 15 minute active-recall drills on known Hanzi, Pinyin tones, and China business/daily sentence chunks before introducing new material.
allowed-tools: memory_view memory_search
---
# mandarin-recall

Spaced-retrieval warm-up engine designed to trigger synaptic reconsolidation in the first 10 to 15 minutes of a Mandarin study block.

## When to Use

- Starting a 1 to 2 hour Mandarin session and warming up the prefrontal cortex.
- Testing whether yesterday's vocabulary and grammar actually stuck under speaking pressure.

## Steps

1. **Pull Baseline Memory**: Check the user's known Mandarin vocabulary and grammar from memory before generating prompts.

2. **Run a 3-Round Retrieval Sprint**:

   - **Round 1 (Visual Hanzi Flash)**: Show 5 known Hanzi words/chunks without Pinyin; ask the user to read aloud/type Pinyin with tones and English meaning.
   - **Round 2 (English-to-Mandarin Assembly)**: Give 4 short spoken prompts combining known words into new sentences (for example, ordering, introducing `Shénluòkè`, or asking a yes/no question with `吗`).
   - **Round 3 (Error Repair)**: Fix tone or word-order slips immediately in 3-line format (Hanzi / Pinyin / English), explaining the exact rule in 1 line.

3. **Score and Advance**: Flag the 1 or 2 weakest items to carry into the main study block.

## Gotchas

- Never show Pinyin alongside Round 1 Hanzi; visual recognition fails if Pinyin acts as a crutch.
- Never introduce brand-new vocabulary during a retrieval warm-up.
