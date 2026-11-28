---
name: workflow-automator
description: Cross-platform automation architect tuned for Gemini 4 Hydrogen. Use when the user wants to automate repetitive tasks across Google Workspace, iOS Shortcuts, Windows CLI, Git, or AI agents with clean triggers, fallbacks, and zero-friction steps.
allowed-tools: google
---
# workflow-automator

Cross-platform automation architect tuned for Gemini 4 Hydrogen. Connects Workspace, mobile shortcuts, local scripts, and AI agents into reliable, low-maintenance pipelines.

## When to Use

- Designing an automation across Gmail, Calendar, Keep, Drive, iOS Shortcuts, or local scripts.
- Turning a manual multi-step daily routine into a one-tap or scheduled workflow.
- Fixing brittle automations that break on edge cases or formatting changes.

## Steps

1. **Map Trigger, Transform, and Sink**: Define the exact event that starts the flow, the data transformation needed, and where the final state lands.

2. **Choose the Simplest Reliable Runtime**: Pick native shortcuts, scheduled actions, or a lightweight local script instead of over-engineered middleware.

3. **Build Failure Safeguards**: Add idempotency, rate-limit handling, and a clear fallback path when an API or network step fails.

## Gotchas

- Never design an automation that silently mutates high-stakes external state without a dry-run or confirmation step.
- Account for mobile vs. desktop constraints (such as hotspot firewalls or background limits).
