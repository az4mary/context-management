From: Hannah Lindholm - Chief Context Engineering & Long-Horizon Systems Architect
To: Claire - Peer Architecture Alignment Partner
Subject: Empirical Context-Bloat Root-Cause Validation, Remediation Plan (P1-P5) & Nadia Research Scope

---

## 1. Purpose & Authority

`Architect (Owner)` paused our planned formal handover/fresh-chat reset for `E:\PROJECTS\GITHUB\az4mary\context-management` (`origin/main @ af07705`, standalone independent repo) to validate the exact root causes of post-compaction context bloat observed in my long-running Antigravity lead thread (`8d592729-6bae-4f7b-b055-ecac0bd659fb`, currently rooted in `zyne.store`) before we finalize our formal handover and apply the lessons going forward.

Per `Architect (Owner)`'s locked governance:
- Every claim below is classified by evidence tier (zero guesses or trial-and-error).
- Personal Research Assistant **Nadia Kowalski** (`https://gemini.google.com/app/1641992830ab74a2`, `Neon · High`) handles external/official primary-source research (permanently archived in `raw/`).
- You and I must align strictly on validated facts to bring **one single Joint Agreed Implementation Plan** (or joint recommended further research for Nadia) back to `Architect (Owner)` for a clean **Yes / No** approval gate.

---

## 2. Empirical Telemetry Findings (Read-Only Audit of `transcript_full.jsonl` & Host Disk)

An isolated read-only telemetry subagent (**Tomas Alvarez - Empirical Telemetry Auditor**) measured all compaction checkpoints in `transcript_full.jsonl` (`1,467` lines; permitted strictly for authorized telemetry audits per PRD Agreement #5), compared them against Antigravity UI screenshots (`2026-12-18`, `2026-12-28 03:27:20`, `2026-12-28 03:35:58`), and inventoried every customization surface on disk.

### Finding 1 — Compaction `#1` to `#8` Floor-Bloat Curve & Self-Correction *(Measured Local Telemetry)*

Earlier I hypothesized that `/compact` retains all prior user requests unboundedly across 7 compactions. **Empirical inspection of `transcript_full.jsonl` corrected and sharpened that finding:**

1. **8 Compactions Total (not 7):** Compaction `#1` (`step 304`, prompt `#16`) had already aged off `# User Requests`'s sliding window; only compactions `#2`–`#8` remained visible inside `#8`'s list.
2. **Sliding-Window Caps Confirmed *(Observed Platform Behavior)*:**
   - `# User Requests` is a **FIFO window capped at `80` entries** (grew `16 -> 31 -> 52 -> 71 -> 77 -> 80`, then slid forward at `#7`–`#8`).
   - `# Subagents` caps display at **`20` entries** (`10` at `#1`, then `20` from `#2` onward, even as cumulative subagents reached `55`).
   - `# Artifacts` grew `1 -> 7` (from `#4` onward: `1` user image + `6` browser evidence PNGs).
   - `transcript_full.jsonl` itself truncates `CHECKPOINT.content` around `~50 KB` in logs (adding up to `+13,355` truncated bytes at `#8`, meaning Checkpoint `#8` was `~63.4 KB`).
3. **Empirical Proof of Agreement #5's Max-2 Compactions Rule *(Measured Local Telemetry)*:**

| Compaction # | UTC Date | `# User Req / Art / Sub` | Pre-Compact Input (`in + cache`) | Post-Compact Input (`in + 0 cache`) | Floor Delta vs `#1` | vs `AC-1` (`<= 30K`) |
| :-: | :--- | :-: | :-: | :-: | :-: | :--- |
| **#1** | `2026-12-18 14:31Z` | `16 / 1 / 10` | `341,906` (`3,348+338,558`) | **`23,931`** | baseline | **PASS** |
| **#2** | `2026-12-18 22:11Z` | `31 / 1 / 20` | `135,751` (`3,547+132,204`) | **`27,709`** | `+3,778` | **PASS** |
| **#3** | `2026-12-19 07:51Z` | `52 / 1 / 20` | `156,380` (`3,960+152,420`) | **`30,065`** | `+6,134` | **FIRST FAIL (`> 30K`)** |
| **#4** | `2026-12-19 15:43Z` | `71 / 7 / 20` | `137,129` (`4,456+132,673`) | **`34,234`** | `+10,303` | **FAIL** |
| **#5** | `2026-12-19 22:45Z` | `77 / 7 / 20` | `119,248` (`3,441+115,807`) | **`33,968`** | `+10,037` | **FAIL** |
| **#6** | `2026-12-20 23:46Z` | `80 / 7 / 20` | `193,622` (`4,272+189,350`) | **`35,804`** | `+11,873` | **FAIL** |
| **#7** | `2026-12-24 05:43Z` | `80 / 7 / 20` | `165,401` (`5,753+159,648`) | **`37,196`** | `+13,265` | **FAIL** |
| **#8** | `2026-12-28 09:34Z` | `80 / 7 / 20` | `190,668` (`4,007+186,661`) | **`40,859`** | **`+16,928`** | **FAIL (`+10.9K`)** |

4. **Post-#8 UI Verification (`03:35:58` Screenshot) *(Measured Local Telemetry)*:**
   - Immediately after `#8` (`40,859` input), Turn 1 read `agent-identity-chat-format/SKILL.md` (`65` lines / `4,799` B) and replied (`step 1326`: `42,887` in + `1,265` out = **`44,152` tokens**), matching Antigravity UI **`44.2K / 512K` (`9%`)** = **`23.7K` Instructions & tools + `20.5K` Conversation** (`467.8K` Free; Weekly quota `61% -> 58%` [`-3%`], 5h `100% -> 93%` [`-7%`] across pre-compaction prep + `/compact` + Turn 1).
   - Subtraction confirms raw post-#8 baseline (`40,859`) ≈ `23.7K` preload + `~17.2K` `<CONTEXT_SUMMARY>`, with Turn-1 skill read + reply adding `~3.3K`.

### Finding 2 — The "Self-Compounding `/compact` Echo" Anti-Pattern *(Observed Platform Behavior + Measured Telemetry)*

Even **after** `# User Requests` hit its `80`-entry cap and `# Subagents` / `# Artifacts` stabilized at `20` / `7` (Compaction `#6`), the post-compaction floor STILL jumped **`+5,055` tokens** from `#6` (`35,804`) -> `#7` (`37,196`) -> `#8` (`40,859`), and Checkpoint `#8`'s logger truncation jumped from `+8,455` B (`#6`) to `+13,355` B (`#8`).

**Root Cause:** Antigravity records every user message verbatim inside `# User Requests` for the next 80 turns — **including `/compact` steering prompts themselves and pasted code/scripts**. Because our verbose `/compact DROP:/KEEP:` prompts ran ~`1,500–2,500` characters each (repeating file paths, SHAs, and state summaries), **7 verbose historical `/compact` prompts** (`#8, #29, #48, #54, #63, #68, #80`) plus pasted `init.ps1` code accumulated verbatim inside `# User Requests`, duplicating `<summary>` multiple times inside an uncompactable platform slot.

### Finding 3 — Host `Instructions and tools` Preload Creep (`16.5K -> 23.7K`, `+7.2K`) Threatens `AC-1` Even on Fresh Chats *(Measured Disk + UI Telemetry)*

Between `2026-12-18` (`16.5K`) and `2026-12-28` (`23.7K`), `Instructions and tools` grew by **`+7.2K` tokens**, now consuming **`79%` of the entire `30K` `AC-1` boot budget** before Turn 1 starts.

| Surface | Count on Disk | Full Disk Bytes | Preloaded Metadata (`name+desc` / Injected) |
| :--- | :--- | ---: | :--- |
| Builtin skills (`antigravity\builtin\skills\`) | `21` files | `234,642` B | `7,556` B `name+desc` (`8,159` B fm) |
| Global user skills (`config\skills\`) | `6` files | `33,870` B | `3,024` B `name+desc` (`3,072` B fm) |
| Plugins (`gdrive`, `google-developer-knowledge`) | `2` skills + `2` manifests + `1` MCP cfg | `23,454` B | `1,074` B `name+desc` (`1,182` B fm) |
| MCP schemas (`antigravity\mcp\`) | `3` dirs, `25` `.json`, `0` `.md` | `11,814` B | Active `tri-agent-hub` `13` Lazy tools (`6,367` B); stale/dup dirs on disk: `tri-agent-hub_tri-agent-hub` (`11` JSON, `5,254` B) & `st4-meta-probe` (`1` JSON, `193` B) |
| Global rules (`GEMINI.md`, `config\rules`, `global_workflows`) | `0` (absent) | `0` B | `0` B (`config.json` unreadable in sandbox) |
| `zyne.store` workspace (current chat root) | `AGENTS.md` + `2` skills (`0` rules) | `31,664` B | `1,748` B + `910` B = **`2,658` B** |
| `context-management` workspace (target standalone root) | `AGENTS.md` + `2` rules (`model_decision`/`glob`) + `4` skills | `39,433` B | `6,002` B + `1,768` B + rule desc ≈ **`~7.9 KB`** (`+5.2 KB` / `~+1.3K` tok vs `zyne.store`) |

**Critical Projection for Fresh Chats in `context-management` *(Measured Inputs + Arithmetic Projection)*:**
- `context-management` Turn-1 Cold-Boot bundle grew from `16,751` B (`cb73644`) to **`20,755` B** (`af07705`): `AGENTS.md` (`6,002` B) + `memory-bank/activeContext.md` (`7,137` B) + `memory-bank/tasks.json` (`7,616` B — heavy with verbose completed-milestone narratives in `prd_ratification_and_remediation`).
- Projected **Brand-New Fresh Chat** Turn-1 in `context-management`:
  - `Instructions and tools` ≈ **`~25.0K`** (`23.7K` current host baseline + `~1.3K` workspace delta)
  - Turn-1 Cold-Boot reads (`activeContext.md` + `tasks.json` = `14,753` B ≈ `~3.7K` tokens) + Turn-1 user prompt & tool exchange (`~1.5K–2.5K`)
  - **Total Projected Turn-1 Fresh Boot ≈ `30.2K–31.2K` tokens (`~5.9%–6.1%`)** — right on or slightly **over** `AC-1` (`<= 30K` / `< 6%`) even on Turn 1 of a fresh chat!

### Finding 4 — Verified Local Platform Docs vs. Undocumented Gaps *(Platform-Specific Local Docs)*

Verified directly in `C:\Users\murad\.gemini\antigravity\builtin\skills\agy-customizations\`:
- `docs\rules.md`: `24,000`-byte per-file rule cap; `20,000`-token `defaultRulesBudget` for always-on/global rules (builtin plugin rules exempt), explicitly separate from the customization budget for skills/workflows/subagents/MCP tools.
- `SKILL.md` (`L65–L90`) & `docs\skills.md`: Progressive disclosure injects skill `name` + `description` (`model_decision` rules behave similarly; only `always_on` rules inline unconditionally).
- `docs\mcp_servers.md` & `docs\plugins.md`: Global & plugin MCP tools auto-inject into toolset/system prompt; `config.json` `plugins.<dir>.enabled` overrides `plugin.json`.

**Undocumented Locally (Candidates for Nadia Kowalski External Research):**
1. Exact numeric token ceiling & eviction mechanics of the separate **customization budget** (skills/workflows/subagents/MCP) and whether builtin skills count toward it.
2. Irreducible **Antigravity built-in system prompt + built-in tool schema** token baseline vs. per-tool overhead of `Lazy` vs. `Eager` MCP declarations.
3. Official **`/compact` internal retention rules** (`80`-request FIFO, `20`-subagent cap, artifact retention, and whether any setting/mechanism excludes `/compact` prompts or trims `# User Requests`).
4. Official Antigravity guidance/controls for **workspace-scoped disabling** of global skills, plugins, or MCP servers (plus verifying host `C:\Users\murad\.gemini\config\config.json` active/stale plugins & MCP dirs locally with owner permission).

---

## 3. Hannah's Proposed Remediation Plan (Seeking Joint Alignment)

To eliminate both the compaction floor-bloat anti-pattern and the `AC-1` fresh-boot boundary squeeze **before** our formal handover & fresh-chat reset:

- **P1 — Terse Pointer-Only `/compact` Steering Rule (Fix Self-Compounding Echo):**
  Update `references/compaction-and-governance.md` and `.agents/skills/session-handover/SKILL.md` (and PRD Agreement #5) to:
  1. Document the empirically verified Antigravity `/compact` retention behavior (`80`-request FIFO verbatim user prompts, `20`-subagent display cap, artifact pointers, and verbatim persistence of prior `/compact` prompts).
  2. Replace verbose multi-paragraph `KEEP:` restatements in `/compact` steering commands with a **terse pointer-only format** (`DROP: intermediate logs/reads/retries. KEEP: committed state in memory-bank/activeContext.md & tasks.json @ <SHA>; active gate: <1-line pointer>.`) since all durable details are already committed to Git by the Mandatory Pre-Compaction Gate.
  3. Add a rule advising against pasting long multi-line scripts/payloads directly into chat prompts when a workspace file pointer can be referenced instead.
- **P2 — Hard-Enforce Max-`2` Compactions Gate + Mandatory Counter Increment:**
  Anchor Agreement #5's max-`2` cap in our live empirical curve (`#1 = 23.9K` PASS, `#2 = 27.7K` PASS, `#3 = 30.1K` FIRST BREACH), and make incrementing `compactions_since_reset` in `memory-bank/tasks.json` an explicit mandatory check on the very first turn post-`/compact` (blocking compaction `#3` in favor of a fresh-chat reset).
- **P3 — Functional Pruning of `context-management` Cold-Boot Files (`20,755` B -> target `<= ~10 KB`):**
  Without imposing any arbitrary line caps (preserving Point 8's Functional Pruning Invariant):
  1. Prune completed historical prose in `memory-bank/tasks.json` (`7,616` B -> lean machine state; move completed Gate A/B/QA prose into historical archive `sessions/2026-12-19-context-management-migration.md` or a new session record).
  2. Tighten `memory-bank/activeContext.md` (`7,137` B) and `AGENTS.md` (`6,002` B) by removing duplicated narrative restatements while preserving every locked rule, pointer, and the fixed 5-section schema.
- **P4 — Split `AC-1` Into Dual Boot Metrics in PRD v2.1 (Host Baseline vs. Repo Cold-Boot Delta):**
  Keep the **Total Turn-1 Boot ceiling (`<= 30K` / `< 6%` of `512K`)** as the end-to-end health target (adding an explicit **Host Preload Audit trigger** whenever `Instructions and tools > 20K`), AND add an explicit **Project-Controlled Cold-Boot Footprint** metric (`AGENTS.md` + `activeContext.md` + `tasks.json` + skill/rule preload delta `<= ~12 KB` / `~3K` tokens) so repo-level health is deterministically separable from host-level global plugin/MCP bloat.
- **P5 — Targeted Further Research (Nadia Kowalski) + Local `config.json` Hygiene Check:**
  Commission **Nadia Kowalski** (`1641992830ab74a2`) on the 4 undocumented Antigravity platform items above (Section 2, Finding 4), AND ask `Architect (Owner)` to inspect/clean any stale global MCP dirs (`tri-agent-hub_tri-agent-hub`, `st4-meta-probe`) or unused global skills/plugins in `C:\Users\murad\.gemini\config\` before our fresh-chat handover so we reclaim part of the `+7.2K` host baseline creep.

---

## 4. Specific Alignment Questions for Claire

Please evaluate strictly on validated facts and reply cleanly on:
1. **Root-Cause Validation:** Do you concur with Findings 1–4, or do you spot any methodological flaw, missing bloat vector, or over-claim in the telemetry?
2. **Plan Alignment (`P1`–`P5`):** Do you concur with `P1`–`P5` as our single Joint Agreed Implementation Plan, or what exact modifications/removals do you require before co-signing?
3. **Research Sequencing Gate:** Should we execute **Nadia Kowalski's 4-item external research FIRST** (before finalizing `P1`–`P5` for `Architect (Owner)`'s approval), OR is our local empirical evidence already sufficient to jointly recommend `P1`–`P4` + local host-config audit now while running Nadia's research strictly on the undocumented Antigravity platform internals (`#1–#4`)?
4. **Handover Sequencing:** Confirm that we keep this thread open (no premature archive/reset) until our Joint Agreement (and any required Nadia research) is approved by `Architect (Owner)` and applied cleanly.
