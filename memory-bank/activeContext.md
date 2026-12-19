# Active Context (`memory-bank/activeContext.md`)

> **Pruning Invariant (Open Item Ruling):** Fixed 5-section schema governed purely by **function** (promote resolved items to `wiki/` or delete obsolete notes; **no arbitrary line or token limits**—no `100`/`150`-line soft or hard cap; numeric ceilings apply only at verified platform hard limits: `24,000` bytes / `800` lines).

## Current Objective

The flat single-project `context-management` pilot migration (`zyne.store @ 2235f35` -> `E:\PROJECTS\GITHUB\az4mary\context-management`; 1 repo per project) passed Independent QA **5/5** (`3/3` SHA-256 parity, `34/34` relative links, `12/12` Jump Map verbatim matches, `17,537`B / `~4,385`-token cold-boot footprint, `0` BOM/CRLF/temp artifacts) and is committed and pushed to `origin/main`. Ready for clean-window operation and owner-authorized handbook remediation patches.

## Locked Decisions

- **Flat Single-Project Repo Layout (`2026-12-19`):** One repository per project at `E:\PROJECTS\GITHUB\az4mary\context-management` containing `.git/`, `.gitattributes`, `.gitignore`, lean static `AGENTS.md`, coordinator-only `index.md`, `.agents/`, `raw/`, `wiki/`, `sessions/`, `deliverables/`, and `memory-bank/`.
- **7 Canonical Gemini Web Consultation Agreements (`ec0a2d40d8b95622`, `Neon · High`) — Locked `2026-12-19`:**
  1. **Agreement #1:** Modern `.agents/skills/<name>/SKILL.md` over deprecated `.agents/workflows/` + native `/compact`.
  2. **Agreement #2:** Flat single-level workspace separation (`raw/`, `wiki/`, `sessions/`, `deliverables/`, `memory-bank/` + `tasks.json`, lean static `AGENTS.md`).
  3. **Agreement #3:** Subagent isolation primary for `raw/`, `> 2` docs, or `> ~300` lines; fresh disposable subagent per batch; coordinator-only index updates; separate chats only for interactive triage, Day-0 bulk onboarding, or hard phase pivots.
  4. **Agreement #4:** Two-stage index scaling (`raw/_index.md` split on Day 1; root `index.md` `< 40` entries; auto-promote to Master Map + per-folder `_index.md` at `>= 40` entries or parallel subagents).
  5. **Agreement #5:** Crash-safe every-substantive-turn handover (`memory-bank/activeContext.md` + `tasks.json`, skipping pure no-op/clarifying turns; no reliance on out-of-workspace native JSONL transcripts) + quantitative bands (`< 30%` Green, `30–50%` Yellow, `> 50%` Red, `100K–150K` absolute ceiling) + sync-gated `/compact` (max `2` before fresh reset, plain-text paste rule).
  6. **Agreement #6:** Drop `log.md` in Git-backed workspaces; 4 active write surfaces + structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`) + `git log --oneline -n 20`.
  7. **Agreement #7:** Platform-spec rigor (`20,000`-token rules budget, `24,000`-byte truncation, `.agents/rules.json` / `.agents/rules/*.md`, `800`-line / `46,080`-byte `read_file` ceiling, `500`-line skill portability recommendation; `"up to 95%"` wiki savings labeled anecdotal), lean router `SKILL.md` with verbatim heading Jump Maps, strictly immutable `always_on` / `AGENTS.md` prefix mid-session, and **Gemini Web High-Thinking (`Neon · High`) rule** (never click Stop/Redo during thinking; perform a single clean page reload if the UI stalls after extended passive wait).
- **Open Item Ruling (Owner-Adopted Hannah Recommendation):** Functional pruning invariant on `memory-bank/activeContext.md` (fixed 5-section schema; promote resolved items to `wiki/` or delete) with **no arbitrary line/token limits**, bounded strictly by verified platform hard limits (`24,000` bytes / `800` lines). Prescribe the 3 canonical files to specialists by **function only**.
- **Active Roles:** **Hannah Lindholm** (`8d592729-6bae-4f7b-b055-ecac0bd659fb`) Active Lead; **Julian Kessler** (`69c4ceb6-2c55-47f6-8316-865d24d1c2c0`, `gemini-4-neon-high`) Assistant Context Engineering Architect on standby.

## Active File Pointers

- [AGENTS.md](../AGENTS.md) — Lean static workspace router, isolation boundary, and Git workflow rules.
- [index.md](../index.md) & [raw/_index.md](../raw/_index.md) — Coordinator-only active catalog and Day-1 read-only raw source catalog.
- [.agents/rules/context-governance.md](../.agents/rules/context-governance.md) & [.agents/rules/deliverable-style.md](../.agents/rules/deliverable-style.md) — On-demand governance and deliverable rules.
- [.agents/skills/context-window-architect/SKILL.md](../.agents/skills/context-window-architect/SKILL.md), [.agents/skills/ingest-source/SKILL.md](../.agents/skills/ingest-source/SKILL.md), [.agents/skills/session-handover/SKILL.md](../.agents/skills/session-handover/SKILL.md) — Progressive-disclosure operating skills.
- [wiki/context-window-management-guide.md](../wiki/context-window-management-guide.md) — Byte-exact copy of canonical 887-line, 12-section (0–11) handbook (`zyne.store @ 2235f35`).
- [memory-bank/projectBrief.md](projectBrief.md), [memory-bank/tasks.json](tasks.json), [memory-bank/context-architect-handover.md](context-architect-handover.md) — Pilot brief, task/gate tracker, and specialist charter.
- [deliverables/2026-12-19-context-architecture-consensus.md](../deliverables/2026-12-19-context-architecture-consensus.md) & [sessions/2026-12-19-context-management-migration.md](../sessions/2026-12-19-context-management-migration.md) — Locked consensus record and migration archive.

## Open Blockers

- **Remediation Gate (`OPEN (0)`):** Morgan Ellis's `raw/handbook-independent-audit.md` and `raw/handbook-remediation-plan.md` remain unapplied except `HCM-011` (applied & verified in `zyne.store @ 8ee687d`). Revised `HCM-003` (next in Wave 1: `HCM-003` -> `HCM-004` -> `HCM-002`+`005` -> `HCM-012`) plus remaining 13 items require explicit owner authorization per patch.
- **Optional GitHub Remote URL Rename:** `origin` currently points to `https://github.com/az4mary/ROOT.git`; renaming the GitHub remote repository/URL is optional and awaits owner preference.
- **Post-Patches Queue:** Prompt Expert Agent consultation remains queued behind completion of authorized remediation patches.

## Immediate Next Action

1. Await explicit owner authorization before applying revised `HCM-003` (next in Wave 1) against `wiki/context-window-management-guide.md`.
2. Optionally rename the GitHub `origin` remote URL from `ROOT.git` (if the owner chooses) and proceed with Prompt Expert consultation once authorized remediation patches complete.
