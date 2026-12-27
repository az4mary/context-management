---
name: session-handover
description: >-
  Execute crash-safe every-substantive-turn state synchronization, mandatory
  pre-compaction Git gates, and clean session close or phase-pivot archival in
  context-management without relying on out-of-workspace JSONL transcripts. Do
  not use for ingesting new raw/ sources, running periodic wiki lint audits, or
  routine read-only Q&A turns.
---

# Session Handover & Continuity — Operating Skill (`context-management`)

Use this skill on every substantive turn, before every `/compact`, and at every session close or phase pivot inside `E:\PROJECTS\GITHUB\az4mary\context-management` (Agreement #5). Never rely on native out-of-workspace JSONL transcripts as a crash fallback—in-repo Git state is the sole continuity authority.

## 1. Every-Substantive-Turn Sync (Agreement #5 + Functional Pruning Ruling)

Execute after every substantive turn (any new finding, locked decision, file edit, blocker change, or next-step shift; skip pure no-op or clarifying-question turns):

1. **Update `memory-bank/activeContext.md` surgically** while preserving the **fixed 5-section schema**:
   - `## Current Objective`
   - `## Locked Decisions`
   - `## Active File Pointers`
   - `## Open Blockers`
   - `## Immediate Next Action`
2. **Apply the Functional Pruning Invariant (Owner-Adopted Ruling):** Promote resolved items, stable rules, or finished analyses to `wiki/` (or `sessions/` / `deliverables/`), or delete obsolete notes outright. Do **not** impose arbitrary line or token caps (no `100`/`150`-line soft or hard cap)—govern strictly by function and verified platform hard limits (`24,000` bytes rule preload truncation, `800`-line / `46,080`-byte `read_file` ceiling).
3. **Update `memory-bank/tasks.json`:** Keep milestone statuses, blockers, remediation gate counters, and `compactions_since_reset` accurate and valid JSON. Immediately validate syntax using Windows PowerShell 5.1:
   ```powershell
   Get-Content memory-bank/tasks.json -Raw | ConvertFrom-Json | Out-Null
   ```
   (Must exit `0`.)
4. **Update Specialist Handover (if applicable):** If specialist roles, gates, or canonical asset pointers changed, surgically update `memory-bank/context-architect-handover.md` (or the relevant specialist handover).
5. **Delegate Commit & Push to Dedicated Git Subagent:** Assign a dedicated Git subagent to stage verified changes, commit (`handover: [First Name Last Name] <summary>`), push to `origin`, and confirm `git status --short` is empty (clean workspace every turn), except when the Architect (owner) explicitly advises otherwise (Agreement #6; never create `log.md`).

## 2. Mandatory Pre-Compaction Gate (Before Every `/compact` — Agreement #5)

Never emit `/compact`—and never silently bypass this gate even under read-only/chat-only caller prompts—until all steps succeed:

1. **Check Compaction Counter:** Read `compaction_state.compactions_since_reset` in `memory-bank/tasks.json`. If `>= 2` (or context is in Red Band `> 50%` / `> 100K–150K`, or pivoting phases), **skip `/compact` and force a fresh-chat reset** via Section 3 below.
2. **Clean-Tree Verification:** Run `git status --short` to catch uncommitted edits or stray scratch artifacts.
3. **Externalize Durable State:** Flush all chat-only decisions, exact file paths, SHAs, and next actions into `memory-bank/activeContext.md`, `memory-bank/tasks.json` (validated via `Get-Content memory-bank/tasks.json -Raw | ConvertFrom-Json | Out-Null`), and any relevant `wiki/` or handover files. Assign the dedicated Git subagent to commit (`handover:`), push to `origin`, and verify `git status --short` is empty (except when the Architect/owner explicitly advises otherwise).
   - *Read-Only Caller Exception:* If an explicit read-only constraint prevents writing, surface lossy-compression and dirty-tree risks upfront, run read-only `git status --short`, and require explicit owner approval to either commit first (recommended) or accept the zero-write exception with external backups.
4. **Emit Plain-Text `/compact`:** Output the tailored `DROP:` / `KEEP:` `/compact` command as **plain text** (never inside a fenced code block, which attaches `@[code_block]` instead of firing `/compact`). After the user runs `/compact`, increment `compactions_since_reset` in `memory-bank/tasks.json` on the next substantive turn.

## 3. Session Close / Phase Pivot (Fresh-Chat Reset)

When closing a session, pivoting major phases, hitting Red Band (`> 50%` or `100K–150K`), or reaching `compactions_since_reset == 2`:

1. **Write Cold Archive:** Create `sessions/YYYY-MM-DD-<topic>.md` capturing provenance, verified commit SHAs, key decisions, completed artifacts, and open handoff items.
2. **Update Catalog (Coordinator-Only per Agreement #3):** Register the archive in `index.md` (or `sessions/_index.md` once promoted per Agreement #4).
3. **Reset Compaction State & Sync Memory Bank:** Update `memory-bank/activeContext.md` for the incoming fresh window and reset `compactions_since_reset` to `0` in `memory-bank/tasks.json`.
4. **Delegate Commit & Push:** Assign the dedicated Git subagent to commit with `handover: [First Name Last Name] <summary>`, push to `origin`, and verify `git status --short` is empty (clean workspace every turn, except when the Architect/owner explicitly advises otherwise), then boot a fresh context window.
