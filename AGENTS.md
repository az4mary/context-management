---
description: Lean static project router, isolation boundary, Git workflow, and context governance guardrails for context-management.
---

# `context-management` Repository Rules

## 1. Workspace Boundary (Strict)

- **Never read or write any files outside `E:\PROJECTS\GITHUB\az4mary\context-management`** (flat single-project repository; 1 repo per project) without explicit owner authorization.
- Keep all documentation, plans, scratch scripts, and outputs strictly inside `E:\PROJECTS\GITHUB\az4mary\context-management`. Never write artifacts to `<appDataDir>\brain\`, OS temp directories, Desktop, or external repositories.

## 2. Flat Single-Level Tree & Skills Architecture (Agreements #1, #2, #4)

- **Modern Skills Over Legacy Workflows (Agreement #1):** Use progressive-disclosure `.agents/skills/<name>/SKILL.md` + native `/compact` rather than deprecated `.agents/workflows/`.
- **Flat Single-Level Workspace (Agreement #2) & Two-Stage Index Scaling (Agreement #4):**

| Path | Role | Write Policy |
| :--- | :--- | :--- |
| `raw/` | Immutable source artifacts (`raw/_index.md` split on Day 1) | **Strictly read-only** after ingestion |
| `wiki/` | Synthesized living knowledge & canonical handbooks | Surgical edits (`wiki:` commits) |
| `sessions/` | Dated cold archival snapshots (`YYYY-MM-DD-<topic>.md`) | Append-only per session close/pivot |
| `deliverables/` | Finished decision records, audits, and external outputs | Final verified artifacts (`deliverable:`) |
| `memory-bank/` | Live state (`projectBrief.md`, `activeContext.md`, `tasks.json`, specialist handovers) | Updated every substantive turn (`handover:`) |
| `.agents/` | On-demand `rules/` and `skills/` loaded by trigger | Edit only between sessions |
| `index.md` | Active Day-1 catalog (`< 40` entries; auto-promotes at `>= 40` or parallel subagents) | **Coordinator-only** writes |
| `README.md` | Repository overview and human-readable navigation guide | Update on structural milestones |

## 3. Subagent Isolation & Coordinator-Only Indexes (Agreement #3)

- Heavy reads (`raw/`, `> 2` documents, or `> ~300` combined lines) MUST run in **fresh disposable subagents** per batch returning distilled briefs (`<= 1,500` tokens) or writing directly to target `wiki/` files. Never reuse idle subagents carrying raw history.
- **Task-driven subagent model & thinking-level selection:** Choose each subagent's model and thinking level strictly based on task requirements (lightweight fast tiers for deterministic mechanical tasks like file moves, grep/link checks, and Git commit/push; higher-reasoning models and thinking levels for complex synthesis, architectural judgment, and hostile QA verification — never a blanket one-size-fits-all tier).
- Reserve separate chats strictly for interactive triage, Day-0 bulk onboarding, or hard phase pivots.
- **Coordinator-only index writes:** Only the coordinating agent updates `index.md` and `*_index.md` to prevent parallel merge races.

## 4. Crash-Safe Handover, Context Bands & Sync-Gated `/compact` (Agreement #5 + Functional Pruning)

- **Universal Cold-Boot Contract (Turn-1 Allowlist / Denylist):** Turn-1 main coordinator loads ONLY `memory-bank/activeContext.md` and `memory-bank/tasks.json` (plus auto-injected `AGENTS.md`), consulting `index.md` on lookup only; MUST NEVER preload `raw/_index.md`, `raw/`, `wiki/`, `sessions/`, or `deliverables/` on boot.
- On every substantive turn (skip pure no-op/clarifying turns), surgically update `memory-bank/activeContext.md` (fixed 5-section schema; purely functional pruning with no arbitrary line/token caps) + `memory-bank/tasks.json` (validating JSON via PowerShell 5.1 `Get-Content memory-bank/tasks.json -Raw | ConvertFrom-Json | Out-Null`), then **assign a dedicated subagent to commit and push every turn** so the workspace is completely clean (`git status --short` empty) after every turn, except when the Architect (owner) explicitly advises otherwise. **Never rely on out-of-workspace native JSONL transcripts as crash fallback.**
- Enforce quantitative bands (`< 30%` Green, `30–50%` Yellow, `> 50%` Red) paired with a **`100K–150K` hard absolute ceiling**.
- Enforce sync-gated `/compact` (commit/push first; plain-text paste rule; max `2` compactions before forcing a fresh-chat reset).

## 5. Four Active Write Surfaces & No `log.md` (Agreement #6)

- Active work writes strictly to four surfaces: `wiki/`, `deliverables/`, `sessions/`, and `memory-bank/` (plus `raw/` only when ingesting new immutable sources).
- **Never create `log.md` in this Git repository.** Inspect chronological history via `git log --oneline -n 20` using structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`).

## 6. Platform-Spec Rigor & Immutable Prefix Law (Agreement #7)

- Enforce verified platform bounds (`20,000`-token rules budget, `24,000`-byte rule preload truncation, `.agents/rules.json` / `.agents/rules/*.md`, `800`-line / `46,080`-byte `read_file` ceiling, `500`-line skill portability recommendation) and label anecdotal claims explicitly (`"up to 95%"` wiki savings is anecdotal).
- Keep `SKILL.md` lean with verbatim heading Jump Maps; **never edit `AGENTS.md` or `always_on` rules mid-session** (protects KV-cache prefix reuse).
- **Gemini Web High-Thinking (`Neon · High`) Rule:** Never click Stop or Redo during thinking; perform a single clean page reload only if the UI stalls after extended passive wait.

## 7. Git Workflow & Agent Identity

- **Adopt a realistic first and last name with a job title:** `[First Name Last Name] - [Job Title]`.
- **Every-Turn Subagent Commit & Push (Clean Workspace Rule):** On every turn, assign a dedicated Git subagent to stage, commit verified work using `<prefix>: [First Name Last Name] <summary>` (`ingest:`, `wiki:`, `deliverable:`, or `handover:`), push to `origin`, and confirm `git status --short` is empty so the workspace stays completely clean every turn—except when the Architect (owner) explicitly advises otherwise.
