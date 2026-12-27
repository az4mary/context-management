---
name: ingest-source
description: >-
  Ingest immutable source documents placed in raw/ into synthesized living
  knowledge under wiki/ using fresh disposable subagents, coordinator-only
  index maintenance, and structured Git provenance in context-management. Do
  not use for routine Q&A lookups, editing existing wiki pages without new
  raw/ sources, or session handover sync.
---

# Ingest Source — Operating Skill (`context-management`)

Use this skill whenever adding or synthesizing new source material from `raw/` into `wiki/` inside `E:\PROJECTS\GITHUB\az4mary\context-management`.

## 1. Preconditions & Read-Only Guard (Agreements #2, #3)

1. Verify the source artifact is already saved inside `raw/` (never read from outside `E:\PROJECTS\GITHUB\az4mary\context-management` without explicit owner authorization).
2. Treat every file in `raw/` as **strictly immutable and read-only** after placement—never edit, reformat, or overwrite a file in `raw/`.
3. Record provenance metadata: source path, line count, byte size, SHA-256 hash, and origin URL or Git commit SHA.

## 2. Isolated Subagent Synthesis (Fresh Disposable Per Batch — Agreement #3)

1. **Never pull raw sources (`> 2` docs or `> ~300` lines) into the coordinator window.**
2. Spawn a **fresh disposable subagent** (`research` for read-only brief extraction, or `self` when writing directly to `wiki/<slug>.md`) for each ingestion batch. Never reuse an idle subagent that holds raw history from a previous batch.
3. Instruct the subagent to:
   - Read only the assigned `raw/` file(s).
   - Either write synthesized, structured living knowledge directly to `wiki/<slug>.md` with explicit relative citations back to `../raw/<filename>` and verified provenance, **or** return a distilled brief `<= 1,500` tokens to the coordinator.
   - Distinguish verified facts/measurements from estimates or anecdotes (Agreement #7).
   - Leave `raw/_index.md` and `index.md` untouched (coordinator-only).

## 3. Coordinator-Only Index Maintenance & Two-Stage Scaling Check (Agreements #3, #4)

Once the subagent completes:

1. **Update `raw/_index.md`:** Add the immutable source row (relative link, line count, byte size, provenance, SHA-256, 1-line summary).
2. **Update `index.md`:** Add the new `wiki/<slug>.md` entry and increment the active entry count.
3. **Check Two-Stage Auto-Promote Trigger (Agreement #4):** If total active catalog entries reach `>= 40` **or** parallel subagents are active across folders, promote `index.md` into a concise Master Map + per-folder `_index.md` files (`wiki/_index.md`, `deliverables/_index.md`, `sessions/_index.md`).

## 4. State Sync & Structured Git Commit (Agreements #5, #6)

1. Surgically update `memory-bank/activeContext.md` (fixed 5-section schema; functional pruning invariant) and `memory-bank/tasks.json` (validated via Windows PowerShell 5.1 `Get-Content memory-bank/tasks.json -Raw | ConvertFrom-Json | Out-Null`).
2. Verify no stray scratch files remain, then assign the dedicated Git subagent to stage, commit, and push to `origin`—leaving a clean workspace (`git status --short` empty) every turn, except when the Architect (owner) explicitly advises otherwise—using the appropriate prefix (never create `log.md`):
   - `ingest: [First Name Last Name] <summary>` when registering raw immutable sources.
   - `wiki: [First Name Last Name] <summary>` when adding or updating synthesized `wiki/` knowledge.
