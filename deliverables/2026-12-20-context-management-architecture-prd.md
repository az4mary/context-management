# Context Management Architecture PRD: Zero-Degradation Multi-Session Governance for Google Antigravity

- **Document Version:** 2.0 (Hardened & Evidence-Classified)
- **Date:** 2026-12-20
- **Status:** Ratified by Owner (2026-12-23) — Active Canonical Architecture (Standalone Independent Repository)
- **Co-Authors:** Hannah Lindholm (Chief Context Engineering Architect, Antigravity) & Gemini Web (`Neon · High`, Thread `ec0a2d40d8b95622`)
- **Target Runtime:** Google Antigravity on Windows PowerShell 5.1
- **Scope:** Standalone, completely independent 1-repo-per-project workspace (`E:\PROJECTS\GITHUB\az4mary\context-management`; decoupled from `zyne.store`)
- **Single-Source-of-Truth Note:** Relocated to `deliverables/2026-12-20-context-management-architecture-prd.md` per Owner Ratification (Toggle 2 Option A); serves as the single canonical Gemini Gem Knowledge export source.

---

## 1. Executive Summary & Problem Statement

Frontier LLMs advertise context windows of `200K–1M+` tokens, yet controlled empirical evaluations demonstrate that reasoning reliability degrades non-uniformly well before physical token limits are reached (*Lost in the Middle*, *RULER*, *NoLiMa*, *Context Rot*). Meanwhile, multi-step agent loops routinely exhibit ~`100:1` input-to-output token ratios (*Manus*), making prompt prefix stability and KV-cache hit rate primary cost and latency levers (`up to 10x` cached vs. uncached input cost on Claude Sonnet).

This PRD establishes a deterministic, evidence-classified context-management architecture for Google Antigravity workspaces that:
1. Separates immutable raw artifacts from compiled synthesis and minimal cold-boot state.
2. Isolates heavy reading inside fresh disposable subagents rather than bloating the main coordinator window.
3. Enforces crash-safe every-substantive-turn state durability without relying on out-of-workspace transcript logs.
4. Strictly distinguishes **Platform-Enforced Hard Limits**, **Platform-Specific Behaviors**, **Cross-Platform Open Standards**, **Controlled Benchmarks**, **Vendor/Production Research**, **Practitioner/Anecdotal Patterns**, and **Tunable Rules of Thumb**.

---

## 2. Architectural Specification: The 7 Locked Agreements + Owner's Functional Pruning Ruling

### Agreement #1 — Modern `.agents/skills/` & Validated `.agents/rules/` Over Legacy Workflows
- **Skills Over Legacy Workflows *(Platform-Specific)*:** Deprecate `.agents/workflows/`; package reusable procedures (source ingestion, session handover, periodic wiki linting) as `.agents/skills/<name>/SKILL.md` paired with native `/compact`.
  - *Clarification:* Antigravity's `run_workflow` is an active Python orchestration tool distinct from deprecated Markdown `.agents/workflows/` files; documentation must not conflate the two.
- **Rule Frontmatter Silent-Discard Guardrail *(Platform-Specific)*:** Antigravity scans `.agents/rules/*.md` one level deep (requiring `.agents/rules.json` for nested rules). Every `.agents/rules/*.md` file MUST include valid YAML frontmatter with a snake_case `trigger:` key (`always_on`, `model_decision`, `glob`, or `manual`). Missing frontmatter or camelCase keys (e.g., `alwaysOn`, `modelDecision`) cause **silent discard**.
- **Separate Customization Budget Guardrail *(Platform-Specific Hard Limit + Open Standard)*:** Active user skills share a dedicated `20,000`-token customization budget (separate from the `20,000`-token `defaultRulesBudget` for rules). Exceeding it evicts the largest descriptions down to name-only entries. All `SKILL.md` files MUST conform to `agentskills.io` metadata caps (`name` `1–64` chars `[a-z0-9-]` matching parent folder; `description` `<= 1,024` chars) and include concise, 1-sentence negative triggers.

### Agreement #2 — Flat Single-Level Workspace Separation & Universal Cold-Boot Contract
- **Flat Workspace Tree *(Practitioner Pattern adapted for Antigravity)*:** Maintain strict top-level separation in every standalone project repository:
  - `AGENTS.md` — lean, static operational routing & boundary rules (auto-injected `always_on`).
  - `index.md` — active catalog (lookup-only; promoted per Agreement #4).
  - `memory-bank/` — minimal live continuity (`projectBrief.md`, `activeContext.md`, `tasks.json`, and specialist handover pointer if applicable).
  - `raw/` — immutable, read-only source artifacts + `raw/_index.md` (split on Day 1).
  - `wiki/` — compiled, interlinked, agent-maintained synthesis pages.
  - `deliverables/` — owner-facing ratified specs, reports, and artifacts (scoped via `.agents/rules/deliverable-style.md`, `trigger: glob`, `glob: deliverables/**`).
  - `sessions/` — cold session archives (never preloaded on boot).
- **Universal Cold-Boot Contract *(Hard Policy Gate)*:**
  - **Turn-1 Allowlist:** Main coordinator loads ONLY `memory-bank/activeContext.md` and `memory-bank/tasks.json` (plus auto-injected `AGENTS.md`), consulting `index.md` **on lookup only**.
  - **Turn-1 Denylist:** Main coordinator MUST NEVER preload `raw/_index.md`, `raw/`, `wiki/`, `sessions/`, or `deliverables/` on boot.

### Agreement #3 — Subagent Isolation as Primary Defense
- **Delegation Trigger *(Tunable Heuristic + Hard Policy Gate on `raw/`)*:** Any read touching `raw/`, `> 2` documents, or `> ~300` combined lines MUST run inside a **fresh disposable subagent** returning a distilled brief (`<= 1,500` tokens *(Tunable Heuristic)*).
- **No Reuse of Raw-Contaminated Subagents *(Platform-Specific Behavior)*:** Because idle Antigravity subagents retain their full prior conversation history when re-awakened, subagents that ingested `raw/` MUST NOT be reused across batches.
- **Task-Driven Model & Thinking-Level Selection *(Operational Rule — Owner Directive 2026-12-23)*:** Select every subagent's model and thinking level purely based on task requirements (lightweight fast tiers for deterministic mechanical tasks such as file relocation, link/schema validation, and Git commit/push; higher-reasoning models and thinking levels for complex synthesis, architectural trade-offs, and hostile verification — never a fixed blanket default).
- **Coordinator-Only Index & State Writes *(Hard Policy Gate)*:** Subagents return distilled findings; only the main coordinator mutates `index.md`, `raw/_index.md`, `memory-bank/activeContext.md`, and `memory-bank/tasks.json` to prevent concurrent write conflicts and drift.
- **When to Use Separate User Chats *(Operational Rule)*:** Reserve separate user chats for interactive high-judgment triage, Day-0 bulk onboarding, and hard phase pivots.

### Agreement #4 — Two-Stage Index Scaling, Wiki Lint & Moderate Scale Envelope
- **Two-Stage Index Scaling *(Tunable Heuristic + Day-1 Policy)*:**
  - Split `raw/_index.md` out of root `index.md` on **Day 1**.
  - Keep root `index.md` as a single flat catalog while `< 40` entries.
  - Auto-promote to a Master Directory Map + per-folder `_index.md` files once entries reach `>= 40` or whenever parallel subagents operate concurrently.
- **Periodic Wiki Lint Cadence *(Practitioner Pattern — Karpathy `llm-wiki`)*:** Run a scheduled or phase-boundary **Wiki Lint** pass (delegated to a read-only subagent) checking `wiki/` and `index.md` for: (a) factual contradictions across pages, (b) orphaned or unindexed `wiki/` files, (c) broken relative Markdown links, and (d) missing cross-references.
- **Explicit Scale Envelope *(Practitioner Pattern — Karpathy `llm-wiki`)*:** The flat Markdown + `index.md` + two-stage `_index.md` architecture scales cleanly up to moderate corpora (`~100` sources / hundreds of wiki pages). Beyond that envelope, escalate to deterministic local search scripts (`ripgrep`/AST/repo maps) or hybrid lexical + vector retrieval (BM25 + embeddings + reranking).

### Agreement #5 — Crash-Safe Handover, Quantitative Context Bands & Sync-Gated `/compact`
- **Every-Substantive-Turn Durability *(Hard Policy Gate + Vendor Research)*:** Update `memory-bank/activeContext.md` and `memory-bank/tasks.json` on every substantive turn (skipping pure no-op or clarifying turns).
  - *JSON Durability Rationale (Anthropic, Nov 2025):* Machine-checked JSON (`tasks.json`) is substantially less prone to accidental model overwrite or schema corruption than free-form Markdown checklists.
  - *Windows PowerShell 5.1 Validation (Platform-Specific):* Validate `tasks.json` natively via `Get-Content memory-bank/tasks.json -Raw | ConvertFrom-Json | Out-Null` (eliminating `python -c` fallback failures on Windows).
  - *No Out-of-Workspace JSONL Fallback (Hard Policy Gate):* `<appDataDir>` JSONL transcripts MUST NEVER be used for session crash recovery (strictly reserved for empirical telemetry audits when authorized).
- **Quantitative Context Bands *(Tunable Rules of Thumb — NOT Platform-Enforced)*:**
  - **Green:** `< 30%` utilization (`<= 65K` tokens) — normal execution.
  - **Yellow:** `30–50%` utilization (`65K–100K` tokens) — run mandatory pre-sync gate and execute targeted `/compact`.
  - **Red:** `> 50%` utilization or `100K–150K` absolute working ceiling — force a clean fresh-chat reset via `memory-bank/`.
- **Antigravity `/compact` Mechanics & Reset Limit *(Platform-Specific + Tunable Heuristic)*:**
  - `/compact` is a **user-only** slash command that triggers **only as leading plain text** (fenced code blocks convert into `@[code_block]` attachments instead of executing compaction).
  - `/compact` invokes **no tools and makes no disk writes** — hence the mandatory Pre-Compaction Sync Gate (`activeContext.md` + `tasks.json` updated and verified before compacting).
  - `/compact` **preserves live subagents** — hence a fresh chat is mandatory on hard phase pivots.
  - Enforce a tunable cap of **max `2` sync-gated `/compact` passes** before forcing a fresh-chat reset.

### Agreement #6 — Four Active Write Surfaces, Drop `log.md` & Commit-vs.-Push Policy
- **Drop `log.md` in Git Repositories *(Hard Policy Gate)*:** Do NOT create or maintain a root `log.md` in Git-tracked repositories (`log.md` is retained only for non-Git vaults). Restrict routine active write surfaces to `wiki/`, `deliverables/`, `sessions/`, and `memory-bank/` (plus `raw/` on ingest and coordinator-only indexes `index.md` / `raw/_index.md`).
- **Structured Git Commit Prefixes *(Operational Standard)*:** Replace `log.md` with structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`) plus agent attribution (`[First Last]`) and inspect recent history via `git log --oneline -n 20`.
- **Every-Turn Commit vs. Push Policy *(Owner-Ratified Rule — Toggle 1)*:**
  - **Ratified Operational Rule:** Delegate `git commit` + `git push` to a dedicated Git subagent on **every substantive turn** so the workspace stays clean (`git status --short` empty) every turn, except when the Architect (owner) explicitly advises otherwise.

### Agreement #7 — Platform-Spec Rigor, Modular Jump-Map Skills & Immutable KV-Cache Prefix
- **Disambiguated Antigravity Hard Limits *(Platform-Specific Hard Limits)*:**
  - **`24,000` bytes (`24 KB`) per-file preload truncation** (line boundary, after `@[label](path)` expansion): applies to **rule files** (`AGENTS.md`, `GEMINI.md`, `.agents/rules/*.md`) and **preloaded `SKILL.md` bodies** (bottom-cut) — NOT `memory-bank/activeContext.md` or on-demand `SKILL.md` reads.
  - **`20,000`-token Aggregate Rules Budget (`defaultRulesBudget`)**: governs always-on and global rules (over-budget rules demote to file-path pointers; builtin plugin rules exempt); separate from the `20,000`-token customization budget for skills, workflows, subagents, and MCP tools.
  - **`800` lines / `46,080` bytes (`45 KiB`) per-read ceiling**: enforced by `read_file` (governs `memory-bank/activeContext.md`, `wiki/*.md`, and on-demand `SKILL.md` reads).
- **Functional Progressive-Disclosure Skills & Verbatim Jump Maps *(Open Standard + Operational Rule)*:** Keep `SKILL.md` as a lean router (`< 500` lines / `< 5,000` tokens recommended per `agentskills.io`, offloading dense playbooks/gotchas into `references/*.md` by function rather than arbitrary KB caps). Route into long `wiki/` manuals using **verbatim Markdown headings** (never hardcoded line numbers, which drift on edits).
- **Strict Mid-Session Prefix Immutability *(Hard Policy Gate + Vendor Research)*:** Because frontier prefix caches match byte-for-byte from token `0`, `AGENTS.md` and `always_on` rules MUST NEVER be edited mid-session; queue any rule edits strictly for between-session updates.
- **Gemini Web (`Neon · High`) Operational Protocol *(Platform-Specific)*:** Consumer Gemini Web exposes **no live context telemetry** (tokens, `%` fill, or KV-cache hits). Never click Stop/Redo during `Neon · High` thinking; if UI rendering stalls after passive wait, execute a single clean page reload. Attach bulky consultation briefs as Markdown files rather than long inline textarea pastes, avoid recycling already-attached files, and use a dedicated Gemini Gem + canonical knowledge file for clean resets.
- **Anecdotal Savings Labeling *(Evidence Hygiene)*:** Any mention of `"up to 95%"` wiki token reduction MUST be explicitly labeled an **Anecdotal Community Case Study** (MindStudio), never a controlled benchmark.

### Point 8 — Functional Pruning Invariant for `memory-bank/activeContext.md` *(Closed Owner Ruling)*
*(Closes prior Section 2 disagreement per owner's locked Point 8 / Point 4b ruling.)*
- **Fixed 5-Section H2 Schema:** `memory-bank/activeContext.md` MUST maintain exactly five top-level H2 sections:
  1. `## Current Objective`
  2. `## Locked Decisions`
  3. `## Active File Pointers`
  4. `## Open Blockers`
  5. `## Immediate Next Action`
- **Active Functional Pruning Invariant:** Promote durable conclusions to `wiki/` or delete resolved items immediately; never append rolling chronological logs; replace duplicated multi-paragraph rule restatements with 1-line pointers to `AGENTS.md` and this canonical PRD.
- **Zero Arbitrary Line or Token Caps:** Arbitrary caps (`~100` lines, `~1,500` tokens, or `150` lines) are explicitly rejected. File size is governed strictly by functional pruning plus Antigravity's verified `read_file` hard ceiling (`800` lines / `46,080` bytes).

---

## 3. Evidence Classification & Verified Primary Sources Matrix

| Claim / Specification | Evidence Class | Verified Source / Reference |
| :--- | :--- | :--- |
| `24,000`-byte per-file preload truncation on rule files (`AGENTS.md`, `GEMINI.md`, `.agents/rules/*.md`) & preloaded `SKILL.md` bodies | **Platform-Specific Hard Limit** | Antigravity built-in `agy-customizations/docs/rules.md`; https://antigravity.google/docs/rules/ |
| `20,000`-token `defaultRulesBudget` (demotes over-budget rules to path pointers) + separate `20,000`-token customization budget (evicts largest skill descriptions to name-only) | **Platform-Specific Hard Limit** | Antigravity built-in `agy-customizations/docs/rules.md`; https://antigravity.google/docs/customization-discovery/ ; https://antigravity.google/docs/skills/ |
| `800` lines / `46,080` bytes (`45 KiB`) per-read ceiling on `read_file` (`activeContext.md`, `wiki/`, on-demand `SKILL.md`) | **Platform-Specific Hard Limit** | Antigravity `read_file` tool schema (`"Each read returns at most 800 lines or 46080 bytes."`) |
| Frontier API windows: Claude `1M` (`200K` earlier), Gemini 4 `1,048,576` unified input+thinking+output, OpenAI up to `1M` *(tier- and model-variant-dependent as of late 2026)*; byte-for-byte prefix cache from token `0`; cached tokens count `1:1` toward window | **Platform-Specific Hard Limit** | Provider API specs consolidated in [wiki/context-window-management-guide.md](../wiki/context-window-management-guide.md) Sec 1.4 & Sec 6.3 |
| Flat 1-level `.agents/rules/*.md` scan; `.agents/rules.json` for nested rules; snake_case `trigger:` (`always_on`, `model_decision`, `glob`, `manual`) silent-discard trap | **Platform-Specific Behavior** | Antigravity built-in `agy-customizations/SKILL.md`; https://antigravity.google/docs/rules/ ; https://antigravity.google/docs/customization-discovery/ |
| `/compact` user-only leading plain-text trigger, no tools / no disk writes, preserves live subagents; fenced code block attaches `@[code_block]`; idle subagents retain prior history | **Platform-Specific Behavior** | https://antigravity.google/docs/commands/compact/ ; https://antigravity.google/docs/subagents/ ; live Antigravity telemetry (`2026-12-18`) |
| Windows PS 5.1 native JSON validation (`ConvertFrom-Json`); Gemini Web (`Neon · High`) no live telemetry, no-Stop/single-reload, attached-doc pattern | **Platform-Specific Behavior** | Live Windows PS 5.1 & Gemini Web headless CDP verification (`2026-12-19`–`2026-12-20`) |
| `SKILL.md` YAML `name` (`1–64` chars, `[a-z0-9-]`, folder match), `description` (`<= 1,024` chars), body `< 500` lines / `< 5,000` tokens recommended, `references/` progressive disclosure | **Cross-Platform Open Standard** | Agent Skills Specification — https://agentskills.io/specification |
| U-shaped positional recall degradation in middle context | **Controlled Academic Benchmark** | Liu et al. (2023), *Lost in the Middle* — https://arxiv.org/abs/2307.03172 |
| Effective context length degrades well below advertised window on multi-hop tracing & aggregation | **Controlled Academic Benchmark** | Hsieh et al. (COLM 2024), *RULER* — https://arxiv.org/abs/2404.06654 |
| Removing literal lexical overlap drops `10–11` of evaluated `>= 128K` models below `50%` of short-context baseline by `32K` | **Controlled Academic Benchmark** | Modarressi et al. (ICML 2025), *NoLiMa* — https://arxiv.org/abs/2502.05167 |
| Non-uniform performance degradation across `18` frontier LLMs as input length & distractors grow | **Controlled Academic Benchmark** | Chroma Research (Hong, Troynikov, Huber, July 2025), *Context Rot* — https://trychroma.com/research/context-rot |
| Finite attention budget, compaction, JIT retrieval, subagent isolation | **Vendor Engineering Research** | Anthropic (Sept 2025), *Effective Context Engineering for AI Agents* — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents |
| Initializer/worker shift pattern; JSON state (`tasks.json`) resists overwrite/corruption better than Markdown checklists | **Vendor Engineering Research** | Anthropic (Nov 2025), *Effective Harnesses for Long-Running Agents* — https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents |
| Breadth-first multi-agent subagent isolation (`+90.2%` vs. single Opus; `~15x` vs. `~4x` token cost trade-off) | **Vendor Engineering Research** | Anthropic (June 2025), *Multi-Agent Research System* — https://www.anthropic.com/engineering/multi-agent-research-system |
| `~100:1` agent input:output ratio; prefix immutability protects KV-cache (`up to 10x` cached vs. uncached input cost on Claude Sonnet: `$0.30` vs. `$3.00`/MTok) | **Production Engineering Case Study** | Manus (Yichao "Peak" Ji, July 2025), *Context Engineering for AI Agents* — https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus |
| Immutable `raw/`, compiled `wiki/`, `index.md`, periodic Wiki Lint, moderate scale envelope (`~100` sources / hundreds of pages) | **Practitioner Pattern** | Andrej Karpathy (April 2026), `llm-wiki.md` Gist — https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f |
| `memory-bank/` (`projectBrief.md`, `activeContext.md`) multi-session continuity | **Practitioner Pattern** | Cline Documentation — https://docs.cline.bot/prompting/cline-memory-bank |
| `"Up to 95%"` token reduction from wiki-indexed retrieval | **Anecdotal Community Case Study** | MindStudio Blog — https://www.mindstudio.ai/blog/karpathy-llm-wiki-pattern-cut-claude-token-usage-95-percent |
| Green `< 30%` (`<= 65K`), Yellow `30–50%` (`65K–100K`), Red `> 50%` (`100K–150K`); `> 2` docs / `> ~300` lines subagent trigger; `<= 1,500`-token brief; `>= 40` index split; max `2` compactions; `<= 30K` cold boot; KV-cache `>= 70%` floor / `>= 85%` linear stretch | **Tunable Rule of Thumb / Heuristic** | Internal architecture operating targets calibrated to Antigravity telemetry (`2026-12-18`); NOT platform-enforced limits |

> **Deliberate Exclusions from Legacy 887-Line Handbook (`zyne.store`):** Unpatched or contested items flagged in Morgan Ellis's independent audit are intentionally excluded from this PRD so every normative claim remains hostile-review proof — specifically: unspecified MRCR `30–60` point drops, single-70B `> 7x` latency generalization from `arXiv:2601.11564`, the ADK `include_contents="none"` default error, incomplete ZDR claims, and the legacy handbook's five conflicting percentage reset triggers.

---

## 4. Falsifiable Acceptance Criteria

| Gate ID | Verification Criterion | Target / Pass Condition | Classification |
| :--- | :--- | :--- | :--- |
| **AC-1** | Main-thread cold-boot footprint | `< 30%` window and `<= 30K` tokens; loads ONLY `activeContext.md` + `tasks.json` (+ `AGENTS.md`) | Tunable Heuristic + Hard Policy Gate |
| **AC-2** | `raw/` isolation compliance | `0` direct main-thread reads of `raw/` or `raw/_index.md` on boot/execution | Hard Policy Gate |
| **AC-3** | Structural & frontmatter integrity | `0` broken relative Markdown links; `0` missing/camelCase YAML `trigger:` keys in `.agents/rules/*.md`; valid `name`/`description` in all `SKILL.md` | Deterministic Verification Gate |
| **AC-4** | Durable JSON state validity | `Get-Content memory-bank/tasks.json -Raw \| ConvertFrom-Json \| Out-Null` exits `0` | Deterministic Verification Gate |
| **AC-5** | Crash-safe fresh-chat recovery | Fresh chat resumes current objective, blockers, and next action using `memory-bank/` alone with `0` `<appDataDir>` JSONL transcript reads | Deterministic Verification Gate |
| **AC-6** | KV-cache efficiency | `>= 70%` floor across multi-worker swarms (calibrated to `67–76.5%` measured `/swarm` worker telemetry); `>= 85%` stretch on linear single-agent turns (calibrated to `89.4%` `/teamwork` and `99.3%` coordinator telemetry) | Operational Telemetry Heuristic |
| **AC-7** | Clean Git state & hygiene | `git status --short` empty after between-session commits; `0` `log.md` files in Git repos; `0` unindexed temporary root files | Deterministic Verification Gate |

---

## 5. Harmonized Repo Remediation Backlog & Owner Approval Gates

*Ratification Status (`2026-12-23`):*
- **Gate A (9 items):** `RATIFIED & EXECUTED (2026-12-23)`
- **Gate B:** `RATIFIED & EXECUTED — Option 2 (Standalone Independent Repository, decoupled from zyne.store)`
- **Toggle 1:** `RATIFIED — Subagent-delegated every-turn commit and push + clean workspace every turn (except when Architect/owner explicitly advises otherwise)`
- **Toggle 2:** `RATIFIED — Placed at deliverables/2026-12-20-context-management-architecture-prd.md (Option A) and canonical Gemini Gem Knowledge export source; all repo files placed/named per Directory Tree specifications`

### Gate A — Baseline Cleanup & Factual Alignment *(RATIFIED & EXECUTED 2026-12-23)*
1. **Revert Smoke-Test Diff:** Remove uncommitted `[AUDIT-SMOKE-TEST]` entries from `memory-bank/activeContext.md` and `memory-bank/tasks.json`.
2. **Fix `raw/_index.md` Contradiction:** Remove `(or targeted line-range read)` from `raw/_index.md` L3 to align strictly with `AGENTS.md §3`.
3. **Add Universal Cold-Boot Bundle to `AGENTS.md §4`:** Insert one concise bullet defining the Turn-1 allowlist/denylist without adding any new `always_on` rule files.
4. **Add Windows PowerShell JSON Check:** Add `Get-Content memory-bank/tasks.json -Raw | ConvertFrom-Json | Out-Null` to `session-handover/SKILL.md`.
5. **Harmonize `24,000 B` vs. `46,080 B` Across All 6 Repo Files:** Fix the `24,000 bytes / 800 lines` conflation on `activeContext.md` in `memory-bank/activeContext.md`, `.agents/rules/context-governance.md`, `.agents/skills/context-window-architect/SKILL.md`, `memory-bank/context-architect-handover.md`, `deliverables/2026-12-19-context-architecture-consensus.md`, and `sessions/2026-12-19-context-management-migration.md`.
6. **Update Stale `ROOT.git` Metadata:** Replace `"git_remote_origin": "https://github.com/az4mary/ROOT.git"` in `memory-bank/tasks.json` and prune stale `ROOT.git` blocker notes in `memory-bank/activeContext.md` (live `git remote -v` is already `https://github.com/az4mary/context-management.git`).
7. **Prune 5x Duplicated Agreements #1–#7:** Replace multi-paragraph restatements in `memory-bank/activeContext.md` and `memory-bank/context-architect-handover.md` with a 1-line pointer to `AGENTS.md` and this canonical PRD.
8. **Clean Live Root Drift (`HEAD 64a861b`):** Delete temporary/superseded root files (`audit-bundle.txt`, superseded Turn-1 `context-management-architecture-prd.md`), and archive `Independent-Verbatim-Audit-repo.md` and `Independent-Audit-prd.md` under `raw/` with `raw/_index.md` updated.
9. **Re-Verify:** Commit with structured prefixes (`wiki:` / `handover:`), push, and run a fresh-chat read-only cold-boot delta check verifying AC-1 through AC-7.

### Gate B — `zyne.store` Parity Policy *(RATIFIED & EXECUTED 2026-12-23: Option 2)*
- **Option 1 — Preserve Strict `zyne.store` SHA-256 Parity:** *(Not selected)* Verify every H2 section of `wiki/context-window-management-guide.md` is `< 46,080` B without editing the guide, and defer splitting `.agents/skills/context-window-architect/SKILL.md`.
- **Option 2 — Decouple `context-management` as Canonical *(SELECTED & EXECUTED 2026-12-23)*:** Split `.agents/skills/context-window-architect/SKILL.md` into a lean functional router + `.agents/skills/context-window-architect/references/*.md` (no arbitrary KB cap), clarify `run_workflow` vs. deprecated `.agents/workflows/` and `transcript.jsonl` telemetry-only scope, and add a top-of-file read-ceiling guard banner to `wiki/context-window-management-guide.md` in `context-management` only.
- **Option 3 — Mirror Back to `zyne.store`:** *(Not selected)* Execute Option 2 in `context-management` and queue a follow-up parity sync to `zyne.store`, sequenced **after** (or coordinated with) Morgan Ellis's active `OPEN (0)` remediation gate so the `887`-line handbook patch anchors do not shift.

### Owner Ratification Toggles *(RATIFIED 2026-12-23)*
1. **Toggle 1 — Commit vs. Push Cadence *(RATIFIED)*:** Subagent-delegated every-turn `git commit` + `git push` + clean workspace (`git status --short` empty) every turn, except when Architect (owner) explicitly advises otherwise.
2. **Toggle 2 — Post-Ratification PRD Placement & Gem Knowledge Export *(RATIFIED — Option A)*:** Placed at `deliverables/2026-12-20-context-management-architecture-prd.md` (activating [deliverable-style.md](../.agents/rules/deliverable-style.md)) as the single canonical Gemini Gem Knowledge export source; all repository files placed/relocated/named per Directory Tree specifications.

---

## 6. Joint Co-Approval Record

- **Antigravity Lead (`Hannah Lindholm`):** APPROVED (`2026-12-20`) — All primary citations, Antigravity limits, live `HEAD 64a861b` ground truth, and evidence classifications verified.
- **Gemini Web (`Neon · High`, Thread `ec0a2d40d8b95622`):** APPROVED (`2026-12-20`) — All 7 Agreements, Point 8 ruling, 5 precision refinements, evidence classifications, and Gate A/B/Toggle definitions verified; zero remaining defects.
- **Owner Ratification:** `APPROVED (2026-12-23) — Ratified Gate A, Gate B Option 2 (completely independent repo separated from zyne.store), Toggle 1 (dedicated subagent commit & push every turn + clean workspace every turn unless Architect/owner advises otherwise), and Toggle 2 (all files placed/relocated/named per Directory Tree specifications).`
