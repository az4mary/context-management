# Active Context (`memory-bank/activeContext.md`)

> **Pruning Invariant (Point 8 Owner Ruling):** Fixed 5-section H2 schema governed purely by **function** (promote resolved items to `wiki/` or delete obsolete notes; **no arbitrary line or token limits**—bounded strictly by Antigravity `read_file`'s verified hard ceiling: `800` lines / `46,080` bytes; `24,000` bytes applies strictly to rule files and preloaded `SKILL.md` bodies).

## Current Objective

`E:\PROJECTS\GITHUB\az4mary\context-management` (`origin: https://github.com/az4mary/context-management.git`) is fully operational as a standalone independent repository with all jointly approved PRD v2.0 requirements implemented (including `.agents/skills/wiki-lint/SKILL.md`, negative triggers across all 4 skills, and the single-decision owner approval gate in `SKILL.md`) and revised `HCM-003` applied and verified on `wiki/context-window-management-guide.md`. Next in the remediation queue is preparing the single jointly agreed `HCM-004` patch for owner approval.

## Locked Decisions

- **Canonical Governance (Agreements #1–#7 + Point 8 Ruling):** Defined canonically in [AGENTS.md](../AGENTS.md) and the owner-ratified [2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) — never duplicate multi-paragraph agreement restatements here.
- **Standalone Repo Independence (`2026-12-23` / `2026-12-27`):** `context-management` is completely independent and must operate 100% standalone; never couple it to external repos.
- **Single-Decision Owner Approval Gate (`2026-12-27`):** Resolve all trade-offs with consulting peers down to **one single jointly agreed recommendation** before coming to the Architect (owner) for a clean Yes/No gate — never present Option A/B/C/D menus.
- **Clean Workspace Every Turn (`2026-12-23`):** After updating `memory-bank/` and validating `tasks.json` via PowerShell 5.1 `ConvertFrom-Json`, delegate `git commit` and `git push` to a dedicated subagent every turn so `git status --short` is empty (except when Architect/owner explicitly advises otherwise).
- **Task-Driven Subagent Selection (`2026-12-23`):** Choose each subagent's model and thinking level strictly based on task requirements (lightweight fast tiers for mechanical jobs like Git commit/push or link checks; higher-reasoning tiers for complex synthesis, architecture, and hostile QA).
- **Active Roles:** **Hannah Lindholm** (`8d592729-6bae-4f7b-b055-ecac0bd659fb`) Active Lead; **Julian Kessler** (`69c4ceb6-2c55-47f6-8316-865d24d1c2c0`) Assistant Context Engineering Architect on standby.

## Active File Pointers

- [AGENTS.md](../AGENTS.md) & [README.md](../README.md) — Lean static workspace router and repository overview.
- [index.md](../index.md) & [raw/_index.md](../raw/_index.md) — Coordinator-only active catalog (`4` entries) and Day-1 read-only raw source catalog (`4` immutable sources).
- [.agents/rules/context-governance.md](../.agents/rules/context-governance.md) & [.agents/rules/deliverable-style.md](../.agents/rules/deliverable-style.md) — Trigger-gated governance (`model_decision`) and deliverables (`glob`) rules.
- [.agents/skills/context-window-architect/SKILL.md](../.agents/skills/context-window-architect/SKILL.md) (+ `references/`), [.agents/skills/ingest-source/SKILL.md](../.agents/skills/ingest-source/SKILL.md), [.agents/skills/session-handover/SKILL.md](../.agents/skills/session-handover/SKILL.md), [.agents/skills/wiki-lint/SKILL.md](../.agents/skills/wiki-lint/SKILL.md) — Progressive-disclosure operating skills (all 4 with negative triggers).
- [deliverables/2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) — Owner-ratified v2.0 canonical architecture PRD (Gem Knowledge export source).
- [wiki/context-window-management-guide.md](../wiki/context-window-management-guide.md) — Standalone canonical 12-section (`0–11`) handbook with Read-Ceiling Guard banner (see current Git blob; navigate strictly via `SKILL.md` Jump Map).
- [memory-bank/projectBrief.md](projectBrief.md), [memory-bank/tasks.json](tasks.json), [memory-bank/context-architect-handover.md](context-architect-handover.md) — Repository brief, milestone/gate tracker, and specialist charter.

## Open Blockers

- **Handbook Remediation Gate (`OPEN (0)`):** Independent audit & remediation proposals (`raw/handbook-independent-audit.md`, `raw/handbook-remediation-plan.md`) track **`13` remaining unapplied patches** for `wiki/context-window-management-guide.md` (`HCM-011` and `HCM-003` applied & verified; handbook now `906` lines: `+4` Read-Ceiling Guard banner, `+15` `HCM-003`). Next in Wave 1: `HCM-004` -> `HCM-002`+`005` -> `HCM-012`; each patch requires joint agreement and explicit owner authorization.
- **Post-Patches Queue:** Prompt Expert Agent consultation remains queued behind completion of authorized handbook remediation patches.

## Immediate Next Action

1. Draft and jointly verify **`HCM-004`** (Wave 1 next) against `wiki/context-window-management-guide.md`, then present the single agreed patch to the owner for Yes/No approval.
