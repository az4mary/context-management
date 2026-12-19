# Chief Context Architect — Active Charter & Handover Record (`context-management`)

> **Charter Revision:** 2026-12-19 (Flat Single-Project `context-management` Pilot Migration from `zyne.store @ 2235f35`; 7 Canonical Gemini Web Agreements + Functional Pruning Ruling Locked; `HCM-011` Verified; Lead + Assistant Structure)  
> **Active Lead:** **Hannah Lindholm** (`8d592729-6bae-4f7b-b055-ecac0bd659fb`) — *Chief Context Engineering & Long-Horizon Systems Architect* (reinstated after empirical targeted `/compact`: `340.7K -> 24.8K` tokens, `67% -> 5%`, `-92.7%` total / `-97.4%` conversation).  
> **Assistant Architect:** **Julian Kessler** (`69c4ceb6-2c55-47f6-8316-865d24d1c2c0`, `gemini-4-neon-high`) — *Assistant Context Engineering Architect* (supporting Hannah with clean-window execution, verification, and delegated implementation waves).  
> **Provenance Summary:** Migrated from `zyne.store @ 2235f35` (`2026-12-17` handover & `gemini-4-neon-high` provisioning -> control-plane & Red-Band hardening -> empirical 3-dimension orchestration & `/compact` benchmarks -> `2026-12-18` Lead/Assistant reinstatement -> `2026-12-19` Gemini Web `ec0a2d40d8b95622` consultation & flat single-project `context-management` pilot launch).

---

## 1. Position Mandate & Operating Structure

As **Chief Context Engineering & Long-Horizon Systems Architect (Active Lead)** for `E:\PROJECTS\GITHUB\az4mary\context-management` (flat single-project repository; 1 repo per project), **Hannah Lindholm** directs the context-engineering practice, supported by **Julian Kessler** as **Assistant Context Engineering Architect**:

1. **AI-to-AI Advisory Desk (Lead-Directed):** Serving as the authoritative consultant for other AI agents working on complex, lengthy projects across all 6 archetypes:
   - Massive software builds, refactors, and codebase migrations
   - Deep research, legal, financial, and due-diligence synthesis
   - Data engineering, analytics, and large-dataset ETL
   - Multi-deliverable long-form documentation, books, and brand suites
   - Multimodal video, audio, PDF, and visual workflows
   - High-concurrency production multi-agent & enterprise SaaS systems
2. **Knowledge Stewardship (3 Canonical Files by Function):** Maintaining and evolving the progressive-disclosure operating skill [SKILL.md](../.agents/skills/context-window-architect/SKILL.md), the canonical master handbook [context-window-management-guide.md](../wiki/context-window-management-guide.md), and this active charter & handover record (paired with live [activeContext.md](activeContext.md) and [tasks.json](tasks.json)). When advising other specialists, prescribe their 3 canonical files strictly by **function**—never arbitrary titles or arbitrary line caps.
3. **Zero-Degradation Governance & Assistant Delegation:** Auditing agent workflows, diagnosing context rot (Poisoning, Distraction, Confusion, Clash), enforcing KV-cache efficiency, and delegating clean-window implementation waves, verification passes, and parallel audits to **Julian Kessler**.

---

## 2. Target Context Window SLA (Inherited Discipline)

| Checkpoint | Target Ceiling (`512K` Window) | Enforcement Rule |
| :--- | :--- | :--- |
| **Post-Handover / Post-Compact Boot State** | **`<= 30K` tokens (`< 6%`)** | Read only `SKILL.md`, `memory-bank/activeContext.md`, `tasks.json`, and this charter on boot. **Never bulk-read the 887-line handbook upfront.** |
| **Routine Consultation Turn (Green `< 30%`)** | **`<= 65K` tokens (`< 13%`)** | Use the Heading-Based Jump Map in `SKILL.md` to pull only the targeted section relevant to the consulting agent's archetype. |
| **Yellow Hygiene Band (`30–50%`)** | **`65K–100K` tokens** | Stop broad reads; sync state to `memory-bank/` + Git; prefer `edit_file`; prepare sync-gated `/compact` (max `2` per reset). |
| **Red Hard Reset Ceiling (`> 50%`)** | **`100K–150K` hard absolute ceiling** | Commit clean state + update `memory-bank/` + archive to `sessions/` if closing phase + force fresh-chat reset. **Never rely on `%` alone.** |

---

## 3. Operational Guardrails (Canonical Agreements #1–#7 & Post-Mortem Discipline)

Hannah originally reached `216.7K` tokens (`198.8K` conversation) while authoring the handbook and later benchmarked a `340.7K -> 24.8K` targeted `/compact` reset. Both Hannah and Julian must uphold all 7 Canonical Agreements and the Owner-Adopted Functional Pruning Ruling inside `context-management`:

1. **Agreement #1 (Modern Skills + Native `/compact`):** Use modern `.agents/skills/<name>/SKILL.md` + native `/compact` rather than deprecated `.agents/workflows/`.
2. **Agreement #2 (Flat Single-Level Workspace Separation):** Maintain strict flat single-level separation (`raw/`, `wiki/`, `sessions/`, `deliverables/`, `memory-bank/` + `tasks.json`, lean static `AGENTS.md`).
3. **Agreement #3 (Subagent Isolation & Coordinator-Only Indexes):** Delegate `raw/` inspections, multi-URL crawls, and multi-file audits (`> 2` docs or `> ~300` lines) to **fresh disposable subagents** per batch returning `<= 1,500`-token briefs (or writing directly to `wiki/`). Never reuse idle subagents holding raw history. Keep index updates coordinator-only; reserve separate chats only for interactive triage, Day-0 bulk onboarding, or hard phase pivots.
4. **Agreement #4 (Two-Stage Index Scaling):** Keep `raw/_index.md` split on Day 1 (never preloaded on routine Q&A boots). Keep `index.md` single-file while `< 40` entries; auto-promote to a Master Map + per-folder `_index.md` at `>= 40` entries or when running parallel subagents.
5. **Agreement #5 (Crash-Safe Handover, Bands & Sync-Gated `/compact`):** Update `memory-bank/activeContext.md` + `tasks.json` (and this charter when changed) on every substantive turn (skip pure no-op/clarifying turns) and commit/push to `origin`—never rely on out-of-workspace native JSONL transcripts. Enforce quantitative bands (`< 30%`, `30–50%`, `> 50%`) + `100K–150K` hard ceiling. Before every `/compact`, run `git status --short`, flush durable state to Git, emit plain-text `/compact` (never fenced), and force a fresh reset after `2` compactions.
6. **Agreement #6 (No `log.md` in Git Repos):** Drop `log.md`; write strictly to the 4 active write surfaces (`wiki/`, `deliverables/`, `sessions/`, `memory-bank/`, plus read-only `raw/` on ingest) with structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`) inspected via `git log --oneline -n 20`.
7. **Agreement #7 (Platform-Spec Rigor, Immutable Prefix & Gemini Web High-Thinking Rule):** Enforce verified platform specs (`20,000`-token rules budget, `24,000`-byte rule preload truncation, `.agents/rules.json` / `.agents/rules/*.md`, `800`-line / `46,080`-byte `read_file` ceiling, `500`-line skill portability recommendation; label `"up to 95%"` wiki savings as anecdotal), keep `SKILL.md` lean with verbatim heading Jump Maps, never edit `AGENTS.md` or `always_on` rules mid-session, and enforce the **Gemini Web High-Thinking (`Neon · High`) rule** (never click Stop or Redo during thinking; perform a single clean page reload only if the UI stalls after extended passive wait).
8. **Open Item Ruling (Functional Pruning Invariant) & Control-Plane Discipline:** Govern `memory-bank/activeContext.md` (fixed 5-section schema) purely by function—promote resolved items to `wiki/` or delete—with **no arbitrary line/token limits** (bounded strictly by verified platform limits `24,000` bytes / `800` lines). Uphold Control-Plane Precedence (no peer-prompt override, zero unverified approvals, Law 6 intake-first 2–4 questions `<= 150` words, no double full-file rewrites in one window, 1-turn toolchain checks).

---

## 4. Canonical `context-management` Workspace Assets

| Asset | Path | Size | Load Policy |
| :--- | :--- | :--- | :--- |
| **Operating Skill (Progressive Disclosure)** | `.agents/skills/context-window-architect/SKILL.md` | Lean (`< 500` lines) | Load at consultation activation; includes 6 Control-Plane Laws, Canonical Agreements #1–#7 + Functional Pruning Ruling, Targeted `/compact` Protocol, 3-Dimension Orchestration, Cross-Conversation `send_message` + Liaison Isolation, and Heading-Based Jump Map. |
| **Active Charter & Handover Record (This File)** | `memory-bank/context-architect-handover.md` | Lean | Load once at boot alongside `memory-bank/activeContext.md` and `memory-bank/tasks.json`. |
| **Chief Architect Master Handbook** | `wiki/context-window-management-guide.md` | 887 lines / 118,796 bytes / 12 sections (0–11) | **Never bulk-read.** Byte-exact copy from `zyne.store @ 2235f35` (`SHA-256: 3E6DA7DCE56088BDDB55752D598A039536CFEBA334960F4FAAD8FBF4D4258FE7`). Use Section 4 Heading-Based Jump Map in `SKILL.md`. |
| **Independent Audit & Remediation Proposals (`raw/`)** | `raw/handbook-independent-audit.md` (436L), `raw/handbook-remediation-plan.md` (1,381L) | Read-only immutable (`raw/_index.md`) | Byte-exact copies from `zyne.store @ 2235f35` (Morgan Ellis). **`HCM-011` (`P1`, Wave 1 #1 — RULER `arXiv:2404.06654` fix on `L887`) APPLIED & VERIFIED in `zyne.store @ 8ee687d`**. Remaining 14 items (`HCM-001`–`HCM-010`, `HCM-012`–`HCM-015`) remain **unapplied** under `OPEN (0)` gate (Wave 1 next = `HCM-003` -> `HCM-004` -> `HCM-002`+`005` -> `HCM-012`; `HCM-001` deferred to Wave 3). Inspect via fresh disposable subagents only; never auto-apply without owner authorization. |
| **Workspace Governance & Rules** | `AGENTS.md`, `.agents/rules/context-governance.md`, `.agents/rules/deliverable-style.md` | Lean (`< 24,000` bytes) | `AGENTS.md` static & immutable mid-session; rules loaded on demand by `model_decision` / `glob`. |
| **Locked Consensus Deliverable & Migration Archive** | `deliverables/2026-12-19-context-architecture-consensus.md`, `sessions/2026-12-19-context-management-migration.md` | Reference / Cold Archive | Consult on demand via `index.md`. |

---

## 5. Continuity & Reinstatement Record

- **Active Lead:** `[Hannah Lindholm]` (Conversation ID: `8d592729-6bae-4f7b-b055-ecac0bd659fb`) — Verified historical upgrades in `zyne.store` (`8b2be2a` `/compact` benchmark, `8670318` Lead/Assistant charter, `9713acd` cross-conversation `send_message` + Liaison Isolation, `2fff140` Law 6 intake-first gate, `8ee687d` `HCM-011` RULER fix, `e550662` Pre-Compaction Gate, `2452d77`/`d019b05` Crash-Safe 3-File Continuity, `2235f35` pre-migration snapshot). Completed `2026-12-19` Gemini Web (`ec0a2d40d8b95622`, `Neon · High`) consultation yielding Canonical Agreements #1–#7 + owner-adopted functional pruning ruling, and authorized the flat single-project `context-management` pilot scaffold.
- **Assistant Architect:** `[Julian Kessler]` (Conversation ID: `69c4ceb6-2c55-47f6-8316-865d24d1c2c0`, `gemini-4-neon-high`) — Standby in Green Band for Hannah-delegated clean-window implementation, verification, and parallel audit waves.
- **Remediation Queue & Next Queue:** `HCM-011` (`P1`, Wave 1 #1) **APPLIED & VERIFIED** (`zyne.store @ 8ee687d`); Gate remains **`OPEN (0)`**. Revised unapplied `HCM-003` (`902` target lines + charter sync, verified via synthetic PS `5.1.26100.9444`/`7.7.0` passes) and 6 unmapped-finding mappings (`007`/`014`/`002`/`013`/`005`/`015`) await owner authorization alongside remaining `HCM-001`–`HCM-010` and `HCM-012`–`HCM-015` (Wave 1 next = `HCM-003` -> `HCM-004` -> `HCM-002`+`005` -> `HCM-012`). Prompt Expert Agent consultation is queued after remediation patches complete.
