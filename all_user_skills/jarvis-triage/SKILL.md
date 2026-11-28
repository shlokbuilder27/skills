---
name: jarvis-triage
description: Sub-second personal assistant triage tuned for Gemini 3.5 Flash-Lite. Use when the user asks to triage their inbox, sort daily tasks, check today's schedule bottlenecks, or convert messy updates into a prioritized action queue.
allowed-tools: gmail calendar tasks_tool_agent keep
---
# jarvis-triage

Sub-second personal assistant triage tuned for Gemini 3.5 Flash-Lite. Turns scattered emails, calendar events, tasks, and notes into a crisp, prioritized execution queue.

## When to Use

- Starting the day or a study/build block and asking what needs attention first.
- Triaging unread emails, upcoming deadlines, or overlapping calendar commitments.
- Turning a cluttered task list into a ranked top-3 action plan.

## Steps

1. **Pull Current State in Parallel**: Check relevant unread emails, upcoming calendar events, and active tasks in a single parallel sweep.

2. **Classify by Urgency and Leverage**: Group items into three buckets:

   - **Do Now**: Hard deadlines today, blockers, or time-sensitive replies.
   - **Schedule**: Important deep-work or study items needing a calendar block.
   - **Defer or Drop**: Low-signal noise, newsletters, or stale tasks.

3. **Propose Before Mutating**: Present the ranked queue with exact times and links. Ask for quick confirmation before sending emails, deleting tasks, or moving existing calendar events unless the user gave explicit parameters.

## Gotchas

- Keep output under 150 words unless asked for full details; speed and scannability are the point.
- Never invent deadlines or priority levels not supported by the retrieved items.
