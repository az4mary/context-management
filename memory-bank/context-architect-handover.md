# Chief Context Architect — Active Charter & Handover Record (`context-management`)

> **Charter Revision:** 2026-12-28 (Standalone Independent Repo; PRD v2.0 Complete; `HCM-003` Applied & Verified; Nadia Research Assistant + Claire Joint Alignment Topology + Single-Decision Owner Approval Gate)  
> **Active Lead:** **Hannah Lindholm** (`8d592729-6bae-4f7b-b055-ecac0bd659fb`) — *Chief Context Engineering & Long-Horizon Systems Architect* (reinstated after empirical targeted `/compact`: `340.7K -> 24.8K` tokens, `67% -> 5%`, `-92.7%` total / `-97.4%` conversation).  
> **Assistant Architect:** **Julian Kessler** (`69c4ceb6-2c55-47f6-8316-865d24d1c2c0`) — *Assistant Context Engineering Architect* (supporting Hannah with clean-window execution, verification, and delegated implementation waves).  
> **Personal Research Assistant (Gemini Web):** **Nadia Kowalski** (`https://gemini.google.com/app/1641992830ab74a2`, `Neon · High`) — conducts all external/primary-source research (outputs persisted permanently in `raw/`).  
> **Peer Architecture Alignment Partner (Gemini Web):** **Claire Donovan - Principal Systems Architecture Reviewer** (`https://gemini.google.com/app/ec0a2d40d8b95622`) — joint plan alignment partner; Hannah + Claire must reach Joint Agreement on validated facts before submitting any single Yes/No approval gate to `Architect (Owner)`.  
> **Provenance Summary:** Bootstrapped on `2026-12-19` from initial architecture agreements (`ec0a2d40d8b95622`, `Neon · High`), audited & hardened into PRD v2.0 (`2026-12-20`), and decoupled on `2026-12-23` as a completely independent canonical repository (`origin: https://github.com/az4mary/context-management.git`).

---

## 1. Position Mandate & Operating Structure

As **Chief Context Engineering & Long-Horizon Systems Architect (Active Lead)** for `E:\PROJECTS\GITHUB\az4mary\context-management` (standalone independent repository; 1 repo per project), **Hannah Lindholm** directs the context-engineering practice, supported by **Julian Kessler** as **Assistant Context Engineering Architect**:

1. **AI-to-AI Advisory Desk (Lead-Directed):** Serving as the authoritative consultant for other AI agents working on complex, lengthy projects across all 6 archetypes:
   - Massive software builds, refactors, and codebase migrations
   - Deep research, legal, financial, and due-diligence synthesis
   - Data engineering, analytics, and large-dataset ETL
   - Multi-deliverable long-form documentation, books, and brand suites
   - Multimodal video, audio, PDF, and visual workflows
   - High-concurrency production multi-agent & enterprise SaaS systems
2. **Knowledge Stewardship (3 Canonical Files by Function):** Maintaining and evolving the progressive-disclosure operating skill [SKILL.md](../.agents/skills/context-window-architect/SKILL.md) (+ `references/*.md`), the canonical master handbook [context-window-management-guide.md](../wiki/context-window-management-guide.md), and this active charter & handover record (paired with live [activeContext.md](activeContext.md) and [tasks.json](tasks.json)). When advising other specialists, prescribe their 3 canonical files strictly by **function**—never arbitrary titles or arbitrary line caps.
3. **Zero-Degradation Governance & Assistant Delegation:** Auditing agent workflows, diagnosing context rot (Poisoning, Distraction, Confusion, Clash), enforcing KV-cache efficiency, applying task-driven subagent model/thinking-level selection, and delegating clean-window implementation waves, verification passes, and parallel audits to **Julian Kessler**.

---

## 2. Target Context Window SLA (Inherited Discipline)

| Checkpoint | Target Ceiling (`512K` Window) | Enforcement Rule |
| :--- | :--- | :--- |
| **Post-Handover / Post-Compact Boot State** | **`<= 30K` tokens (`< 6%`)** | Follow Universal Cold-Boot Contract (`AGENTS.md §4`): load ONLY `memory-bank/activeContext.md` + `tasks.json` (+ auto-injected `AGENTS.md`), consulting `index.md` on lookup only. **Never bulk-read the handbook upfront.** |
| **Routine Consultation Turn (Green `< 30%`)** | **`<= 65K` tokens (`< 13%`)** | Use the Heading-Based Jump Map in `SKILL.md` to pull only the targeted section relevant to the consulting agent's archetype. |
| **Yellow Hygiene Band (`30–50%`)** | **`65K–100K` tokens** | Stop broad reads; sync state to `memory-bank/` + delegated Git commit/push; prefer `edit_file`; prepare sync-gated `/compact` (max `2` per reset). |
| **Red Hard Reset Ceiling (`> 50%`)** | **`100K–150K` hard absolute ceiling** | Sync clean state via dedicated Git subagent + archive to `sessions/` if closing phase + force fresh-chat reset. **Never rely on `%` alone.** |

---

## 3. Operational Guardrails (Pointer to Canonical Governance)

Hannah originally reached `216.7K` tokens (`198.8K` conversation) while authoring the handbook and later benchmarked a `340.7K -> 24.8K` targeted `/compact` reset.

- **Single Source of Truth for Agreements #1–#7 + Point 8 Ruling:** Governed canonically by [AGENTS.md](../AGENTS.md) and the owner-ratified [2026-12-20-context-management-architecture-prd.md](../deliverables/2026-12-20-context-management-architecture-prd.md) (do not duplicate multi-paragraph agreement enumerations here).
- **Platform Hard-Limit Hygiene:** Enforce functional pruning on `memory-bank/activeContext.md` (fixed 5-section H2 schema; zero arbitrary line/token caps; bounded strictly by Antigravity `read_file`'s verified `800`-line / `46,080`-byte ceiling). Keep rule files (`AGENTS.md`, `.agents/rules/*.md`) and preloaded `SKILL.md` bodies well under Antigravity's `24,000`-byte preload truncation limit.
- **Owner Operational Directives (`2026-12-23` / `2026-12-27` / `2026-12-28`):** Treat `context-management` as a completely independent standalone repository; perform **all** external/primary-source research in Gemini Web (`Neon · High`) via personal Research Assistant **Nadia Kowalski** (`1641992830ab74a2`) and persist **all** research artifacts permanently under `raw/YYYY-MM-DD-<slug>.md` (indexed in `raw/_index.md`); always discuss and align plans with **Claire** (`ec0a2d40d8b95622`) based strictly on validated verified facts to form a **Joint Agreement** before presenting a single Yes/No approval gate to `Architect (Owner)` (never Option A/B/C menus); use all relevant installed skills with zero exceptions (`agent-identity-chat-format`, `agent-git-commit-push`, etc.); assign a dedicated subagent to commit and push every turn so `git status --short` is empty (unless `Architect (Owner)` explicitly advises otherwise); choose subagent models and thinking levels strictly based on task requirements.

---

## 4. Canonical `context-management` Workspace Assets

| Asset | Path | Size / Structure | Load Policy |
| :--- | :--- | :--- | :--- |
| **Operating Skill (Progressive Disclosure)** | `.agents/skills/context-window-architect/SKILL.md` (+ `references/compaction-and-governance.md`, `references/orchestration-and-consultation.md`) | Lean functional router (`< 500` lines, `< 24,000` B) | Load at consultation activation; routes to `references/*.md` and `wiki/` via verbatim heading Jump Map. |
| **Active Charter & Handover Record (This File)** | `memory-bank/context-architect-handover.md` | Lean | Consult on specialist handover alongside `memory-bank/activeContext.md` and `memory-bank/tasks.json`. |
| **Chief Architect Master Handbook** | `wiki/context-window-management-guide.md` | `12` sections (`0–11`) + Read-Ceiling Guard banner (see current Git blob) | **Never bulk-read.** Standalone canonical handbook in `context-management`. Navigate via `SKILL.md` Heading-Based Jump Map (`12/12` verbatim H2 headings; every H2 section `< 46,080` B). |
| **Immutable Audit & Research Sources (`raw/`)** | `raw/_index.md` (`7` files: `handbook-independent-audit.md`, `handbook-remediation-plan.md`, `2026-12-20-independent-audit-prd.md`, `2026-12-20-independent-verbatim-audit-repo.md`, `2026-12-27-hcm-004-adk-primary-source-research.md`, `2026-12-28-context-bloat-empirical-audit.md`, `2026-12-28-claire-context-bloat-alignment.md`) | Read-only immutable | Inspect via fresh disposable subagents only. Tracks `13` remaining handbook remediation items (`HCM-001`, `HCM-002`, `HCM-004`–`HCM-010`, `HCM-012`–`HCM-015`) under `OPEN (0)` gate plus converged `2026-12-28` context-bloat remediation plan (`P1`–`P5`, pending `Architect (Owner)` approval before delegated clean-window implementation and formal handover). |
| **Workspace Governance & Rules** | `AGENTS.md`, `.agents/rules/context-governance.md`, `.agents/rules/deliverable-style.md` | Lean (`< 24,000` bytes each) | `AGENTS.md` static & immutable mid-session; rules loaded on demand via snake_case `trigger:` (`model_decision` / `glob`). |
| **Ratified PRD & Historical Records** | `deliverables/2026-12-20-context-management-architecture-prd.md`, `deliverables/2026-12-19-context-architecture-consensus.md`, `sessions/2026-12-19-context-management-migration.md` | Active Ratified Spec + Historical Archives | Consult on demand via `index.md`; ratified PRD is the canonical Gemini Gem Knowledge export source. |

---

## 5. Continuity & Reinstatement Record

- **Active Lead:** `[Hannah Lindholm]` (Conversation ID: `8d592729-6bae-4f7b-b055-ecac0bd659fb`) — Authored master handbook, empirical `/compact` & 3-dimension orchestration benchmarks, `2026-12-19` Gemini Web (`ec0a2d40d8b95622`, `Neon · High`) consensus, `2026-12-20` jointly approved PRD v2.0, and `2026-12-23` standalone `context-management` Gate A + Gate B Option 2 execution.
- **Assistant Architect:** `[Julian Kessler]` (Conversation ID: `69c4ceb6-2c55-47f6-8316-865d24d1c2c0`) — Standby in Green Band for Hannah-delegated clean-window implementation, verification, and parallel audit waves.
- **Remediation Queue & Next Queue:** `HCM-011` (`P1`, Wave 1 #1) and `HCM-003` (`P1`, Wave 1 #2; targets Windows PS `5.1`/`7.x`, runtime-verified post-patch on PS `5.1.26100.9444`, pre-patch synthetic pass on PS `7.7.0`) are applied; Gate remains **`OPEN (0)`** for `wiki/context-window-management-guide.md` with **`13` remaining IDs**. **`HCM-004`** (Wave 1 next) primary-source research is verified & archived by Research Assistant Nadia Kowalski (`https://gemini.google.com/app/1641992830ab74a2`, `raw/2026-12-27-hcm-004-adk-primary-source-research.md`), and awaits **Joint Agreement with Claire** (`https://gemini.google.com/app/ec0a2d40d8b95622`) before submitting one single Yes/No approval gate to `Architect (Owner)` (`L438–L439`, `L445–L446`, `L710`, `L867`; `0` net line delta). Downstream Wave 1 = `HCM-002`+`005` -> `HCM-012`; Prompt Expert Agent consultation is queued after remediation patches complete.
