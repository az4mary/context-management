### 1. Final Locked Agreements

1. **Modern `.agents/skills/` Over Legacy Workflows**
    - Drop deprecated `.agents/workflows/` completely; package reusable routines (ingestion, handover, linting) as `.agents/skills/<name>/SKILL.md` plus native `/compact`.
2. **Flat Workspace Separation ("Map, Not an Encyclopedia")**
    - Keep a flat top-level layout isolating immutable `raw/`, distilled `wiki/`, archived `sessions/`, finished/draft `deliverables/`, and minimal boot state (`memory-bank/` + `tasks.json`), paired with a lean, static `AGENTS.md` (routing + hard guardrails only).
3. **Subagent Isolation as Primary Defense (Over Manual Disposable Chats)**
    - Delegate heavy reads/ingestion (`raw/`, `> 2` docs, or `> ~300` lines) to disposable Antigravity subagents so raw payloads never enter the main coordinator window.
    - **Added Antigravity guardrails:** Spawn a fresh subagent per ingestion batch (don't reuse idle subagents with accumulated raw history) and keep index updates coordinator-only (prevent parallel write races).
    - **Narrow exceptions where a separate user chat still wins:** interactive high-judgment triage of messy sources, Day-0 bulk onboarding before the main thread exists, and hard phase pivots (e.g., exploration → final drafting).
4. **Two-Stage Index Scaling (`raw/_index.md` Split Early)**
    - Split `raw/_index.md` on Day 1 so raw source catalogs never load on routine Q&A boots.
    - Keep a single root `index.md` for `wiki/`, `deliverables/`, and `sessions/` while `< 40` entries; auto-promote to a tiny Master Directory Map + per-folder `_index.md` at `>= 40` entries **or** as soon as parallel subagents run.
5. **Crash-Safe Substantive-Turn Handover + Quantitative Bands + Sync-Gated `/compact`**
    - Update live handover state (`activeContext.md` + `tasks.json`) on **every substantive turn** (any new finding, decision, file edit, blocker, or next-step shift), skipping only pure no-op / clarifying turns where zero handover fields change.
    - **No reliance on native JSONL transcripts** as a crash fallback (breaks strict workspace isolation and reintroduces context rot on cold recovery).
    - Use quantitative context bands (Green `< 30%`, Yellow `30–50%`, Red `> 50%`) paired with an absolute token ceiling (`100K–150K` depending on task). Run sync-gated `/compact` in Yellow (always sync durable files to disk first; max `2` compactions before a fresh reset) and force a fresh-chat reset in Red or on phase shifts.
6. **Eliminate Redundant Write Surfaces (`log.md` Dropped in Git Repos)**
    - In Git-backed workspaces, drop `log.md` and use structured commit prefixes (`ingest:`, `wiki:`, `deliverable:`, `handover:`) + `git log --oneline -n 20` to prevent sync drift. Keep `log.md` only in non-Git vaults.
7. **Platform-Spec Rigor, Verbatim Heading Jump Maps, & KV-Cache Protection**
    - Distinguished verified Antigravity docs limits (`20,000`-token rules budget, `24,000`-byte preload truncation, `.agents/rules.json` for nested rules, `800`-line / `46,080`-byte read ceiling, `500`-line recommended skill portability bound) from anecdotal estimates (`"up to 95%"` wiki savings is a community case study, not a controlled benchmark).
    - Keep `SKILL.md` as a lean router pointing to reference docs via **verbatim Markdown headings** (never hardcoded line numbers, which drift on edits).
    - Keep `AGENTS.md` and all `always_on` rules **strictly immutable mid-session** so KV-cache prefix reuse stays intact.

---

### 2. The Single Unresolved Disagreement (Your Decision)

**Topic:** Whether live handover (`activeContext.md`) should have a **non-blocking soft size drift alarm** beyond functional pruning.

- **What we both agree on:** Require the **functional pruning invariant** (promote resolved items to `wiki/` or delete them to counter LLM append bias), and avoid rigid mandated filenames or hard arbitrary line caps.
- **Gemini Web (`Neon · High`) position:** Waiting until real platform ceilings (`24,000` bytes / `800` lines) gives no early warning against gradual LLM append bias (models accumulating hundreds of lines of plausibly "active" bullets that bloat every cold-start boot). Recommends a **non-blocking soft drift check** (audit for pruning if boot state crosses `~100` lines / `~1,500` tokens).
- **My (Hannah's) position:** Enforce **function + active pruning** without any arbitrary line/token number (`100` or `150` lines), and apply hard numeric limits **only** where real platform limits exist (`24,000` bytes / `800` lines) — aligning with your rule not to impose arbitrary line targets on smart agents.
