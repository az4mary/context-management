# Active Context (`memory-bank/activeContext.md`)

> **Pruning Invariant (Point 8 Owner Ruling):** Fixed 5-section H2 schema governed purely by **function** (promote resolved items to `wiki/` or delete obsolete notes; **no arbitrary line or token limits**—bounded strictly by Antigravity `read_file`'s verified hard ceiling: `800` lines / `46,080` bytes; `24,000` bytes applies strictly to rule files and preloaded `SKILL.md` bodies).

## Current Objective

Executed the owner-ratified (`2026-12-23`) architecture plan on `E:\PROJECTS\GITHUB\az4mary\context-management` (`origin: https://github.com/az4mary/context-management.git`): completed Gate A (all 9 baseline cleanups and Directory Tree relocations), Gate B Option 2 (decoupled standalone canonical repository separated from `zyne.store`), Toggle 1 (dedicated subagent commit & push every turn for a clean workspace), Toggle 2 Option A (ratified PRD placed in `deliverables/`), and task-driven subagent model/thinking-level selection. Ready for owner-authorized handbook remediation patches (`wiki/context-window-management-guide.md`).

## Locked Decisions

- **Canonical Governance (Agreements #1–#7 + Point 8 Ruling):** Defined canonically in [AGENTS.md](../AGENTS.md) and the owner-ratified [2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) — never duplicate multi-paragraph agreement restatements here.
- **Standalone Repo Independence (`2026-12-23`, Gate B Option 2):** `context-management` is a completely independent canonical repository separated from `zyne.store` (`SKILL.md` split into lean router + `references/*.md`; `wiki/context-window-management-guide.md` guarded with top-of-file Read-Ceiling Guard banner).
- **Clean Workspace Every Turn (`2026-12-23`, Toggle 1):** After updating `memory-bank/` and validating `tasks.json` via PowerShell 5.1 `ConvertFrom-Json`, delegate `git commit` and `git push` to a dedicated subagent every turn so `git status --short` is empty (except when Architect/owner explicitly advises otherwise).
- **Task-Driven Subagent Selection (`2026-12-23`):** Choose each subagent's model and thinking level strictly based on task requirements (lightweight fast tiers for mechanical jobs like Git commit/push or link checks; higher-reasoning tiers for complex synthesis, architecture, and hostile QA).
- **Directory Tree Placement (`2026-12-23`, Toggle 2 Option A):** Ratified PRD relocated to `deliverables/2026-12-20-context-management-architecture-prd.md` (single canonical Gemini Gem Knowledge export source); independent audits archived byte-exact under `raw/2026-12-20-*.md`; temporary `audit-bundle.txt` and superseded Turn-1 PRD deleted.
- **Active Roles:** **Hannah Lindholm** (`8d592729-6bae-4f7b-b055-ecac0bd659fb`) Active Lead; **Julian Kessler** (`69c4ceb6-2c55-47f6-8316-865d24d1c2c0`) Assistant Context Engineering Architect on standby.

## Active File Pointers

- [AGENTS.md](../AGENTS.md) & [README.md](../README.md) — Lean static workspace router and repository overview.
- [index.md](../index.md) & [raw/_index.md](../raw/_index.md) — Coordinator-only active catalog (`4` entries) and Day-1 read-only raw source catalog (`4` immutable sources).
- [.agents/rules/context-governance.md](../.agents/rules/context-governance.md) & [.agents/rules/deliverable-style.md](../.agents/rules/deliverable-style.md) — Trigger-gated governance (`model_decision`) and deliverables (`glob`) rules.
- [.agents/skills/context-window-architect/SKILL.md](../.agents/skills/context-window-architect/SKILL.md) (+ `references/`), [.agents/skills/ingest-source/SKILL.md](../.agents/skills/ingest-source/SKILL.md), [.agents/skills/session-handover/SKILL.md](../.agents/skills/session-handover/SKILL.md) — Progressive-disclosure operating skills.
- [deliverables/2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) — Owner-ratified v2.0 canonical architecture PRD (Gem Knowledge export source).
- [wiki/context-window-management-guide.md](../wiki/context-window-management-guide.md) — Standalone canonical `891`-line, 12-section (`0–11`) handbook with Read-Ceiling Guard banner (navigate strictly via `SKILL.md` Jump Map).
- [memory-bank/projectBrief.md](projectBrief.md), [memory-bank/tasks.json](tasks.json), [memory-bank/context-architect-handover.md](context-architect-handover.md) — Repository brief, milestone/gate tracker, and specialist charter.

## Open Blockers

- **Handbook Remediation Gate (`OPEN (0)`):** Independent audit & remediation proposals (`raw/handbook-independent-audit.md`, `raw/handbook-remediation-plan.md`) track `14` remaining unapplied patches for `wiki/context-window-management-guide.md` (`HCM-011` already applied, now at `L891`). Note: adding the 4-line top-of-file Read-Ceiling Guard banner shifted pre-existing handbook line anchors by **`+4` lines** (`887` -> `891`). Revised `HCM-003` (next in Wave 1: `HCM-003` -> `HCM-004` -> `HCM-002`+`005` -> `HCM-012`) and remaining patches require explicit owner authorization per patch.
- **Post-Patches Queue:** Prompt Expert Agent consultation remains queued behind completion of authorized handbook remediation patches.

## Immediate Next Action

1. Await explicit owner authorization before applying revised `HCM-003` (rebased `+4` lines for the Read-Ceiling Guard banner) against `wiki/context-window-management-guide.md`.
2. Optionally export [deliverables/2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) as the single canonical Gemini Gem Knowledge file.
