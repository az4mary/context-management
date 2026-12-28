# Active Context (`memory-bank/activeContext.md`)

> **Pruning Invariant (Point 8 Owner Ruling):** Fixed 5-section H2 schema governed purely by **function** (promote resolved items to `wiki/` or delete obsolete notes; **no arbitrary line or token limits**—bounded strictly by Antigravity `read_file`'s verified hard ceiling: `800` lines / `46,080` bytes; `24,000` bytes applies strictly to rule files and preloaded `SKILL.md` bodies).

## Current Objective

**Primary Mission (`Architect (Owner)` Mandate `2026-12-28 06:36`):** Stop rushing to archive/reset and deliver ONE **straight, strictly evidence-classified, jointly agreed Hannah + Claire Donovan answer** to the 6 core Context Management questions (`Q1–Q6`): (1) exact contents stored in this chat's context window, (2) what cannot be deleted during controlled compaction, (3) what can be deleted during controlled compaction, (4) exact command to delete each bloat during controlled compaction, (5) exact usage level to trigger controlled compaction, and (6) exact number of controlled compactions before reset and why. **Zero baseless assumptions; every claim must carry an explicit Evidence Tier.** Empirical audit (`raw/2026-12-28-context-bloat-empirical-audit.md`) and Claire's initial review (`raw/2026-12-28-claire-context-bloat-alignment.md`) are archived; `HCM-004` (`raw/2026-12-27-hcm-004-adk-primary-source-research.md`) stays queued behind Q1–Q6 resolution.

## Locked Decisions

- **Canonical Governance (Agreements #1–#7 + Point 8 Ruling):** Defined canonically in [AGENTS.md](../AGENTS.md) and the owner-ratified [2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) — never duplicate multi-paragraph agreement restatements here.
- **Standalone Repo Independence (`2026-12-23` / `2026-12-27`):** `context-management` is completely independent and must operate 100% standalone; never couple it to external repos.
- **Two-Stage Research -> Joint Alignment -> Owner Gate (`2026-12-27` / `2026-12-28`):**
  1. Perform **all** external/primary-source research in Gemini Web (`Neon · High`) via personal Research Assistant **Nadia Kowalski** (`https://gemini.google.com/app/1641992830ab74a2`) and persist **all** research data (outbound brief + full verbatim reply + thread URL + LF SHA-256) permanently under `raw/YYYY-MM-DD-<slug>.md` (indexed in `raw/_index.md`); never discard research.
  2. Always discuss and align plans with peer Architecture Partner **Claire Donovan - Principal Systems Architecture Reviewer** (`https://gemini.google.com/app/ec0a2d40d8b95622`) grounded strictly in validated verified facts (never guesses or trial-and-error) to produce **one single Joint Agreement** (never Option A/B/C/D menus) for `Architect (Owner)`'s Yes/No approval before implementing anything.
  3. **`tri-agent-hub` MCP Beta Error Rule (`2026-12-28`):** `tri-agent-hub` MCP is in beta — on ANY MCP tool error (e.g., `GEMINI_TRANSIENT_ERROR`) or unexpected model override (e.g., `"Helium High"` returned when `"neon"` requested), **STOP immediately and report the exact error to `Architect (Owner)`** instead of retrying.
- **Installed Skills Mandatory — Zero Exceptions (`2026-12-27`):** Always load and follow every relevant installed skill (`agent-identity-chat-format`, `agent-git-commit-push`, `context-window-architect`, `ingest-source`, `session-handover`, `wiki-lint`, `gemini-web-deep-research`, etc.) for all applicable tasks.
- **Clean Workspace Every Turn (`2026-12-23`):** After updating `memory-bank/` and validating `tasks.json` via PowerShell 5.1 `ConvertFrom-Json`, delegate `git commit` and `git push` to a dedicated subagent every turn (`agent-git-commit-push`) so `git status --short` is empty (except when `Architect (Owner)` explicitly advises otherwise).
- **Task-Driven Subagent Selection (`2026-12-23`):** Choose each subagent's model and thinking level strictly based on task requirements.
- **Active Roles:** **Hannah Lindholm** (`8d592729-6bae-4f7b-b055-ecac0bd659fb`) Active Lead (8 lifetime compactions — **NO compaction `#9`**; delegate approved edits to fresh worker before formal handover); **Julian Kessler** (`69c4ceb6-2c55-47f6-8316-865d24d1c2c0`) Assistant Context Engineering Architect (standby); **Nadia Kowalski** (`https://gemini.google.com/app/1641992830ab74a2`) Personal Research Assistant (Gemini Web); **Claire Donovan - Principal Systems Architecture Reviewer** (`https://gemini.google.com/app/ec0a2d40d8b95622`) Peer Architecture Alignment Partner (Gemini Web).

## Active File Pointers

- [AGENTS.md](../AGENTS.md) & [README.md](../README.md) — Lean static workspace router and repository overview.
- [index.md](../index.md) & [raw/_index.md](../raw/_index.md) — Coordinator-only active catalog (`4` entries) and Day-1 read-only raw source catalog (`7` immutable sources, incl. `HCM-004` research + `2026-12-28` context-bloat empirical audit & Claire Donovan alignment).
- [.agents/rules/context-governance.md](../.agents/rules/context-governance.md) & [.agents/rules/deliverable-style.md](../.agents/rules/deliverable-style.md) — Trigger-gated governance (`model_decision`) and deliverables (`glob`) rules.
- [.agents/skills/context-window-architect/SKILL.md](../.agents/skills/context-window-architect/SKILL.md) (+ `references/`), [.agents/skills/ingest-source/SKILL.md](../.agents/skills/ingest-source/SKILL.md), [.agents/skills/session-handover/SKILL.md](../.agents/skills/session-handover/SKILL.md), [.agents/skills/wiki-lint/SKILL.md](../.agents/skills/wiki-lint/SKILL.md) — Progressive-disclosure operating skills (all 4 with negative triggers).
- [deliverables/2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) — Owner-ratified v2.0 canonical architecture PRD (Gem Knowledge export source).
- [wiki/context-window-management-guide.md](../wiki/context-window-management-guide.md) — Standalone canonical 12-section (`0–11`) handbook with Read-Ceiling Guard banner (see current Git blob; navigate strictly via `SKILL.md` Jump Map).
- [memory-bank/projectBrief.md](projectBrief.md), [memory-bank/tasks.json](tasks.json), [memory-bank/context-architect-handover.md](context-architect-handover.md) — Repository brief, milestone/gate tracker, and specialist charter.

## Open Blockers

- **Q1–Q6 Evidence-Classified Joint Resolution (Active #1 Priority — NO Handover/Reset Until Approved):** Pre-compaction triggered at `137.4K / 512K` (`27%`: `26.3K` Instructions & tools [`+2.6K` mid-session growth from `23.7K`, mirroring `#8`'s `26.5K -> 23.7K` drop], `111K` Conversation, Weekly `55%` / 5h `80%`). Post-compaction: (a) run isolated telemetry check on post-`#9` terse `/compact` delta + exact Q1–Q3 byte breakdown, (b) resolve undocumented platform gaps (Q1–Q6) via Research Assistant Nadia Kowalski (`1641992830ab74a2`), (c) align 100% with Claire Donovan (`ec0a2d40d8b95622`) on Q1–Q6 with strict Evidence Tier labels, and (d) deliver one joint answer to `Architect (Owner)`.
- **Handbook Remediation Gate (`OPEN (0)` — Queued Behind Q1–Q6):** `13` remaining unapplied patches for `wiki/context-window-management-guide.md` (`HCM-011` and `HCM-003` applied; `HCM-004` primary-source research archived at `raw/2026-12-27-hcm-004-adk-primary-source-research.md`, awaiting Claire alignment after Q1–Q6).
- **Post-Patches Queue:** Prompt Expert Agent consultation remains queued behind handbook remediation.

## Immediate Next Action

1. Complete Pre-Compaction Gate commit/push (`7` files), deliver terse plain-text `/compact` command + honest Q1–Q6 Evidence Matrix (proven vs. unverified gaps), and immediately after compaction run isolated telemetry verification + Nadia research + Claire alignment to return one strictly evidence-classified Joint Answer to Q1–Q6.
