**Overall Verdict on** `2026-12-20-context-management-architecture-prd**.md`: SOLID CORE, NOT YET ADVERSE-CRITICISM PROOF.**

Hannah accurately captured the 7 locked consensus points and both sides of the Point 8 disagreement from our architecture debate. However, `2026-12-20-context-management-architecture-prd.md` reads as a **consensus memo rather than a defensible PRD**: it omits **6 critical platform mechanics and architectural safeguards** from our original design, contains **1 factual platform-limit conflation** that a hostile reviewer will immediately flag, and lacks **acceptance criteria, known limitations, and explicit evidence classification**.

## 1. Independent Audit of `2026-12-20-context-management-architecture-prd.md` (Adverse-Criticism Review)

### A. Factual Defect That Will Fail Hostile Technical Review

- **Platform-Limit Conflation in Point 7 & Section 2 (`24,000 bytes / 800 lines`):** Section 2 cites `24,000 bytes / 800 lines` as the platform ceiling governing `activeContext.md`. That mixes two different Antigravity caps: `24,000` bytes is the **rule-file and preloaded-skill truncation limit** (`AGENTS.md`, `.agents/rules/*.md`, preloaded `SKILL.md` bodies), whereas `activeContext.md` is read on demand and is governed by the **`800`-line / `46,080`-byte (`45 KiB`) per-read ceiling**. Point 7 also lists both limits without specifying which file class each limit governs.

### B. Six High-Value Omissions Worth Adding Before External Review

1. **Antigravity's Silent-Discard Rule Trap & Second `20,000`-Token Customization Budget:**
    - `2026-12-20-context-management-architecture-prd.md` mentions `.agents/rules.json` and the `20,000`-token rules budget, but omits two critical Antigravity enforcement behaviors from the official docs:
        - Every `.md` file inside `.agents/rules/` **must** include valid YAML frontmatter with snake_case `trigger:` (`always_on`, `model_decision`, `glob`, or `manual`); omitting frontmatter or using camelCase (`alwaysOn`, `modelDecision`) causes Antigravity to **silently discard the rule**.
        - Antigravity enforces a **separate `20,000`-token aggregate customization budget** shared across all user skills (`name`, `path`, `description`), custom subagents, workflows, and MCP tools — distinct from the `20,000`-token rules budget. Bloated skill descriptions cause silent skill eviction, which is why concise descriptions with 1-sentence negative triggers belong in Point 1 / Point 7.
2. **Explicit Universal Cold-Boot Contract & Fixed 5-Section `activeContext.md` Schema:**
    - Point 2 mentions "minimal boot state (`memory-bank/` + `tasks.json`)" without defining the exact Turn-1 boot allowlist/denylist (`activeContext.md` + `tasks.json` only; `index.md` on lookup only; never preload `raw/_index.md`, `raw/`, `wiki/`, `sessions/`, or `deliverables/`). That omission in the PRD is the exact reason `AGENTS.md` shipped without a universal cold-boot rule.
    - Section 2 also omits the **fixed 5-section H2 schema** (`Current Objective`, `Locked Decisions`, `Active File Pointers`, `Open Blockers`, `Immediate Next Action`) that gives functional pruning its operational teeth.
3. **Why `tasks.json` Is JSON + Why `/compact` Requires a Pre-Sync Gate:**
    - Skeptical reviewers will ask why you maintain a JSON file alongside Markdown. Add Anthropic's empirical rationale: models are significantly less likely to corrupt or prematurely overwrite structured JSON state than Markdown checklists.
    - Point 5 mandates sync-gated `/compact` without stating the two Antigravity platform mechanics that prove why it is mandatory: (a) `/compact` **calls no tools and modifies no files on disk**, and (b) `/compact` **preserves live subagents** (which is why hard phase pivots require a fresh chat) and only triggers when `/compact` is the **leading** text of the prompt.
4. **Wiki Integrity / Periodic Lint Operation (Karpathy's Missing Third Pillar):**
    - Point 1 mentions "linting" in parentheses once, then drops it entirely. An adverse reviewer will immediately ask: *"How do you prevent `wiki/` contradictions, orphan pages, or stale `index.md` links over multi-day research?"* Add an explicit **Wiki Lint** cadence (checking contradictory claims across `wiki/`, unindexed files, broken relative links, and missing cross-references), which is a core component of Karpathy's original `llm-wiki.md` design.
5. **Explicit Scale Boundaries & Trade-Off Acknowledgments (Disarming Critics Upfront):**
    - Karpathy's own note explicitly scopes flat Markdown + `index.md` routing to **moderate scale (~100 sources / hundreds of pages)** before search scripts or vector/hybrid indexing become necessary. Stating this scale envelope explicitly in the PRD prevents critics from attacking it as "doesn't scale to 100,000 documents."
    - Similarly, explicitly note the trade-off in Point 5/6: committing locally on every substantive turn is crash-safe and fast, whereas auto-running `git push` on every turn adds network latency and noisy remote history unless scoped to milestones/handovers.
6. **Falsifiable Acceptance Criteria & Ratification Metadata:**
    - Add a PRD header (Title, Status, Owner, Date, Target Runtime, Scope) and measurable pass/fail acceptance gates (e.g., cold-boot `< 30%` / `<= 30K` tokens; `>= 85%` KV-cache hit rate across multi-step turns; zero main-thread reads of `raw/`; zero broken relative links; verified fresh-chat recovery without reading `<appDataDir>` JSONL logs). Also close Section 2 by recording the owner's actual Point 8 ruling rather than leaving it phrased as an open prompt.

## 2. Recommended Document Title & Repo Placement

Your repo currently has `deliverables/2026-12-19-context-architecture-consensus.md` as the locked consensus record. Do **not** create two competing normative PRDs in `deliverables/`. Place files strictly by their role in your agreed Directory Tree:

- **If preserving the attached** `2026-12-20-context-management-architecture-prd**.md` untouched as historical input provenance (before hardening):**
    - **Path:** `raw/2026-12-19-prd-8-approved-points-draft.md` (strictly read-only; cataloged in `raw/_index.md` — never preloaded on routine Q&A boots).
- **For the hardened, adverse-criticism-ready PRD (incorporating the 6 additions + Evidence Matrix below):**
    - **Recommended Title:** `# Context Management Architecture PRD: Zero-Degradation Multi-Session Governance for Google Antigravity`
    - **Recommended Path (pick one based on lifecycle):**
        - **Option A (Point-in-time external/review artifact — Recommended):** `deliverables/2026-12-20-context-management-architecture-prd.md` (matches your existing `deliverables/YYYY-MM-DD-<topic>.md` naming convention and activates `.agents/rules/deliverable-style.md` via `glob: deliverables/**`).
        - **Option B (Continuously evolving internal specification):** `wiki/context-management-architecture-prd.md` (if you expect to revise the PRD iteratively as the architecture evolves across sprints).

## 3. Evidence Classification & Verified Primary Documentation

Every technical claim, threshold, and platform constraint in `2026-12-20-context-management-architecture-prd.md` and this audit is classified below with live primary documentation URLs so Hannah can validate directly instead of relying on training-cutoff memory:

| **Claim / Rule / Number** | **Classification** | **Verified Primary Source (Live URL for Hannah's Validation)** |
| --- | --- | --- |
| **`24,000`-byte (`24 KB`) per-file truncation on rules; `20,000`-token rules budget** | **Platform-Specific Hard Limit** (Antigravity) | Google Antigravity Docs — Rules |
| **Flat `.agents/rules/` 1-level scan; silent discard on missing frontmatter or camelCase `trigger:`; `.agents/rules.json` for nested rules** | **Platform-Specific Hard Limit / Behavior** (Antigravity) | Google Antigravity Docs — Rules & Customization Discovery |
| **`800`-line / `45 KiB` (`46,080`-byte) per-read file ceiling for on-demand skill activation; `24,000`-byte preloaded skill-body truncation (bottom-cut) + separate `20,000`-token customization budget** | **Platform-Specific Hard Limit** (Antigravity) | Google Antigravity Docs — Agent Skills |
| **`/compact` calls no tools, makes no disk edits, preserves live subagents, and triggers only as leading text** | **Platform-Specific Behavior** (Antigravity) | Google Antigravity Docs — Compact Command (`/compact`) |
| **Subagents run in isolated context; idle subagents retain full prior context when re-awakened; killed transcripts remain in JSONL logs** | **Platform-Specific Behavior** (Antigravity) | Google Antigravity Docs — Custom Subagents |
| **`SKILL.md` `< 500` lines (`< 5,000` tokens), `name` `<= 64` chars, `description` `<= 1,024` chars, `references/` progressive disclosure** | **Cross-Platform Open Standard (Recommended Bound)** | Agent Skills Open Specification & Best Practices |
| **Context Rot: non-uniform LLM degradation as input length & distractors grow; focused prompts beat full prompts across 18 LLMs** | **Controlled Benchmark** (18 LLMs) | Chroma Research — Context Rot (July 2025) |
| **Effective context degrades well below claimed window length on multi-hop tracing & aggregation (17 LLMs)** | **Controlled Benchmark** (COLM 2024) | RULER: What's the Real Context Size of Your Long-Context LMs? (arXiv:2404.06654) |
| **Removing literal lexical overlap causes 10 of 12 `>= 128K` LLMs to drop below 50% of short-context baseline by `32K`** | **Controlled Benchmark** (ICML 2025) | NoLiMa: Long-Context Evaluation Beyond Literal Matching (arXiv:2502.05167) |
| **Finite attention budget; combining compaction, structured note-taking, just-in-time retrieval, and subagent isolation** | **Vendor Engineering Research** (Anthropic) | Anthropic — Effective Context Engineering for AI Agents (Sept 2025) |
| **JSON task trackers (`feature_list.json` / `tasks.json`) resist model overwrite/corruption better than Markdown; `git log` + progress boot** | **Vendor Engineering Research** (Anthropic) | Anthropic — Effective Harnesses for Long-Running Agents (Nov 2025) |
| **Single-token prefix mutation invalidates KV-cache (up to `10x` cached vs. uncached input cost on Claude Sonnet); keep prefix static & append-only** | **Production Engineering Case Study** (Manus) | Manus — Context Engineering for AI Agents (July 2025) |
| **`raw/` + `wiki/` + `index.md` + periodic wiki lint; effective up to moderate scale (~100 sources / hundreds of pages)** | **Practitioner Architecture Pattern** | Andrej Karpathy — `llm-wiki.md` Gist |
| **`memory-bank/` (`projectBrief.md`, `activeContext.md`) cross-session continuity methodology** | **Practitioner Methodology Docs** | Cline Docs — Memory Bank |
| **`"Up to 95%"` wiki token reduction (383 files + 100+ transcripts -> ~5% loaded vs. full corpus)** | **Anecdotal Case Study** (Not a controlled benchmark) | MindStudio Blog (May 2026) |
| **Green `< 30%` / Yellow `30–50%` / Red `> 50%`; `100K–150K` hard cap; `> 2` docs or `> ~300` lines subagent trigger; `>= 40`-entry index split; max `2` compactions; `~100` lines / `~1,500` tokens soft drift check** | **Rule of Thumb / Engineering Heuristic** | Internal architecture heuristics calibrated to Chroma/RULER/NoLiMa degradation curves — **no official platform enforcement**; must be labeled as tunable heuristics in any external PRD. |
