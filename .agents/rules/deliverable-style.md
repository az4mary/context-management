---
trigger: glob
glob: deliverables/**
description: Formatting, citation, and verification standards for finished deliverables in context-management.
---

# Deliverable Formatting & Verification Standards (`context-management`)

All finished decision records, audits, blueprints, and external outputs saved under `deliverables/` must conform to these standards before being marked complete or committed.

## 1. Encoding, Line Endings & Markdown Hygiene

- **Encoding & Newlines:** Save strictly as **UTF-8 without BOM** with **LF (`\n`)** line endings (matching `.gitattributes`).
- **Relative Links:** Use workspace-relative Markdown links (e.g., `../wiki/context-window-management-guide.md`, `../raw/handbook-independent-audit.md`) so links remain valid across machines and GitHub web views.
- **KaTeX / Dollar-Sign Safety:** Escape literal currency symbols in prose as `\$` (e.g., `\$100`) and wrap shell variables/identifiers in backticks (e.g., `$LASTEXITCODE`, `$HOME`)—never leave two unescaped `$` characters in the same prose paragraph.

## 2. Provenance & Evidence Discipline

- **Explicit Provenance:** Cite exact `wiki/` or `raw/` paths, source commit SHAs (when migrated or verified against Git), and conversation or consultation IDs where relevant.
- **Verified Measurements vs. Estimates/Anecdotes:** Explicitly separate empirically measured telemetry or official platform hard limits from estimates, rules of thumb, or anecdotal claims (e.g., label `"up to 95%"` wiki savings as anecdotal, never as a platform guarantee).
- **No Unverified Claims:** Never claim a file hash, line count, test pass, or external platform limit without verifying it directly in the active workflow.

## 3. Pre-Completion Verification Checklist

Before committing a deliverable with the `deliverable:` prefix:

- [ ] File uses UTF-8 without BOM and LF (`\n`) line endings.
- [ ] All relative Markdown links resolve to existing files inside `E:\PROJECTS\GITHUB\az4mary\context-management`.
- [ ] Every quantitative figure is tagged as verified telemetry, verified platform limit, or clearly labeled estimate/anecdote.
- [ ] `index.md` (or `deliverables/_index.md` once promoted) lists the new deliverable via coordinator-only write.
- [ ] `memory-bank/activeContext.md` and `memory-bank/tasks.json` reflect the completed deliverable.
- [ ] Committed with `deliverable: [First Name Last Name] <summary>` and pushed to `origin`.
