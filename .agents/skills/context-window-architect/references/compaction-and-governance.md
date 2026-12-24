# Compaction, Operational Rules & Governance Reference

On-demand operational reference for [SKILL.md](../SKILL.md). Canonical workspace policies and the Seven Canonical Locked Agreements live in [AGENTS.md](../../../../AGENTS.md) and [deliverables/2026-12-20-context-management-architecture-prd.md](../../../../deliverables/2026-12-20-context-management-architecture-prd.md).

## 1. Six Non-Negotiable Operational Rules

1. **Isolate heavy reads & research:** Never run bulk web scraping, multi-URL fetches, `raw/` sweeps, or broad scans in the main coordinator window. Spawn fresh disposable read-only sub-agents (or Antigravity's active `run_workflow` Python orchestration tool—distinct from deprecated Markdown `.agents/workflows/` files) returning **<= 1,500-token** distilled briefs or writing directly to `wiki/`.
2. **Never dump raw payloads into chat:** Large logs, CSVs, JSON responses, or HTML go to workspace files or code execution; keep only lightweight handles/summaries in context.
3. **Never double-write full files in one window:** Prefer surgical `edit_file` patches. If a major full-doc rewrite is needed after a prior write, reset into a fresh context window first.
4. **Reset cleanly between phases:** Do not launch a new `/goal` or major milestone inside an already-heavy (`> 70K`) thread. Sync `memory-bank/`, archive to `sessions/`, delegate a clean commit/push, and boot a fresh window.
5. **1-turn toolchain & JSON validation check:** Verify available CLIs/runtimes in one lightweight check before running complex scripts and filter command stdout cleanly to avoid truncated log spam. On Windows PowerShell 5.1, validate JSON state files (e.g., `memory-bank/tasks.json`) in one line via `Get-Content -Raw <path> | ConvertFrom-Json | Out-Null` (`Test-Json` does not exist in PS 5.1).
6. **Follow the Anthropic vs. Cognition Law:** Parallelize **read-only** exploration/review; serialize **coupled writes** through a single writer (or frozen-interface Git worktrees with disjoint file ownership).

## 2. Independent 3-File Specialist Continuity & Platform Ceilings

- **Functional Pruning Invariant:** Govern `memory-bank/activeContext.md` (fixed 5-section schema) purely by **function**—promote resolved items to `wiki/` or delete—with **no arbitrary line or token limits** (no `100`/`150`-line soft or hard cap).
- **Platform Hard Ceilings (No Conflation):**
  - **Preload / Rules Ceiling (`24,000` bytes / `20,000`-token rules budget):** Applies to **rule files and preloaded `SKILL.md` bodies**. Keep `always_on` rules and preloaded skill bodies compact so nothing is silently truncated at boot.
  - **`read_file` Ceiling (`800` lines / `46,080` bytes):** Bounds on-demand reads of `memory-bank/activeContext.md`, `wiki/`, `SKILL.md`, and `references/*.md`.
- **Three Canonical Specialist Files (Prescribed by Function Only):** Prescribe every specialist agent's continuity triad strictly by **function**—never impose arbitrary file names, job titles, or line caps on external projects:
  1. **Progressive-Disclosure Operating Skill:** Control plane, intake gates, and heading-based Jump Map (e.g., `SKILL.md`).
  2. **Canonical Living Reference / Playbook:** Durable domain knowledge and blueprints (e.g., [context-window-management-guide.md](../../../../wiki/context-window-management-guide.md)).
  3. **Active Charter & Handover / Live State Record:** Crash-safe restart anchor and task ledger (e.g., `memory-bank/context-architect-handover.md` + `memory-bank/activeContext.md` + `memory-bank/tasks.json`).
- **Every-Turn Clean Workspace & Delegated Git Release:** Every substantive turn delegates `git commit` (`<prefix>: [First Name Last Name] <summary>`, using `ingest:`, `wiki:`, `deliverable:`, or `handover:`) and `git push` to a dedicated Git release subagent so `git status --short` is empty at turn end—except when the Architect (owner) explicitly advises otherwise.

## 3. Mandatory Pre-Compaction Gate & Targeted `/compact` Protocol

> **Empirical Benchmark (`2026-12-18`, Antigravity UI):** Targeted `/compact` reduced a live session from **`340.7K / 512K` (`67%`)** (`19.9K` instructions/tools, `320.8K` conversation, `171.3K` free) to **`24.8K / 512K` (`5%` Green Band)** (`16.5K` instructions/tools, `8.3K` conversation, `487.2K` free) — **`-315.9K` total (`-92.7%`)**, **`-312.5K` conversation (`-97.4%`)**, **`-3.4K` instructions/tools**, **`+315.9K` free recovered**, and **`0%` visible quota delta**.

- **Antigravity Mechanics & Plain-Text Paste Rule (Critical UI Gotcha):** `/compact` is a **user-only slash command**—agents cannot execute it directly and subagents cannot compact a parent thread. Present the command as plain copy-pasteable text (never paste a fenced code block into chat input, which attaches `@[code_block]` instead of firing `/compact`).
- **Mandatory Pre-Compaction Gate (Non-Bypassable Before Every `/compact`):** Never skip pre-compaction or rely on lossy `/compact` summaries to preserve verbatim code diffs, exact governance gates, or chat-only decisions. Before emitting the plain-text `/compact` steering command:
  - **Clean-Tree & Durable Git Externalization:** Run `git status --short` to catch stray artifacts, sync `memory-bank/activeContext.md` + `memory-bank/tasks.json` (incrementing `compactions_since_reset` once compacted) + specialist handover, and delegate commit (`handover:`) + push to `origin` via the Git release subagent (unless the Architect/owner explicitly advises otherwise).
  - **Read-Only / No-Write Caller Exception:** If a caller requests `/compact` under a "read-only" or "chat-only" constraint, **never silently skip pre-compaction**—surface lossy-compression and dirty-tree risks upfront, run read-only `git status --short`, and require explicit owner sign-off to either (a) commit first (recommended) or (b) accept the zero-write exception with external backups.
- **Decision Rule (Isolation vs. `/compact` vs. Full Fresh Reset):**
  - **Prevent bloat first:** Use fresh disposable `research`/`self` subagents so the main thread stays `<= 65K`.
  - **Sync-Gated `/compact` (Max 2):** Use in Yellow (`65K–100K`) only after committing durable state to Git and while `compactions_since_reset < 2`.
  - **Force Fresh-Chat Reset:** Mandatory once `compactions_since_reset == 2`, upon entering Red Band (`> 50%` or `100K–150K`), on major phase shifts, for permanent role transitions, or after corrupted/conflicting reasoning loops.

### Reusable `/compact` Steering Template (`DROP:` / `KEEP:` Pattern)

Replace `<...>` and send/paste as **plain text** (never a fenced block):

```text
/compact Focus strictly on retaining final durable pointers and discarding all intermediate bloat:
DROP: <raw scrapes/fetches, failed CLI/test retries, redundant search summaries, full write_file/edit payloads, raw subagent listings, partial or superseded file reads>.
KEEP: (1) Canonical file paths, line counts, and verified Git commit SHAs on origin/main; (2) Active subagent/successor conversation IDs and key runtime config; (3) Verified empirical metrics and architectural decisions; (4) Open blockers, unapplied proposals, and exact next actions.
```
