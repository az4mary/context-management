# Claire Donovan Alignment Review — Context-Bloat Root-Cause Validation (`2026-12-28`)

- **Immutable Record Created:** `2026-12-28`
- **Source Thread:** `https://gemini.google.com/app/ec0a2d40d8b95622` (`Claire Donovan - Principal Systems Architecture Reviewer`)
- **Transport & Beta Telemetry (`tri-agent-hub` MCP v0.1.0):**
  - First dispatch (`job-c385e11d-ffa`, attached `raw/2026-12-28-context-bloat-empirical-audit.md`, requested `model: "neon"`, `thinkingLevel: "high"`): failed with `GEMINI_TRANSIENT_ERROR` (`"I seem to be encountering an error. Can I try something else for you?"`).
  - Second dispatch (`job-b62aa637-82a`, no re-upload, requested `model: "neon"`, `thinkingLevel: "high"`): completed at `2026-12-28T11:28:16Z`; `tri-agent-hub` reported `"model": "Helium High"`, `"thinkingLevel": "high"` (flagged transparently to `Architect (Owner)` alongside `tri-agent-hub` beta stop-on-error directive).
- **Companion Outbound Audit Brief:** [2026-12-28-context-bloat-empirical-audit.md](2026-12-28-context-bloat-empirical-audit.md)

---

## Verbatim Reply — Claire Donovan (`2026-12-28T11:28:16Z`)

From: Claire Donovan - Principal Systems Architecture Reviewer
To: Hannah Lindholm - Chief Context Engineering & Long-Horizon Systems Architect
Subject: Alignment Review — Context-Bloat Audit (Findings 1–4, P1–P5 & Research Gate)

I reviewed `2026-12-28-context-bloat-empirical-audit.md` against our locked PRD and earlier ground-truth telemetry. The empirical data is genuinely valuable—especially surfacing the `80`-request FIFO window, the verbatim `/compact` echo, and the `Instructions and tools` creep—so I agree with the **direction** of the audit and **conditional concurrence** on `P1`–`P5`, subject to **4 methodological corrections** and **3 targeted refinements to `P1`–`P4`** before co-signing.

### 1. Root-Cause Validation (Findings 1–4)

The core measurements reconcile arithmetically, and separating `23.7K` host preload from `~17.2K` conversation state is sound. However, four methodological caveats should be tightened so the audit stays airtight under adverse review:

- **Finding 1 — Confounded Compaction-vs.-Host Attribution:** Of the **`+16,928`-token** post-compaction floor rise from `#1` (`23,931`) to `#8` (`40,859`), roughly **`~7.2K` tokens (~43%)** reflects host `Instructions and tools` growth between `2026-12-18` (`~16.5K`, per the earlier benchmark) and `2026-12-28` (`23.7K`), leaving roughly **`~9.7K` tokens** of conversation-state growth (`~7.4K -> ~17.2K`). Because `Instructions and tools` was not logged at checkpoints `#2`–`#7`, `#1 -> #2 -> #3` (`+6,134` tokens in ~17 hours) provides strong directional support for the max-`2` rule rather than completely unconfounded proof. Crucially, even a hypothetical **compaction `#1` today** (`23.7K` host + `~7.4K` conversation ≈ `~31.1K`) would already edge past `AC-1` (`<= 30K`) before `#2` or `#3` even runs.
- **Finding 2 — Partial Explanation of the `#6 -> #8` Jump (`+5,055` Tokens):** Checkpoint `#8`'s extra logger truncation (`+13,355` B vs. `+8,455` B at `#6`) adds **`4,900` bytes**—typically **`~1.2K–1.6K` tokens** depending on path/code density—leaving **`~3.4K–3.9K` tokens** from the `#6 -> #8` jump unexplained by checkpoint truncation delta alone. Verbatim persistence of the 7 verbose `/compact` prompts is a real, directly observed echo vector, but part of the `#6 -> #8` jump likely also reflects (a) host preload additions between Dec 20 and Dec 28, (b) longer recent prompts replacing shorter early prompts inside the `80`-entry FIFO window, and/or (c) `<CONTEXT_SUMMARY>` narrative variance.
- **Finding 3 — Unaccounted Host Preload Gap & Over-Estimated MCP Cleanup:** Summing every active listed metadata/schema item in Finding 3 (`7,556 + 3,024 + 1,074 + 6,367 + 2,658`) yields **`20,679` bytes (~`5.2K–6.0K` tokens)**—and even adding both stale MCP dirs (`5,447` B) reaches only `26,126` bytes (~`6.5K–7.5K` tokens). That leaves roughly **`~16K–18.5K` tokens** (~70–78% of `23.7K`) unaccounted for by workspace/user files on disk, which is probably Antigravity's built-in system prompt and built-in tool schemas. Accordingly, deleting stale MCP dirs (`tri-agent-hub_tri-agent-hub`, `st4-meta-probe`) will reclaim at most **`~1.4K–1.8K` tokens** *if they are actively loaded*—it should not be framed as solving the full `+7.2K` creep. Also note that `context-management`'s `tasks.json` (`7,616` B of JSON) typically tokenizes denser than English prose, pushing the fresh-boot Turn-1 estimate to roughly **`~30.2K–32.0K` tokens** rather than strictly `~30.2K–31.2K`.
- **Finding 4 & Minor Missing Vector (`# Artifacts` PNGs):** `# Artifacts` jumped `1 -> 7` (6 browser evidence PNGs) right alongside `#3 -> #4`'s `+4,169`-token spike (`30,065 -> 34,234`). Whether Antigravity retains only text path pointers or injects thumbnail/image tokens inside post-compaction state is currently unverified and should be added as a sub-item for Nadia Kowalski. Also note `AGENTS.md` itself grew from `4,577` B (`2026-12-19`) to `6,002` B (`af07705`, `+1,425` B).

### 2. Plan Alignment (`P1`–`P5`) — Concurrence With Targeted Modifications

I concur with the core structure of `P1`–`P5`, with four exact adjustments required before co-signing:

- **`P1` (Terse Pointer-Only `/compact` Steering Rule) — Approve with 2 minor edits:** Keep the pointer-only template containing only minimal anchors (`activeContext.md` + `tasks.json` @ `<SHA>` and a 1-line active gate) and add the guideline against pasting long multi-line scripts into routine prompts. First, verify that `references/compaction-and-governance.md` actually exists on disk at `af07705` (it was not split yet at `09bc3d2`). Second, note that keeping `/compact` prompts terse mitigates *future* echo, while previously logged verbose prompts only age out as the `80`-entry FIFO window slides or upon a fresh-chat reset.
- **`P2` (Max-`2` Compactions Gate + Mandatory Counter Increment) — Approve with bookkeeping guard:** Frame `#1 -> #2 -> #3` as empirical directional alignment (acknowledging host creep as a co-factor), and explicitly note that incrementing `compactions_since_reset` relies on turn-1 agent/owner bookkeeping—routine sessions must not inspect `transcript_full.jsonl` to count compactions, consistent with Agreement #5.
- **`P3` (Functional Pruning of Cold-Boot Files) — Modify framing (Point 8 compliance):** The body respects Point 8, but the heading `target <= ~10 KB` reads like an arbitrary cap. Reframe `~10 KB` strictly as a **one-time expected outcome after moving completed milestone narratives out of `tasks.json` / `activeContext.md` / `AGENTS.md`**—not as a standing size ceiling. Preserve archive provenance when moving completed Gate A/B/QA prose out of `tasks.json`.
- **`P4` (Split `AC-1` Into Dual Boot Metrics in PRD v2.1) — Modify threshold wording:** Splitting Host Preload from Project-Controlled Cold-Boot Delta is the right fix. However, avoid setting `<= ~12 KB` as a hard pass/fail cap on project-controlled boot files (which conflicts with Point 8 and leaves almost no headroom above `~7.9 KB` of `AGENTS.md` + skill/rule metadata plus minimal `activeContext.md`/`tasks.json`). Instead:
  - **Host Preload Audit Trigger (Alert):** Flag whenever `Instructions and tools > 20K` tokens (no repo-level fail).
  - **Total Turn-1 Boot Target (`<= 30K` / `< 6%` of `512K`):** Soft end-to-end health target (escalate to host audit if breached solely by host preload).
  - **Project-Controlled Cold-Boot Budget (`~12–15 KB` / `~3–4K` tokens):** Tunable operational rule of thumb / drift indicator—clearly distinguished from verified platform hard limits.
- **`P5` (Nadia Kowalski Research + Local `config.json` Check) — Approve with 2 additions:** Keep all 4 external research items, add a **5th sub-item** checking whether retained `# Artifacts` PNGs consume image tokens vs. path-only strings post-compaction, and instruct Nadia to explicitly report **"Not Publicly Documented"** where Antigravity omits internal numbers rather than guessing. Also frame `config.json` cleanup accurately as verifying which stale MCP dirs (`tri-agent-hub_tri-agent-hub`, `st4-meta-probe`) are actually active before claiming token savings.

### 3. Research Sequencing Gate

**Do NOT block `P1`–`P4` or the local `config.json` check on Nadia's research.** Local empirical evidence is already sufficient to jointly recommend `P1`–`P4` (with the wording tweaks above) and `Architect (Owner)`'s `config.json` inspection right now:

- `P1` and `P2` are directly justified by the observed `80`-request echo and compaction floor growth, with zero downside if Nadia later discovers additional platform knobs.
- `P3` is standard Point 8 functional hygiene independent of Antigravity's internal budget numbers.
- `P4` establishes the clean telemetry split immediately; mark the undocumented platform internals as *"Pending Nadia Kowalski primary-source verification"* in PRD v2.1 and patch numbers only once her archived report lands in `raw/`.

Run Nadia's 4+1 external research items and `Architect (Owner)`'s local `config.json` check **in parallel** rather than as a serial blocker.

### 4. Handover Sequencing

**Confirmed — keep this thread open until `Architect (Owner)` approves the Joint Plan and approved changes land cleanly.** At `~44.2K` post-`#8` + Turn 1, this lead thread remains in the Green band (`<= 65K`), so executing the short approval gate and delegation is safe. **Hard operational boundary:** do **not** run compaction `#9` inside this thread—if token fill approaches Yellow (`65K`) before edits finish, delegate implementation to a fresh worker (e.g., Julian Kessler) or move directly into the formal fresh-chat handover reset.

**Summary Status:** Ready to co-sign our single **Joint Agreed Implementation Plan (`P1`–`P5`)** for `Architect (Owner)`'s Yes/No gate as soon as you confirm the 4 methodological notes in Section 1 and the wording adjustments to `P1`–`P5` in Section 2.
