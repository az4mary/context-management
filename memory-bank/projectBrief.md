# Project Brief — `context-management` Standalone Repository

## 1. Mission & Scope

`context-management` (`E:\PROJECTS\GITHUB\az4mary\context-management`, `origin: https://github.com/az4mary/context-management.git`) is a completely independent, standalone single-project repository (`1 repo per project`, decoupled from `zyne.store` per Owner Ratification `2026-12-23`) implementing our zero-degradation, long-horizon Context Engineering architecture in Google Antigravity.

- **Flat Single-Project Layout:** Top-level workspace stays lean and flat (`.git/`, `.gitattributes`, `.gitignore`, static router `AGENTS.md`, coordinator-only `index.md`, `README.md`, `.agents/`, `raw/`, `wiki/`, `sessions/`, `deliverables/`, and `memory-bank/`).
- **Canonical Specification:** Governed by the owner-ratified [2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) (Gate A, Gate B Option 2, Toggle 1, Toggle 2 Option A).
- **Strict Independence & Clean Workspace Every Turn:** All active work lives strictly inside `E:\PROJECTS\GITHUB\az4mary\context-management` with zero parity dependency on external repositories. Every substantive turn updates `memory-bank/` and delegates `git commit` + `git push` to a dedicated subagent so `git status --short` is empty every turn (unless the Architect/owner explicitly advises otherwise).
- **No `log.md` (Agreement #6):** Git history with structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`) is the sole chronological log.

## 2. Core Architecture Questions Addressed

1. How do we maintain `< 30K` boot footprints and `<= 65K` routine operating windows while stewarding an `891`-line, 12-section (`0–11`) master handbook and `1,900+` lines of immutable raw audit/remediation records?
2. How do we prevent parallel subagent index write races while preserving low-friction Day-1 ergonomics and purely task-driven subagent model/thinking selection?
3. How do we guarantee crash-safe cross-session continuity purely inside Git without depending on out-of-workspace native JSONL transcripts?
4. How do we keep `memory-bank/activeContext.md` lean without enforcing brittle, arbitrary line or token caps?

## 3. Three-Canonical-File Mapping (By Function Only)

Specialist practices in `context-management` are governed by **three canonical files defined strictly by function**—never by arbitrary titles or arbitrary line limits:

| Function | `context-management` Canonical Path | Governance Rule |
| :--- | :--- | :--- |
| **1. Progressive-Disclosure Operating Skill** | `.agents/skills/context-window-architect/SKILL.md` (+ `references/*.md`) | Load on activation; lean functional router (`< 500` lines portability bound) linking dense playbooks in `references/` and routing via verbatim heading Jump Map. |
| **2. Canonical Living Knowledge / Master Playbook** | `wiki/context-window-management-guide.md` | Never bulk-read; top-of-file Read-Ceiling Guard (`800` lines / `46,080` bytes); targeted section reads only; surgical `edit_file` updates. |
| **3. Active Charter, Handover & Live State** | `memory-bank/context-architect-handover.md` + `memory-bank/activeContext.md` + `memory-bank/tasks.json` | Updated every substantive turn (`ConvertFrom-Json` verified); governed strictly by functional pruning + verified platform limits. |

## 4. Verified Antigravity Platform Ceilings (Agreement #7)

Numeric ceilings in `context-management` are enforced **only** where verified platform hard limits (or documented cross-platform portability bounds) exist:

| Limit | Value | Classification | Operational Implication |
| :--- | :--- | :--- | :--- |
| **Rule & preloaded-skill truncation** | `24,000` bytes | Verified platform hard limit | Keep `AGENTS.md`, `.agents/rules/*.md`, and preloaded `SKILL.md` bodies well under `24,000` bytes. |
| **Aggregate workspace rules budget** | `20,000` tokens | Verified platform budget | Keep `AGENTS.md` lean and trigger-gate `.agents/rules/` (`model_decision` / `glob`). |
| **Customization budget (skills/workflows/subagents/MCP)** | `20,000` tokens (separate) | Verified platform budget | Keep skill descriptions concise (`<= 1,024` chars) to avoid description eviction to name-only entries. |
| **`read_file` single-read ceiling** | `800` lines / `46,080` bytes | Verified tool hard limit | Governs `memory-bank/activeContext.md`, `wiki/`, `raw/`, and on-demand `SKILL.md` / `references/*.md` reads. |
| **Skill portability bound** | `500` lines | Cross-platform open standard (`agentskills.io`) | Keep each `SKILL.md` lean and offload dense procedures to `references/` or `wiki/`. |
| **Working context hard ceiling** | `100K–150K` tokens (`> 50%` Red) | Tunable empirical guard | Enforce absolute ceilings alongside `%` bands (`< 30%` Green, `30–50%` Yellow, `> 50%` Red). |
