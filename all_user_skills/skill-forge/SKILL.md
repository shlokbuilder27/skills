---
name: skill-forge
description: Universal topic-to-skill-pack factory triggered by @skill-forge. Given any topic and optional historical or expert persona (such as Georges Cuvier for dinosaurs), researches primary domain knowledge and builds and saves a custom mentor persona skill plus 3 to 6 specialized sub-skills for 1 to 2 month deep mastery.
allowed-tools: skills google memory_view memory_search
---
# skill-forge

Universal topic-to-skill-pack factory triggered by `@skill-forge`. Turns any new curiosity (paleobiology, aerospace, acoustics, geopolitics, finance, philosophy) into a complete, research-backed persona mentor plus specialized sub-skills saved directly into your active `@` stack.

## When to Use

- Starting a 1 to 2 month deep-learning sprint on any brand-new topic.
- Turning a historical pioneer or world-class thinker (such as Georges Cuvier, Euler, Ada Lovelace, or Sun Tzu) into a live `@persona` skill paired with specialized domain drill skills.
- Upgrading from generic "normal chatbot Q&A" to a structured, multi-skill mastery engine.

## Steps

1. **Extract Topic, Timeframe, and Persona Seed**: Identify the target subject, the user's 1 to 2 month depth goal, and the requested historical/expert persona (or propose the sharpest 1 to 2 real-world masters if none was named).

2. **Research the Real Domain First**: Run targeted web searches to pull the authentic methodology, primary concepts, key debates, and common misconceptions of that field and persona so the generated skills have real intellectual teeth.

3. **Design the Skill Pack Architecture**: Propose (or build directly when intent is clear):

   - **1 Master Persona Skill** (for example, `@george` for Georges Cuvier): Authentic analytical lens, historical/modern bridge, zero fluff, and Socratic field tests.
   - **3 to 6 Specialized Sub-Skills**: Covering the core pillars of the domain (for example, anatomy/mechanics, primary-source reading, quantitative scaling, debate/critique, and 60-minute synthesis drills).

4. **Validate and Save via `skills:save_skill`**:

   - Check for existing skill name collisions first.
   - Ensure every `SKILL.md` is concise, uses hyphens (no em-dashes or en-dashes), has blank lines before lists, and assigns only genuinely needed `allowed-tools`.

5. **Deliver `@` Usage Guide**: Show how to invoke the new persona and chain the sub-skills for a 1 to 2 month mastery loop.

## Gotchas

- Never create bloated, overlapping skills when 1 persona + 3 to 4 sharp sub-skills cover the whole domain cleanly.
- Always pair historical personas (like Cuvier) with a rule to bridge their classic method with verified modern scientific findings so the user does not learn outdated 1800s errors as fact.
- Never overwrite an existing skill without asking first.
