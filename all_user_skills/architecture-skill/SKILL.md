---
name: architecture-skill
description: End-to-end 11-stage software engineering and product shipping pipeline from problem hunting to deployment and distribution. Trigger when the user invokes @architecture-skill, asks to build a shippable product like an engineer (not a vibe coder), or wants to take an idea from live user pain points through specs, Two Trios task distribution, lean engineering, testing, deployment, and growth.
---
# Architecture Skill (0-to-10 Engineering Pipeline)

An 11-stage engineering lifecycle designed to take a software utility or product from raw internet pain points to a deployed, tested, and distributable v1 without vibe-coding bloat.

## When to Use

- User triggers `@architecture-skill` or asks to build a shippable, usable product from scratch.
- User wants to transition from ad-hoc prompting to structured engineering specs, lean builds, and real distribution.
- User wants to run one or more stages of the 0-to-10 product lifecycle.

## Core Execution Rules

1. **Stage-Gated Progression:** Never jump straight to writing full-app code in Stage 0-3. Lock each gate before advancing unless the user explicitly asks to skip to a stage.
2. **Scope Ruthlessly (4KB-to-Moon Discipline):** Cut every feature that does not directly solve the core user pain point. Prefer zero-dependency or minimal-dependency architectures, flat state models, and sub-100ms local interactions over heavy frameworks.
3. **Model & Surface Routing (Two Trios):** Explicitly assign work across the user's two execution surfaces:
   - **Trio A (Gemini App - Blueprint, Research & Audit):** Deep research, Socratic grilling, `SPEC.md`/`PLAN.md`/`TASKS.md` authoring, visual/UX taste calibration, and post-build security/architecture review.
   - **Trio B (Antigravity / Local Workspace - Build, Test & Ship):** File scaffolding, incremental task-by-task implementation, automated test execution, local verification, and deployment.
4. **Handoff Artifacts:** Whenever completing Stage 4, always produce copy-ready `SPEC.md`, `PLAN.md`, and `TASKS.md` files structured so a fast execution model in Antigravity can execute one task at a time with explicit verification commands.

## The 11-Stage Pipeline

### Stage 0: Live Problem Hunting
- Search live discussions (Reddit, GitHub Issues, Hacker News, X, niche forums) for recurring complaints where people hack together ugly spreadsheets, manual copy-paste routines, or broken scripts.
- Output 3 concrete, high-pain problems with exact quotes/evidence of people actively struggling, plus why existing tools fail them.

### Stage 1: Deep Research (Asymmetric Knowledge)
- Investigate the technical root causes, edge cases, protocols, APIs, or domain constraints behind the chosen problem that surface-level builders miss.
- Identify existing open-source repos, academic/engineering benchmarks, and hidden failure modes so the architecture solves the real bottleneck.

### Stage 2: Market & Internet Analysis
- Map existing competitors, free workarounds, pricing gaps, and exact user complaints from reviews and threads.
- Define a sharp positioning wedge: one specific persona, one painful workflow, and one clear outcome in under 15 words.

### Stage 3: Socratic Grilling
- Run a focused 5-to-7 question interrogation to stress-test assumptions before writing specs:
  1. Who is the exact first user and how will you reach 10 of them this week?
  2. What is the single core action that delivers value in under 30 seconds?
  3. What happens when inputs are malformed, offline, or at 10x scale?
  4. What can we delete completely from v1 and still solve the core pain?
  5. What is the exact definition of "done" for v1 launch?

### Stage 4: Docs, Specs & Two Trios Work Distribution
- Generate three concrete markdown artifacts for the repository:
  - `SPEC.md`: Problem statement, user flow, strict data/API contracts, non-goals, and failure modes.
  - `PLAN.md`: Directory tree, module boundaries, stack choices (justifying every dependency), and state flow.
  - `TASKS.md`: Atomic, sequential build tasks (Task 1 to Task N). Every task must include exact target files, function signatures, and a terminal verification command.
- Split tasks cleanly between **Gemini App (Design/Audit)** and **Antigravity (Code/Verify)**.

### Stage 5: AI Design & Assets
- Define the visual system before coding UI: typography scale, 3-color palette (background, surface, high-contrast accent), spacing grid, and empty/loading/error states.
- Generate SVG icons, diagrams, or lightweight CSS/HTML layout prototypes directly usable in the codebase without heavy UI libraries.

### Stage 6: Rigorous Engineering (4KB-to-Moon Standard)
- Implement strictly one task at a time from `TASKS.md`.
- Enforce strict input validation, explicit error handling (never silent `catch` blocks), predictable memory/storage bounds, and clean separation between pure logic and I/O.
- Require passing the task's verification command before moving to the next task.

### Stage 7: Taste Calibration
- Audit the working build against high-craft engineering standards:
  - Remove visual clutter, redundant clicks, generic AI copy, and layout shifts.
  - Verify keyboard navigation, mobile responsiveness, instant feedback states, and crisp micro-copy.

### Stage 8: Testing & Security
- Run unit/integration tests covering happy paths, boundary values, and adversarial inputs.
- Perform a security pass: check injection vectors (XSS, SQLi, command injection), exposed secrets, CORS/auth boundaries, rate limits, and dependency vulnerabilities.

### Stage 9: Deploy
- Package for zero-friction deployment (static edge host, lightweight container, single binary, or CLI package).
- Configure environment variables, build checks, custom domain/HTTPS, and smoke-test the live production URL.

### Stage 10: Maintain, SEO & Sell
- Add lightweight telemetry/error logging without bloating bundle size.
- Generate technical SEO fundamentals (semantic HTML, meta/OG tags, sitemap, fast Core Web Vitals) and a concrete launch kit: a "Show HN" / Reddit build-in-public post, a 30-second demo script, and direct outreach templates for the people found in Stage 0.

## Gotchas

- **Trap 1 (Endless Prep):** Spending days in Stages 0-4 without shipping. Keep Stages 0-4 to a single focused session and move to Stage 6 execution quickly.
- **Trap 2 (Over-Engineering v1):** "NASA 4KB RAM" means ruthless efficiency and zero waste, not writing custom assembly when a 50-line Python or TypeScript module solves the problem cleanly.
- **Trap 3 (Mega-Prompts in Antigravity):** Never paste the entire `SPEC.md` into Antigravity and ask it to build everything at once. Feed `TASKS.md` one atomic task at a time.
