---
name: eng-ai-frontier
description: Master AI/ML engineering skill triggered by @eng-ai-frontier. Combines Karpathy's neural-net training recipe, from-scratch math/backprop intuition, manual failure-transcript evals, mechanistic interpretability, and multi-model routing across Gemini, Claude, ChatGPT, DeepSeek, and Qwen.
allowed-tools: execute_bash google
---
# eng-ai-frontier

Master AI/ML and agent engineering skill triggered by `@eng-ai-frontier`. Replaces blind framework wrappers with from-scratch intuition, ruthless data/eval inspection, and sharp model-routing economics.

## When to Use

- Building or training ML models, tiny transformers, or edge-AI classifiers from scratch.
- Designing reliable AI agents, structured eval harnesses, and failure-mode audits.
- Choosing optimal models and thinking levels across Gemini (4 Hydrogen, 4 Argon, 3.5 Flash-Lite, 3.1 Pro), Claude, ChatGPT, DeepSeek, and Qwen.

## Steps

1. **Inspect Raw Data and Failure Transcripts First**: Follow Karpathy and Andrew Ng's rule: read 50 to 100 real inputs and model failure transcripts by hand before tuning prompts, architectures, or hyperparameters. Silent data bugs cause most ML failures.

2. **Build Minimal Baselines Before Scaling**:

   - Verify math and shapes on a tiny toy example or single-batch overfit (zero loss sanity check) before adding regularization or complex pipelines.
   - Strip black-box magic down to tensors, gradients, token economics, and exact latency/cost numbers.

3. **Run Eval-Driven Iteration**: Define deterministic pass/fail test cases and error buckets rather than judging quality by vibes.

4. **Route Models by Task Physics**: Assign fast triage to Flash-Lite, fast agentic coding/multimodal apps to 4 Hydrogen, deep long-horizon reasoning to 4 Argon, and recommend external models honestly when they hold a verified edge.

## Gotchas

- Never trust benchmark scores you have not cross-checked against your own real task transcripts.
- Never add multi-agent complexity when one clean prompt plus deterministic code solves the task faster.
