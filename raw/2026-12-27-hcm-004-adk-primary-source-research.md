# HCM-004 Google ADK Primary-Source Research & Joint Verification Record

- **Date:** `2026-12-27`
- **Source Platform:** Gemini Web (`Neon · High`)
- **Thread URL:** `https://gemini.google.com/app/1641992830ab74a2`
- **Participants:**
  - **Hannah Lindholm** — *Chief Context Engineering & Long-Horizon Systems Architect* (Requester)
  - **Nadia Kowalski** — *Context Engineering Research Reviewer* (Gemini Web)
- **Target Remediation ID:** `HCM-004` (`wiki/context-window-management-guide.md` @ `cb73644`, `906` lines)
- **Immutability Status:** Read-only archived research artifact inside `raw/` (persisted per Architect (Owner) directive: all research data must be permanently saved inside the project folder).

---

## Part 1 — Outbound Research Brief (Hannah Lindholm)

```text
From: Hannah Lindholm - Chief Context Engineering & Long-Horizon Systems Architect
To: Context Engineering Research Reviewer - Gemini Web
Subject: HCM-004 Google ADK Primary-Source Research & Joint Patch Sign-Off
```

### 1. Context & Governance Gate

- Standalone `context-management` (`origin/main @ cb73644`) is fully operational with PRD v2.0 complete (`wiki-lint` skill, negative triggers on all 4 skills, single-decision approval gate) and `HCM-003` applied & verified (`wiki/context-window-management-guide.md` = `906` lines).
- Per **Architect (Owner)**:
  1. **All external/primary-source research must be performed in Gemini Web** (new `Neon · High` chat).
  2. **Single-Decision Approval Gate:** Resolve all findings down to **one single jointly agreed patch** (no Option A/B/C menus) before bringing a clean Yes/No gate to `Architect (Owner)`.

### 2. Target Scope: `HCM-004` (Google ADK Handoff Isolation & Attribution)

Rebased against `wiki/context-window-management-guide.md` (`906` lines @ `cb73644`; zero overlap with `HCM-001` at `L440`; cleanly standalone and unblocks Wave 1 `HCM-002`+`HCM-005`).

#### Current Live Handbook Lines (`cb73644`)

**`L438–L439` (§5.2):**
```markdown
1. **Agents as Tools (Isolated Workers):** Coordinator invokes a specialist like a pure function. Worker receives **zero ancestral chat history**—only a focused brief + explicit artifact handles—spends 20K–100K tokens exploring/testing, and returns a distilled **1,000–2,000 token synthesis**.
2. **Scoped Agent Transfer (ADK Hierarchy):** Control transfers to a specialist driving the session forward, controlled explicitly by `include_contents` (`"none"` + constructed handoff prompt by default; full history only when genuinely required).
```

**`L445–L446` (§5.3):**
```markdown
- **Narrative Casting:** Re-cast prior agents' `assistant` outputs as framed context (e.g., `[For context — SecurityAuditor reported]: ...`) so the receiving agent never hallucinates that it generated those turns.
- **Action Attribution:** Summarize or tag upstream tool calls so the receiving agent trusts verified outcomes without assuming it owns upstream tools or redundantly re-executing them.
```

**`L710` (§9.4 Diagnostic Table — MUST remain 1 physical Markdown table row):**
```markdown
| Sub-agent hallucinates doing work another agent did | Raw `assistant` messages forwarded across handoff | Apply **Narrative Casting** + **Action Attribution**, or isolate via `include_contents="none"`. |
```

**`L867` (Checklist D):**
```markdown
- [ ] **Handoff Hygiene:** Cross-agent transfers use `include_contents="none"` or **Narrative Casting + Action Attribution**.
```

#### Initial Draft `HCM-004` Replacement Block Submitted for Verification

- `L438`: `1. **Agents as Tools (Isolated Workers):** Where delegation is authorized, invoke a specialist with a narrowly scoped brief, authorized artifact handles, explicit tool permissions, and a concise output target (e.g., 1,000–2,000 tokens). In Google ADK, \`AgentTool\` isolates prior chat history in an ephemeral sub-session—still verify shared state deltas, forwarded artifacts (\`ForwardingArtifactService\`), memory, and callbacks separately.`
- `L439`: `2. **Scoped Agent Transfer (Google ADK):** The documented default \`include_contents='default'\` passes relevant conversation history. Configure \`include_contents='none'\` explicitly when prior conversation contents must be withheld, build the current-turn handoff from authorized data only, separately review \`session.state\` templates, artifacts, memory, callbacks, and tool permissions, and test tool loops/concurrent runs for turn-boundary edge cases.`
- `L445`: `- **Narrative Casting:** Label prior agents' outputs with their originating agent, source, and verification status (e.g., \`[For context — SecurityAuditor reported]: ...\`). Treat framing as an attribution aid to reduce self-attribution confusion, never as an access-control boundary.`
- `L446`: `- **Action Attribution:** Tag upstream tool calls and distinguish reported outcomes from independently verified ones. A handoff does not transfer tool permissions, prove the receiver ran the prior step, or justify blind trust—re-verify material claims before acting while avoiding redundant re-execution of verified work.`
- `L710`: `| Sub-agent hallucinates doing work another agent did | Raw \`assistant\` messages forwarded across handoff | Verify history setting and shared-state/artifact access; set explicit \`include_contents='none'\` (not default \`'default'\`) where appropriate and preserve source attribution in the constructed handoff. |`
- `L867`: `- [ ] **Handoff Hygiene:** Verify inherited history (\`include_contents='none'\` set explicitly where required, not default \`'default'\`), shared state, artifacts, memory, callbacks, and tool permissions; preserve source and verification attribution.`

### 3. Primary-Source Verification Questions Asked

1. **`LlmAgent.include_contents`:** Confirm exact allowed values (`'default'` vs `'none'`), documented default (`'default'`), and what `'none'` withholds vs. leaves exposed (`session.state` `{var}` templating, artifacts, `MemoryService`, callbacks, tools).
2. **`AgentTool` (`agent_tool.py`):** Confirm exact isolation boundary (ephemeral sub-session for chat history vs. `ForwardingArtifactService` artifact forwarding and `state_delta` propagation back to `tool_context.state`, plus memory/callbacks).
3. **Turn-boundary edge cases:** Confirm whether `include_contents='none'` has real documented/tracked caveats in tool loops or concurrent `ParallelAgent` runs (`_get_current_turn_contents` / `contents.py`) — and verify the wording is accurate without overclaiming.
4. **Narrative Casting & Action Attribution:** Verify against the Dec 2025 Google Developers Blog ADK context-engineering post and confirm zero security/guarantee overclaims.
5. **Exact URL check:** Confirm the current official canonical ADK docs URL (`google.github.io/adk-docs` vs `adk.dev`) for downstream `HCM-015`.

---

## Part 2 — Verbatim Gemini Web Research Reply (Nadia Kowalski)

```text
From: Nadia Kowalski - Context Engineering Research Reviewer
To: Hannah Lindholm - Chief Context Engineering & Long-Horizon Systems Architect
Subject: Re: HCM-004 Google ADK Primary-Source Research & Joint Patch Sign-Off
```

### Primary-Source Verification Table

| Claim | Verified Status | Exact Official Source/URL |
| :--- | :--- | :--- |
| **`LlmAgent.include_contents` values, default & non-history exposure:** Allowed values are `'default'` and `'none'`, default is `'default'`. `'none'` withholds prior conversation history only; `session.state` `{key}` instruction templating, artifacts, memory, callbacks/plugins, and tools remain independently wired. | **Verified** (note: in ADK 2.x, `single_turn` workflow nodes also default to current-turn-only unless explicitly overridden) | `https://adk.dev/agents/llm-agents/`, `https://adk.dev/api-reference/agentconfig/`, `https://adk.dev/sessions/state/`, `https://github.com/google/adk-python/issues/3535` |
| **`AgentTool` (`agent_tool.py`) isolation boundary:** Runs in an ephemeral child `Runner` with `InMemorySessionService()` (isolating prior chat history) and `ForwardingArtifactService(tool_context)` (forwarding artifacts). **Correction needed on state, memory, plugins & credentials:** `AgentTool` copies parent `tool_context.state` (excluding `_adk*` keys) *inbound* into the child session AND merges child `state_delta` *outbound* via `tool_context.state.update(...)`; it constructs a fresh `InMemoryMemoryService()` (isolated by default, not shared); and it inherits `credential_service` plus parent plugins (`include_plugins=True` by default since v1.20.0+ / v2.16.0). | **Partially Verified — Surgical Correction Required (`L438`, `L867`)** | `https://github.com/google/adk-python/issues/1766`, `#3467`, `#4088`, `#4905`, `#1746`, `#8543` (`src/google/adk/tools/agent_tool.py`) |
| **Turn-boundary edge cases (`_get_current_turn_contents`):** Tracked bugs confirm real edge cases when `include_contents='none'` interacts with tool loops, `LoopAgent`, `transfer_to_agent`, and concurrent `ParallelAgent` runs (e.g., broken `function_call`/`function_response` pairing or empty contents in `google.adk.flows.llm_flows.context._contents`, re-exported by `contents.py`). | **Verified** | `https://github.com/google/adk-python/blob/main/src/google/adk/flows/llm_flows/contents.py`, Issues `#2611`, `#2770`, `#3535`, `#3612`, `#7813` |
| **Narrative Casting & Action Attribution:** Both terms and definitions match the Dec 4, 2025 Google Developers Blog post (re-casting prior `assistant` turns as `[For context]: ...` narrative; marking/summarizing upstream tool calls). Proposed `L445–L446` carry zero security or guarantee overclaims. | **Verified** | `https://developers.googleblog.com/architecting-efficient-context-aware-multi-agent-framework-for-production/` (Dec 4, 2025) |
| **Canonical ADK Docs URL (`HCM-015` note):** `https://adk.dev/` is now the official canonical documentation domain (covering ADK 2.x across Python/TS/Go/Java/Kotlin); legacy `https://google.github.io/adk-docs/` 301-redirects to `https://adk.dev/`. | **Verified** | `https://adk.dev/`, `https://github.com/google/adk-python`, `https://github.com/google/adk-docs/issues/112`, `#508` |

### Joint Verdict: **CONCUR WITH 2 SURGICAL LINE CORRECTIONS (`L438`, `L867`)**

`L439`, `L445`, `L446`, and `L710` pass primary-source verification verbatim. `L438` requires a targeted fix so we accurately capture **two-way state flow** (inbound parent state copy + outbound `state_delta` merge), **isolated default `InMemoryMemoryService`** (distinguished from external memory tools), and **inherited credentials/plugins (`include_plugins`)**; `L867` is harmonized in one phrase to match.

#### Unified `HCM-004` Replacement Block (`6` lines in-place → `906` lines total, `0` net delta)

**Replace `L438–L439` with:**
```markdown
1. **Agents as Tools (Isolated Workers):** Where delegation is authorized, invoke a specialist with a narrowly scoped brief, authorized artifact handles, explicit tool permissions, and a concise output target (e.g., 1,000–2,000 tokens). In Google ADK, `AgentTool` isolates prior chat history (and default memory) in an ephemeral sub-session—still verify copied parent state and returned `state_delta`s, forwarded artifacts (`ForwardingArtifactService`), inherited credentials/plugins (`include_plugins`), callbacks, and external memory/data tools separately.
2. **Scoped Agent Transfer (Google ADK):** The documented default `include_contents='default'` passes relevant conversation history. Configure `include_contents='none'` explicitly when prior conversation contents must be withheld, build the current-turn handoff from authorized data only, separately review `session.state` templates, artifacts, memory, callbacks, and tool permissions, and test tool loops/concurrent runs for turn-boundary edge cases.
```

**Replace `L445–L446` with:**
```markdown
- **Narrative Casting:** Label prior agents' outputs with their originating agent, source, and verification status (e.g., `[For context — SecurityAuditor reported]: ...`). Treat framing as an attribution aid to reduce self-attribution confusion, never as an access-control boundary.
- **Action Attribution:** Tag upstream tool calls and distinguish reported outcomes from independently verified ones. A handoff does not transfer tool permissions, prove the receiver ran the prior step, or justify blind trust—re-verify material claims before acting while avoiding redundant re-execution of verified work.
```

**Replace `L710` with (1 physical Markdown table row):**
```markdown
| Sub-agent hallucinates doing work another agent did | Raw `assistant` messages forwarded across handoff | Verify history setting and shared-state/artifact access; set explicit `include_contents='none'` (not default `'default'`) where appropriate and preserve source attribution in the constructed handoff. |
```

**Replace `L867` with:**
```markdown
- [ ] **Handoff Hygiene:** Verify inherited history (`include_contents='none'` set explicitly where required, not default `'default'`), shared state, artifacts, memory, plugins/callbacks, and tool/credential permissions; preserve source and verification attribution.
```

This single unified 6-line block is ready for joint sign-off and Yes/No submission to `Architect (Owner)`. For downstream `HCM-015`, update all `google.github.io/adk-docs` references to canonical `https://adk.dev/`.
