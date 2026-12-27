---
name: wiki-lint
description: >-
  Run periodic and phase-boundary Wiki Lint health checks across wiki/,
  index.md, raw/_index.md, .agents/, and memory-bank/ in context-management to
  detect broken links, contradictions, orphaned files, Jump Map drift, and
  ceiling violations. Do not use for ingesting new raw/ sources, routine Q&A
  lookups, or every-turn session handover sync.
---

# Wiki Lint — Operating Skill (`context-management`)

Use this skill periodically and at every phase boundary inside `E:\PROJECTS\GITHUB\az4mary\context-management` (Agreements #1, #4, #7) to keep the knowledge base internally consistent, navigable, and compliant with verified Antigravity platform limits.

## 1. Execution Discipline (Subagent Isolation — Agreement #3)

1. **Never pull full `wiki/` or `raw/` files into the main coordinator window to lint them.**
2. Spawn a **fresh disposable subagent** (lightweight fast tier for deterministic link/hash/regex checks; higher-reasoning tier for contradiction and semantic audits) scoped strictly to `E:\PROJECTS\GITHUB\az4mary\context-management`.
3. Keep all index repairs (`index.md`, `raw/_index.md`, or promoted per-folder `*_index.md`) **coordinator-only** to prevent parallel write races.

## 2. Mandatory Wiki Lint Checklist (Agreement #4 & AC-1–AC-7)

Verify every item and report exact `PASS` / `FAIL` counts plus file:line evidence for any finding:

1. **Orphan & Index Parity:**
   - Every file in `wiki/`, `deliverables/`, and `sessions/` is indexed in `index.md` (or its promoted per-folder `_index.md` when entries `>= 40` or parallel subagents are active).
   - Every file in `raw/` (except `raw/_index.md`) is indexed in `raw/_index.md` with exact LF-deterministic SHA-256 parity against its Git blob.
   - Zero `log.md` files, zero deprecated `.agents/workflows/` files, and zero stray temporary artifacts at the repository root.
2. **Links, TOC Anchors & Jump Map Parity:**
   - All relative Markdown links resolve to existing files on disk.
   - All internal `#anchor` TOC links match live headings.
   - Every heading listed in `.agents/skills/context-window-architect/SKILL.md`'s Heading-Based Jump Map matches an exact verbatim `## ` heading in `wiki/context-window-management-guide.md`.
3. **Platform Ceiling & Metadata Hygiene:**
   - Turn-1 cold-boot allowlist (`AGENTS.md` + `memory-bank/activeContext.md` + `memory-bank/tasks.json`) remains well under `30K` tokens.
   - Every rule file (`AGENTS.md`, `.agents/rules/*.md`) and `SKILL.md` stays well under `24,000` bytes (and skills under the `500`-line portability bound) with valid YAML frontmatter (snake_case `trigger:` on rules; concise 1-sentence negative triggers on all skills).
   - Every `## ` section in `wiki/context-window-management-guide.md` fits under `read_file`'s `800`-line / `46,080`-byte ceiling.
   - `memory-bank/activeContext.md` preserves the exact 5-section H2 schema with no stale line-count hardcodes or duplicated agreement blocks.
   - `memory-bank/tasks.json` parses cleanly in Windows PowerShell 5.1 (`Get-Content memory-bank/tasks.json -Raw | ConvertFrom-Json | Out-Null`).
4. **Contradiction & Line-Ending Determinism Check:**
   - Flag contradictory statements, stale hardcoded line counts, or superseded facts lacking explicit archival/superseded labels.
   - Verify all tracked text files use LF (`i/lf w/lf`, zero UTF-8 BOM, zero CRLF).

## 3. Remediation & Clean-Workspace Commit (Agreements #5, #6)

1. Apply only authorized surgical fixes (never edit `raw/` immutable sources, and never apply gated handbook remediation patches without explicit owner authorization).
2. Update `memory-bank/activeContext.md` and `memory-bank/tasks.json` if lint changed repository state, then delegate `git commit` (`wiki:` or `handover:`) and `git push` to the dedicated Git subagent so `git status --short` stays empty (except when the Architect/owner explicitly advises otherwise).
