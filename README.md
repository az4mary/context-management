# Context Management

Long-running agent sessions lose time when every new chat has to reread old transcripts and rediscover decisions. `context-management` is a standalone, completely independent repository implementing zero-degradation multi-session context governance for Google Antigravity on Windows PowerShell 5.1.

## Current status

- The [ratified architecture PRD](deliverables/2026-12-20-context-management-architecture-prd.md) defines the canonical standalone governance model (flat single-level directory structure, subagent-delegated every-turn commit and push, and purely task-driven subagent selection).
- The [migration record](sessions/2026-12-19-context-management-migration.md) and [active context](memory-bank/activeContext.md) track initial provenance and live session continuity.
- The [handbook remediation ledger](memory-bank/tasks.json) is **OPEN (0)**. `HCM-011` and `HCM-003` are applied and verified; `13` remediation IDs remain (`HCM-004` primary-source research is archived in `raw/`, pending joint alignment with Claire before `Architect (Owner)` approval).

## Start here

- [Workspace instructions](AGENTS.md) for routing, Cold-Boot Contract, and Git governance.
- [Active catalog](index.md) for the maintained document map.
- [Project brief](memory-bank/projectBrief.md) and [active context](memory-bank/activeContext.md) for scope and current state.
- [Context architect skill](.agents/skills/context-window-architect/SKILL.md) for finding the right section of the [handbook](wiki/context-window-management-guide.md).
- [Ratified architecture PRD](deliverables/2026-12-20-context-management-architecture-prd.md) and [historical consensus record](deliverables/2026-12-19-context-architecture-consensus.md) for architecture decisions, plus the [raw source catalog](raw/_index.md) for immutable evidence.

## Repository map

| Role | Where to look |
| --- | --- |
| Governance | [Context governance](.agents/rules/context-governance.md) sets routing and evidence rules; [deliverable style](.agents/rules/deliverable-style.md) defines output conventions. |
| Specialist workflows | [Source ingestion](.agents/skills/ingest-source/SKILL.md) covers evidence intake and cataloging; [session handover](.agents/skills/session-handover/SKILL.md) covers continuity; [wiki lint](.agents/skills/wiki-lint/SKILL.md) covers periodic health checks. |
| Live state and continuity | The [remediation ledger](memory-bank/tasks.json) records gates; the [architect charter](memory-bank/context-architect-handover.md) describes specialist responsibilities and handoff. |
| Evidence | The [raw source catalog](raw/_index.md) indexes immutable inputs, including the [technical audit](raw/handbook-independent-audit.md), [remediation plan](raw/handbook-remediation-plan.md), [PRD independent audit](raw/2026-12-20-independent-audit-prd.md), and [verbatim repo audit](raw/2026-12-20-independent-verbatim-audit-repo.md). |
| Architecture & provenance | The [ratified PRD](deliverables/2026-12-20-context-management-architecture-prd.md) is the canonical operational specification; the [migration record](sessions/2026-12-19-context-management-migration.md) records initial provenance and checks. |
