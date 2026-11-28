---
name: vault-scraper
description: Deep multi-source knowledge scraper and vault builder tuned for Gemini 4 Argon or 3.1 Pro (with optional Gemini 4 Hydrogen/Argon interactive Canvas output). Use when the user gives a keyword, link, image, or text and wants a comprehensive, categorized collection of open-access books, PDFs, wikis, GitHub repos, YouTube videos, Reddit threads, and personal vault materials.
allowed-tools: google youtube drive keep write_to_file execute_bash
---
# vault-scraper

Deep multi-source knowledge harvester for building a topic learning vault. Tuned for Gemini 4 Argon or 3.1 Pro for thorough multi-source research, with optional Gemini 4 Hydrogen or Argon interactive Canvas generation when requested.

## When to Use

- The user drops a keyword (for example, "Power", "Control Theory", "RISC-V"), URL, image, or text snippet and wants a complete learning dossier.
- Gathering downloadable or directly accessible open-access books, PDFs, wikis, GitHub repositories, YouTube lectures, Reddit discussions, and existing Drive/Keep vault notes in one sweep.
- Turning the harvested material into a saved vault Markdown file or an interactive Canvas study explorer.

## Steps

1. **Expand the Seed Input**:

   - If the user gives a keyword, map 3 to 5 core sub-angles (foundational theory, historical context, practical implementation, community critiques).
   - If the user gives a link, image, or text, extract the core entities, authors, and technical terms first.

2. **Run Parallel Multi-Source Sweep**: Execute targeted searches in parallel across all relevant channels:

   - **Books & Open-Access PDFs**: Search Internet Archive, Open Library, Project Gutenberg, arXiv, university lecture notes, and official free PDFs (plus list top canonical paid books with official publisher/summary links).
   - **Wikis & Core References**: Wikipedia, Stanford Encyclopedia of Philosophy, official docs, and technical wikis.
   - **GitHub & Technical Artifacts**: Awesome-lists, open-source implementations, datasets, and codebases.
   - **YouTube Lectures & Breakdowns**: High-signal talks, courses, and deep-dive video essays.
   - **Reddit & Community Discussions**: High-upvote threads, book recommendations, and practitioner critiques.
   - **Personal Vault Check**: Search Drive and Keep for any existing notes or files the user already has on the topic.

3. **Verify Links and Filter Noise**: Browse key landing pages to confirm links are live, directly relevant, and not SEO spam or broken redirects. Keep only high-signal resources.

4. **Synthesize the Knowledge Vault Output**:

   - Default to a clean, categorized Markdown dossier (either presented directly or saved as a `.md` file for large sweeps) with direct clickable links, 1-line "why this matters" notes, and suggested study order.
   - If the user asks for an interactive view or Canvas output, build a self-contained interactive HTML knowledge-vault explorer (filterable by resource type, difficulty, and study status) and display it in Canvas.

## Gotchas

- Only link to legitimate, public, open-access, or official sources; never link to pirated or unauthorized shadow-library downloads.
- Never dump raw unverified search snippets; verify every URL and clearly separate free downloadable PDFs/repos from paid reference books.
- Keep the sweep focused on quality over link bloat: 3 to 6 top picks per category beat 30 mediocre links.
