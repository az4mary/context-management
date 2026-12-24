# Locked Consensus Record — `context-management` Architecture

> **Operational Status Note (`2026-12-23`):** Historical pilot consensus record — codified and superseded operationally by the owner-ratified [2026-12-20-context-management-architecture-prd.md](2026-12-20-context-management-architecture-prd.md).
>
> **Date:** `2026-12-19`  
> **Status:** Locked (Owner-Approved Flat Single-Project Repository Architecture; 1 repo per project)  
> **Workspace Scope:** `E:\PROJECTS\GITHUB\az4mary\context-management`  
> **Consultation Provenance:** Gemini Web (`ec0a2d40d8b95622`, `Neon · High`) + Active Lead **Hannah Lindholm** (`8d592729-6bae-4f7b-b055-ecac0bd659fb`)  
> **Canonical Reference:** [wiki/context-window-management-guide.md](../wiki/context-window-management-guide.md) (`zyne.store @ 2235f35`, byte-exact)

---

## 1. Seven Canonical Locked Architectural Agreements

The following seven decisions were jointly converged during the `2026-12-19` Antigravity Research Context Management consultation (`ec0a2d40d8b95622`) and locked canonically for `context-management`:

1. **Agreement #1 (Modern Skills + Native `/compact`):** Adopt modern `.agents/skills/<name>/SKILL.md` over deprecated `.agents/workflows/` + native `/compact`.
2. **Agreement #2 (Flat Single-Level Workspace Separation):** Partition the repository into a flat single-level directory tree: `raw/`, `wiki/`, `sessions/`, `deliverables/`, `memory-bank/` + `tasks.json`, and a lean static `AGENTS.md`.
3. **Agreement #3 (Subagent Isolation & Coordinator-Only Indexes):** Use subagent isolation as the primary mechanism for `raw/`, `> 2` documents, or `> ~300` combined lines; spawn a fresh disposable subagent per batch returning `<= 1,500`-token distilled briefs (or writing directly to `wiki/`); keep index updates strictly coordinator-only; reserve separate chats only for interactive triage, Day-0 bulk onboarding, or hard phase pivots.
4. **Agreement #4 (Two-Stage Index Scaling):** Split `raw/_index.md` on Day 1 so raw source metadata is never preloaded during routine Q&A boots; keep `index.md` single-file across `wiki/`, `deliverables/`, and `sessions/` while `< 40` entries; auto-promote to a concise Master Map + per-folder `_index.md` files at `>= 40` entries **or** whenever running parallel subagents.
5. **Agreement #5 (Crash-Safe Handover, Quantitative Bands & Sync-Gated `/compact`):** Execute crash-safe every-substantive-turn handover (`memory-bank/activeContext.md` + `tasks.json`, skipping pure no-op/clarifying turns; never relying on out-of-workspace native JSONL transcripts) + enforce quantitative context bands (`< 30%` Green, `30–50%` Yellow, `> 50%` Red) paired with a `100K–150K` hard absolute ceiling + enforce sync-gated `/compact` (mandatory Git sync before `/compact`, max `2` compactions before forcing a fresh-chat reset, and plain-text paste rule—never inside a fenced code block).
6. **Agreement #6 (No `log.md` in Git-Backed Workspaces):** Drop manual `log.md` in Git-backed workspaces; restrict active work to 4 active write surfaces (`wiki/`, `deliverables/`, `sessions/`, `memory-bank/`, plus read-only `raw/` on ingest) with structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`) inspected via `git log --oneline -n 20`.
7. **Agreement #7 (Platform-Spec Rigor, Immutable Prefix & Gemini Web High-Thinking Rule):** Enforce verified Antigravity platform specs (`20,000`-token rules budget, `24,000`-byte rule preload truncation, `.agents/rules.json` / `.agents/rules/*.md`, `800`-line / `46,080`-byte `read_file` ceiling, `500`-line skill portability recommendation; explicitly label `"up to 95%"` wiki token savings as anecdotal), keep `SKILL.md` as a lean router with verbatim heading Jump Maps, keep `always_on` rules and `AGENTS.md` strictly immutable mid-session to protect KV-cache prefix reuse, and uphold the **Gemini Web High-Thinking (`Neon · High`) rule** (never click Stop or Redo during thinking; perform a single clean page reload only if the UI stalls after extended passive wait).

---

## 2. Owner-Adopted Ruling on the One Open Item (Functional Pruning Invariant)

During consultation `ec0a2d40d8b95622`, one open governance question remained for owner decision: whether to enforce a soft `~100`-line drift alarm on `memory-bank/activeContext.md` or govern it purely by function.

- **Owner Ruling (Locked `2026-12-19`):** Adopted **Hannah Lindholm's purely functional pruning invariant**:
  - Maintain a **fixed 5-section schema** (`Current Objective`, `Locked Decisions`, `Active File Pointers`, `Open Blockers`, `Immediate Next Action`).
  - Keep `activeContext.md` lean strictly by **function**—promote resolved items, durable findings, and completed narratives to `wiki/` or `sessions/`, or delete obsolete notes outright.
  - **Reject arbitrary line or token limits** (no `100`-line or `150`-line soft or hard cap on `activeContext.md` or specialist handovers).
  - **Enforce numeric ceilings ONLY where verified platform hard limits exist** (`read_file`'s `800`-line / `46,080`-byte ceiling for `activeContext.md` and specialist handovers; `24,000`-byte per-file preload truncation cap on rule files and preloaded `SKILL.md` bodies; see Section 3).
  - **Specialist Advisory Rule:** Prescribe the 3 canonical files to specialist agents strictly by **function** (Operating Skill, Living Reference/Playbook, Active Charter & Handover / Live State)—never arbitrary filenames or arbitrary line limits.

---

## 3. Verified Platform Limits vs. Anecdotal Claims

| Metric / Statement | Value | Classification | Source / Operational Policy |
| :--- | :--- | :--- | :--- |
| Antigravity rule preload truncation | `24,000` bytes | **Verified platform hard limit** | Hard ceiling for `AGENTS.md` and individual `.agents/rules/*.md` / `.agents/rules.json` files. |
| Antigravity aggregate workspace rules budget | `20,000` tokens | **Verified platform budget** | Keep always-loaded instructions lean; gate rules via `model_decision` / `glob`. |
| `read_file` single-read ceiling | `800` lines / `46,080` bytes | **Verified tool hard limit** | Use targeted line ranges and heading search (`^## `) on large files. |
| Cross-platform `SKILL.md` portability bound | `500` lines | **Recommended portability bound** | Keep `SKILL.md` concise; link reference material to `wiki/`. |
| Antigravity targeted `/compact` reduction | `340.7K -> 24.8K` (`-92.7%` total, `-97.4%` conv) | **Verified empirical measurement** (`2026-12-18`) | Observed in live Antigravity session with `0%` visible quota delta. |
| Read-only `research` subagent vs. full-tool `self` | `6.25K` vs. `~21K` (`3.4×` lighter) | **Verified empirical measurement** (`2026-12-18`) | Measured via live `transcript.jsonl` telemetry; default to `research` for reads. |
| `"Up to 95%"` wiki token savings | `~95%` | **Anecdotal estimate (NOT guaranteed)** | Never cite as a platform guarantee; label explicitly as an anecdotal estimate. |

---

## 4. Flat Single-Project `context-management` Mapping & Verification Acceptance Criteria

### Directory Mapping (`E:\PROJECTS\GITHUB\az4mary\context-management`)

| Path | Role | Mutability / Ownership |
| :--- | :--- | :--- |
| `.gitattributes` & `.gitignore` | Repo-wide LF normalization and ignore rules | Static repo config |
| `AGENTS.md` | Lean static workspace router & strict isolation boundary (`< 24,000` bytes) | Immutable mid-session |
| `index.md` | Active Day-1 catalog (`< 40` single-file; auto-promotes at `>= 40` or parallel subagents) | Coordinator-only |
| `raw/` + `raw/_index.md` | Immutable raw source artifacts (Day-1 split; never preloaded on routine Q&A) | Read-only after ingest; coordinator-only index |
| `wiki/` | Synthesized living knowledge (`context-window-management-guide.md`, 887L, 12 sections 0–11) | Surgical `edit_file` (`wiki:` commits) |
| `memory-bank/` | `projectBrief.md`, `activeContext.md`, `tasks.json`, `context-architect-handover.md` | Every substantive turn (`handover:` commits) |
| `.agents/rules/` | `context-governance.md` (`model_decision`), `deliverable-style.md` (`glob: deliverables/**`) | Between-session edits only |
| `.agents/skills/` | `context-window-architect`, `ingest-source`, `session-handover` | Progressive disclosure on activation |
| `deliverables/` | Verified decision records & finished outputs | Final outputs (`deliverable:` commits) |
| `sessions/` | Cold dated session archives (`YYYY-MM-DD-<topic>.md`) | Append-only on close/pivot |

### Pilot Verification Acceptance Criteria

- [ ] **Byte-exact provenance:** All 3 migrated files from `zyne.store @ 2235f35` match source SHA-256 hashes identically. `[Superseded 2026-12-23: decoupled as independent repo per Owner Ratification]`
- [ ] **Zero origin impact:** `e:\PROJECTS\GITHUB\az4mary\zyne.store` has zero modifications, moves, or deletions. `[Historical 2026-12-19 pilot criterion; decoupled as independent repo 2026-12-23 per Owner Ratification]`
- [ ] **Clean formatting & schema:** All authored files are UTF-8 without BOM, LF (`\n`), valid relative links, zero unescaped `$` pairs in Markdown prose, and `memory-bank/tasks.json` parses cleanly via `ConvertFrom-Json`.
- [ ] **Platform bounds respected:** `AGENTS.md` and every rule/skill file sit well beneath `24,000` bytes and `500` lines.
- [ ] **End-to-end boot check (post-commit):** Fresh `context-management` window boots `<= 30K` tokens (`< 6%`), discovers skills under `.agents/skills/`, routes via `index.md` + `SKILL.md` without preloading `raw/` or bulk-reading `wiki/context-window-management-guide.md`, and commits cleanly with structured prefixes.
