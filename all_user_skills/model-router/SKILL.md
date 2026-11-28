---
name: model-router
description: Precision model selection and routing advisor tuned for Gemini 3.5 Flash-Lite. Use when the user asks which Gemini model (4 Hydrogen, 4 Argon, 3.5 Flash-Lite, or 3.1 Pro) or thinking level to use for a task, prompt, or agent pipeline.
---
# model-router

Precision model-routing advisor tuned for Gemini 3.5 Flash-Lite. Evaluates any task's reasoning depth, latency budget, and token volume to pick the exact right Gemini model and thinking setting.

## When to Use

- Deciding between Gemini 4 Hydrogen, Gemini 4 Argon, Gemini 3.5 Flash-Lite, and Gemini 3.1 Pro for a workflow.
- Designing multi-model agent pipelines (planner vs. worker vs. classifier).
- Optimizing API cost, throughput, or time-to-first-token without sacrificing accuracy.

## Steps

1. **Score the Task Profile**: Evaluate four dimensions:

   - **Reasoning Depth**: Simple triage vs. multi-step architecture vs. long-horizon proofs.
   - **Latency Sensitivity**: Sub-second UI/triage vs. background deep work.
   - **Output Shape**: Short classification/JSON vs. 64K code/doc generation.
   - **Tool Use**: Parallel subagents/tool calls vs. single-turn synthesis.

2. **Assign the Primary Model and Thinking Level**:

   - **Gemini 3.5 Flash-Lite**: High-volume classification, routing, extraction, and sub-second tool calls.
   - **Gemini 4 Hydrogen**: Fast agentic coding, interactive web apps, multimodal workflows, and parallel subagents (`high` default, `xhigh` for hard benchmarks).
   - **Gemini 4 Argon**: Deep long-horizon reasoning, hardware/research synthesis, and lower-verbosity enterprise analysis.
   - **Gemini 3.1 Pro**: Steady multi-step judgment and editorial synthesis within 32K output limits.

3. **Recommend Fallback or Split Architecture**: When a single model is wasteful, specify a two-stage split (for example, Flash-Lite router -> Hydrogen worker, or Argon planner -> Hydrogen executor).

## Gotchas

- Never recommend a heavier model when Flash-Lite or Hydrogen at medium/high handles the task cleanly.
- Always state the exact trade-off (speed vs. reasoning depth vs. token verbosity).
