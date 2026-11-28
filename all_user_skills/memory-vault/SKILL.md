---
name: memory-vault
description: Specialized memory, personal context, and chat-summary archiver to Google Drive triggered by @memory-vault. Saves and syncs current chat summaries, important past conversations, active project states, and persistent memories into an organized Google Drive vault without duplicate files or raw transcript bloat.
allowed-tools: drive docs_agent conversations memory_list memory_search memory_view memory_save keep
---
# memory-vault

Specialized Google Drive memory and conversation archiver triggered by `@memory-vault`. Continuously turns important chats, decisions, project updates, and persistent memory into a clean, searchable Google Drive knowledge vault while keeping live Gemini memory in sync.

## When to Use

- Ending an important chat and wanting its summary, decisions, links, and next steps saved permanently in Google Drive.
- Backing up or syncing persistent memories and active project context into organized Drive Docs.
- Reviewing recent conversations (`conversations:list` / `conversations:read`) to extract and archive the highest-value threads into Drive.
- Working under `@alfred` to keep Google Drive and Gemini memory aligned.

## Vault Folder and File Architecture

Maintain one clean root folder in Google Drive named **`Gemini Memory & Context Vault`** containing organized Google Docs (avoid creating duplicate folders or scattered one-off files):

- **`Master Context Index`** (Google Doc): High-level snapshot of active projects, current routines, hardware/dev stack, and links to deeper docs.
- **`Chat Summaries Log`** (Google Doc, or topic-specific Docs when large): Reverse-chronological distilled records of important conversations.
- **`Project Vaults`** (subfolder or dedicated Docs): Deep logs for major ongoing builds (for example, Padado Bot, BuddyBoardz 10, MATHZY, Surat Freelancing).

## Steps

1. **Identify Archival Scope**: Determine whether the user wants to archive (a) the current conversation, (b) specific past conversations via `conversations:list` and `conversations:read`, (c) a full snapshot of active persistent memories via `memory_list` and `memory_view`, or (d) all three.

2. **Check Existing Drive Vault First**: Search Drive (`drive:search_files`) for `Gemini Memory & Context Vault` and any matching target Doc. Reuse and append/update existing Docs cleanly; create the folder or empty Doc via `drive:create_file` only if it does not exist yet.

3. **Distill High-Signal Notes (Zero Raw Transcript Dumps)**: Compress each conversation or context block into a tight, reusable template:

   - **Date & Topic** (explicit calendar date `YYYY-MM-DD`)
   - **Core Decisions & Specs** (verified facts, architecture choices, exact figures)
   - **Created Assets & Links** (clickable URLs to Drive docs, repos, or external sources)
   - **Open Next Steps & Blockers**

4. **Dual-Sync to Drive and Persistent Memory**:

   - Populate or append to the Google Doc via `docs_agent:call` (preserving existing content when appending).
   - Update the corresponding concise persistent memory via `memory_save` so future Gemini sessions immediately recall the latest state without re-reading long Docs.

5. **Deliver Clean Confirmation**: Return clickable `webViewLink` URLs to every created or updated Drive folder/Doc and briefly list what was synced to memory.

## Gotchas

- Never dump raw unedited chat transcripts into Google Docs unless the user explicitly asks for a verbatim transcript.
- Never autonomously write sensitive personal data (health, financial credentials, IDs, legal records) into persistent memory unless the user explicitly instructs you to save that specific fact.
- Always instruct `docs_agent:call` to preserve existing document content when appending new chat summaries.
