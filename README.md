# Context Management

Long-running agent sessions lose time when every new chat has to reread old transcripts and rediscover decisions. This Antigravity pilot gives the next agent a short path from active state to the maintained handbook and original audit evidence. Use it to review the pilot and its recorded decisions; it is not a ready-made Windows Codex setup.

## Current status

- The [migration record](sessions/2026-12-19-context-management-migration.md) and [active context](memory-bank/activeContext.md) document the Antigravity pilot migration and its recorded QA results. This is not a Windows Codex rollout.
- The [handbook remediation ledger](memory-bank/tasks.json) is **OPEN (0)**. HCM-011 was carried over from the upstream handbook; HCM-003 is next in the queue, not approved or applied. The audit reports and design drafts are evidence, not authorization to patch.

## Start here

- [Workspace instructions](AGENTS.md) for routing and governance.
- [Active catalog](index.md) for the maintained document map.
- [Project brief](memory-bank/projectBrief.md) and [active context](memory-bank/activeContext.md) for scope and current state.
- [Context architect skill](.agents/skills/context-window-architect/SKILL.md) for finding the right section of the [handbook](wiki/context-window-management-guide.md).
- [Locked architecture consensus](deliverables/2026-12-19-context-architecture-consensus.md) for pilot decisions and [raw source catalog](raw/_index.md) for audit evidence.

## Repository map

| Role | Where to look |
| --- | --- |
| Governance | [Context governance](.agents/rules/context-governance.md) sets routing and evidence rules; [deliverable style](.agents/rules/deliverable-style.md) defines output conventions. |
| Specialist workflows | [Source ingestion](.agents/skills/ingest-source/SKILL.md) describes evidence intake and cataloging; [session handover](.agents/skills/session-handover/SKILL.md) covers continuity. |
| Live state and continuity | The [remediation ledger](memory-bank/tasks.json) records gates; the [architect charter](memory-bank/context-architect-handover.md) describes specialist responsibilities and handoff. |
| Evidence | The [technical audit](raw/handbook-independent-audit.md) and [remediation plan](raw/handbook-remediation-plan.md) are inputs, not authorized patches. The [audit bundle](audit-bundle.txt) is a point-in-time export, not live state. |
| Pilot decisions and review | The [migration record](sessions/2026-12-19-context-management-migration.md) records provenance and checks. The [dated PRD](2026-12-20-context-management-architecture-prd.md) and [architecture write-up](context-management-architecture-prd.md) are design material; the [PRD audit](Independent-Audit-prd.md) and [repo audit](Independent-Verbatim-Audit-repo.md) record review evidence. |
