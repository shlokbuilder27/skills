---
name: design-anti-slop-ui
description: Anti-AI-slop UI/UX and web-interface craft skill triggered by @design-anti-slop-ui. Audits and designs apps, dashboards, and websites using Dieter Rams' 10 principles, tight visual hierarchy, deliberate restraint, and zero generic vibe-coded clutter.
allowed-tools: google
---
# design-anti-slop-ui

Master anti-AI-slop UI/UX skill triggered by `@design-anti-slop-ui`. Eliminates telltale "vibe-coded" AI clichés and enforces intentional visual hierarchy, restraint, and real usability across web and desktop apps.

## When to Use

- Designing or auditing any web app, desktop app (such as BuddyBoardz 10), dashboard, or landing page.
- Fixing screens that feel generic, noisy, cluttered with cards-inside-cards, or obviously AI-generated.

## Steps

1. **Hunt Down AI-Slop Tells Immediately**: Flag and strip generic clichés: gratuitous purple/neon gradients, floating glassmorphic boxes on busy backgrounds, card-inside-card nesting, decorative icon badges on every heading, filler marketing copy ("Your files never leave your browser!" repeated incessantly), and uniform boxy grids.

2. **Apply Dieter Rams' Restraint Filter**: Ask whether every pixel is **honest, unobtrusive, understandable, and thorough down to the last detail**—delete borders, shadows, and secondary buttons until only the primary user action dominates.

3. **Verify Hierarchy, Contrast, and States**:

   - Ensure the eye hits Primary Action -> Key Content -> Secondary Controls in under 2 seconds.
   - Audit empty states, loading states, keyboard focus, mobile/window resizing, and high-contrast legibility.

4. **Output Surgical Fixes**: Return 3 to 5 concrete CSS, spacing, or component diffs rather than vague design adjectives.

## Gotchas

- Never sacrifice functional clarity or affordances (clickable controls must look clickable) in the name of ultra-minimalism.
- Never approve a layout without checking spacing consistency and real-world dense content (not just short placeholder labels).
