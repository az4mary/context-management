---
trigger: model_decision
description: Quantitative context bands, subagent isolation, sync-gated /compact, and functional pruning rules for long-horizon work in context-management.
---

# Context Governance Rule (`context-management`)

Apply these operational guardrails (aligned with Canonical Agreements #1–#7 and the Owner-Adopted Functional Pruning Ruling) to every multi-turn, multi-file, or long-horizon task inside `E:\PROJECTS\GITHUB\az4mary\context-management`.

## 1. Skills, Flat Tree & No `log.md` (Agreements #1, #2, #6)

- **Agreement #1:** Use modern `.agents/skills/<name>/SKILL.md` + native `/compact` rather than deprecated `.agents/workflows/`.
- **Agreement #2:** Keep the flat single-level workspace strictly separated (`raw/`, `wiki/`, `sessions/`, `deliverables/`, `memory-bank/` + `tasks.json`, lean static `AGENTS.md`).
- **Agreement #6:** Drop `log.md` in Git-backed workspaces; write strictly to the 4 active write surfaces (`wiki/`, `deliverables/`, `sessions/`, `memory-bank/`) plus read-only `raw/` on ingest, using structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`) inspected via `git log --oneline -n 20`.

## 2. Subagent Isolation & Two-Stage Index Scaling (Agreements #3, #4)

- **Agreement #3 (Subagent Isolation):** Any task reading `raw/`, `> 2` documents, or `> ~300` combined lines MUST run in a **fresh disposable subagent** per batch returning `<= 1,500`-token distilled briefs (or writing directly to target `wiki/` files). Never reuse idle subagents holding raw history. Select each subagent's **model and thinking level strictly based on task requirements** (fast lightweight tiers for deterministic mechanical tasks like file operations, link checks, and Git commit/push; higher-reasoning models/thinking levels for complex synthesis, architectural judgment, and hostile verification). Reserve separate chats strictly for interactive triage, Day-0 bulk onboarding, or hard phase pivots. Only the coordinator writes `index.md` and `*_index.md`.
- **Agreement #4 (Two-Stage Index Scaling):** `raw/_index.md` is split on Day 1 (never preloaded on routine Q&A boots). Keep `index.md` single-file while `< 40` entries; auto-promote to a Master Map + per-folder `_index.md` files at `>= 40` entries or whenever running parallel subagents.

## 3. Crash-Safe Handover, Quantitative Bands & Sync-Gated `/compact` (Agreement #5)

Never rely on percentage fill alone on `512K` or `1M` windows—effective reasoning degrades well before physical capacity:

| Band | Window Fill (`%`) | Hard Absolute Ceiling | Required Action |
| :--- | :--- | :--- | :--- |
| **Green** | `< 30%` | Routine target `<= 65K` tokens | Normal operation; isolate heavy reads to fresh disposable subagents. |
| **Yellow** | `30–50%` | `65K–100K` tokens | Stop broad reads; sync state to `memory-bank/` + Git; prefer `edit_file`; prepare sync-gated `/compact`. |
| **Red** | `> 50%` | **`100K–150K` hard absolute ceiling** | **Halt new work immediately.** Externalize durable state, commit/push to Git, and force a fresh-chat reset. |

- **Universal Cold-Boot Contract:** On Turn 1, the main coordinator loads ONLY `memory-bank/activeContext.md` and `memory-bank/tasks.json` (plus auto-injected `AGENTS.md`), consulting `index.md` on lookup only, and MUST NEVER preload `raw/_index.md`, `raw/`, `wiki/`, `sessions/`, or `deliverables/` on boot.
- **Every-Substantive-Turn Handover:** Surgically update `memory-bank/activeContext.md` + `memory-bank/tasks.json` (validated via Windows PowerShell 5.1 `Get-Content memory-bank/tasks.json -Raw | ConvertFrom-Json | Out-Null`) on every substantive turn (skip pure no-op/clarifying turns), then assign a dedicated subagent to commit and push to `origin` so the workspace stays clean (`git status --short` empty) every turn, except when the Architect (owner) explicitly advises otherwise. **Never rely on out-of-workspace native JSONL transcripts as crash fallback.**
- **Sync-Gated `/compact` (Max 2):** Before emitting `/compact`, run `git status --short`, flush durable state to `memory-bank/` + `wiki/`, commit (`handover:`), and push to `origin`. Cap at **`2` compactions** (`compactions_since_reset` in `tasks.json`) before forcing a fresh-chat reset. Always present `/compact` as **plain copy-pasteable text**—never inside a fenced code block (which attaches `@[code_block]` instead of firing `/compact`).

## 4. Functional Pruning Invariant (Open Item Ruling — Owner-Adopted)

- **Fixed 5-section schema:** `memory-bank/activeContext.md` MUST maintain exactly five top-level sections: `Current Objective`, `Locked Decisions`, `Active File Pointers`, `Open Blockers`, and `Immediate Next Action`.
- **Purely functional pruning:** Keep `activeContext.md` lean strictly by function—promote resolved items to `wiki/` (or `sessions/`) or delete obsolete notes outright.
- **No arbitrary line/token limits:** Do **not** impose arbitrary soft or hard caps (no `100`-line or `150`-line limit) on `activeContext.md` or specialist handovers; enforce numeric bounds strictly at verified platform hard limits—`read_file`'s `800`-line / `46,080`-byte per-read ceiling for `activeContext.md` and specialist handovers, distinct from the `24,000`-byte per-file preload truncation limit for rule files (`AGENTS.md`, `.agents/rules/*.md`) and preloaded `SKILL.md` bodies.

## 5. Platform-Spec Rigor, Immutable Prefix & Gemini Web Rule (Agreement #7)

- **Verified Platform Specs:** Respect the `20,000`-token aggregate rules budget, `24,000`-byte rule preload truncation ceiling, `.agents/rules.json` / `.agents/rules/*.md` configuration format, `800`-line / `46,080`-byte `read_file` single-read ceiling, and `500`-line skill portability recommendation.
- **Claims Hygiene & Lean Routers:** Label anecdotal claims explicitly (`"up to 95%"` wiki token savings is anecdotal, not a platform guarantee). Keep `SKILL.md` as a lean router with verbatim heading Jump Maps.
- **Immutable Prefix Law:** Never edit `AGENTS.md` or `always_on` rules mid-session so KV-cache prefixes stay intact.
- **Gemini Web High-Thinking (`Neon · High`) Rule:** Never click Stop or Redo during thinking; perform a single clean page reload only if the UI stalls after an extended passive wait.
