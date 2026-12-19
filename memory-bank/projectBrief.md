# Project Brief — `context-management` Pilot

## 1. Mission & Scope

`context-management` (`E:\PROJECTS\GITHUB\az4mary\context-management`) is a flat single-project repository (`1 repo per project`) validating our zero-degradation, long-horizon Context Engineering architecture in Antigravity before applying the same flat single-project pattern to other repositories.

- **Flat Single-Project Layout:** Top-level workspace stays lean and flat (`.git/`, `.gitattributes`, `.gitignore`, static router `AGENTS.md`, coordinator-only `index.md`, `.agents/`, `raw/`, `wiki/`, `sessions/`, `deliverables/`, and `memory-bank/`).
- **Pilot Objective:** Prove clean end-to-end operation across flat directory isolation, progressive-disclosure skills, coordinator-only indexing, subagent read isolation, every-substantive-turn Git continuity, sync-gated `/compact`, and functional pruning.
- **Strict Boundary:** All active work for this pilot lives strictly inside `E:\PROJECTS\GITHUB\az4mary\context-management`. The origin repository `e:\PROJECTS\GITHUB\az4mary\zyne.store` has zero modifications or deletions (including `Temp_artifact/`).
- **No `log.md` (Agreement #6):** Git history with structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`) is the sole chronological log.

## 2. Core Architecture Questions Addressed

1. How do we maintain `< 30K` boot footprints and `<= 65K` routine operating windows while stewarding an 887-line, 12-section (0–11) master handbook and 1,800+ lines of raw audit/remediation proposals?
2. How do we prevent parallel subagent index write races while preserving low-friction Day-1 ergonomics?
3. How do we guarantee crash-safe cross-session continuity purely inside Git without depending on out-of-workspace native JSONL transcripts?
4. How do we keep `memory-bank/activeContext.md` lean without enforcing brittle, arbitrary line or token caps?

## 3. Three-Canonical-File Mapping (By Function Only)

Specialist practices in `context-management` are governed by **three canonical files defined strictly by function**—never by arbitrary titles or arbitrary line limits:

| Function | `context-management` Canonical Path | Governance Rule |
| :--- | :--- | :--- |
| **1. Progressive-Disclosure Operating Skill** | `.agents/skills/context-window-architect/SKILL.md` | Load on activation; routes via verbatim heading Jump Map; stay within `500`-line portability recommendation. |
| **2. Canonical Living Knowledge / Master Playbook** | `wiki/context-window-management-guide.md` | Never bulk-read; targeted section reads only; surgical `edit_file` updates. |
| **3. Active Charter, Handover & Live State** | `memory-bank/context-architect-handover.md` + `memory-bank/activeContext.md` + `memory-bank/tasks.json` | Updated every substantive turn; governed strictly by functional pruning + verified platform limits. |

## 4. Verified Antigravity Platform Ceilings (Agreement #7)

Numeric ceilings in `context-management` are enforced **only** where verified platform hard limits (or documented cross-platform portability bounds) exist:

| Limit | Value | Classification | Operational Implication |
| :--- | :--- | :--- | :--- |
| **Rule preload truncation** | `24,000` bytes | Verified platform hard limit | Keep `AGENTS.md` and individual `.agents/rules/*.md` / `.agents/rules.json` targets well under `24,000` bytes. |
| **Aggregate workspace rules budget** | `20,000` tokens | Verified platform budget | Keep `AGENTS.md` lean and trigger-gate `.agents/rules/` (`model_decision` / `glob`). |
| **`read_file` single-read ceiling** | `800` lines / `46,080` bytes | Verified tool hard limit | Use targeted line ranges or heading grep for large `wiki/` or `raw/` files. |
| **Skill portability bound** | `500` lines | Recommended portability bound | Keep each `SKILL.md` lean and link deep details to `wiki/`. |
| **Working context hard ceiling** | `100K–150K` tokens (`> 50%` Red) | Empirical degradation guard | Enforce absolute ceilings alongside `%` bands (`< 30%` Green, `30–50%` Yellow, `> 50%` Red). |
