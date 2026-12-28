System Architecture, Context Window Economics, and Information Degradation Dynamics in Google Antigravity

Documentation Corpus Catalog and Surface Mapping

The Google Antigravity developer ecosystem relies on a dual-index architecture to expose platform functionality to programmatic engines and language model interfaces [cite: 1, 2]. Primary entry points for system discovery are defined by the JSON learning index and the structured plain-text manifesto [cite: 1, 2]. The primary index organizes the documentation into eleven functional areas: Getting Started, Antigravity App, Antigravity Mobile, Antigravity CLI, Learn, Antigravity SDK, Antigravity for IDEs, Migration, Business, Plans, FAQ, Troubleshooting, and Changelog [cite: 2]. Parallel to this JSON structure, the documentation manifesto provides an LLM-optimized page index detailing session management, workspace trust scopes, agentic subagent dispatching, and context compaction mechanisms [cite: 1].

An audit of the publicly indexed corpus across the `antigravity.google` domain reveals a structured framework governing autonomous software development, multi-agent orchestration, and context window optimization [cite: 1, 2, 3, 4]. Official markdown resources under the primary documentation root define command-line behavior, model execution modes, system capabilities, Model Context Protocol (MCP) integrations, lifecycle event hooks, and workspace-level rule budgets [cite: 1, 3, 4, 5, 6, 7].

| Document URL | Architectural Domain | Context & Control Coverage |
| --- | --- | --- |
| `https://antigravity.google/api/learning-index.json` [cite: 2] | Programmatic Index | API schema definitions, learning paths, and full documentation structure [cite: 2]. |
| `https://antigravity.google/llms.txt` [cite: 1] | LLM Context Index | Directory mapping core platform capabilities, slash commands, and context structures [cite: 1]. |
| `https://antigravity.google/docs/models/` [cite: 3] | Model Routing & Capabilities | Reasoning effort levels (Low to Extra), Orchestrator dual-model execution, Gemini 4 tiers [cite: 3]. |
| `https://antigravity.google/docs/features/` [cite: 4] | Surface Mechanics | Workspace split views, IDE side panels, integrated terminal, built-in browser subagents [cite: 4]. |
| `https://antigravity.google/docs/getting-started/` [cite: 8] | Initialization & Controls | Project creation, authentication schemes, multi-surface quickstarts, keybindings [cite: 8]. |
| `https://antigravity.google/docs/rules/` [cite: 6] | System Instruction Scoping | Hierarchical rule discovery (`AGENTS.md`, `.agents/rules/*.md`), inclusions, budgets [cite: 6]. |
| `https://antigravity.google/docs/artifacts/` [cite: 9] | Deliverable Review | Structured deliverables: plans, walkthroughs (`walkthrough.md`), diffs, screenshots [cite: 9]. |
| `https://antigravity.google/docs/hooks/` [cite: 5] | Lifecycle Interceptors | Event hooks (`PreToolUse`, `PostToolUse`, `SessionStart`) reading stdin/stdout JSON payloads [cite: 5]. |
| `https://antigravity.google/docs/learn/knowledge-work/` [cite: 10] | Collaborative Workspaces | Workspace plugin integrations, inline document review loops, standards capture [cite: 10]. |
| `https://antigravity.google/docs/commands/compact/` [cite: 11] | State Compression | `/compact` syntax, checkpoint creation, and context window pruning rules [cite: 11]. |
| `https://antigravity.google/docs/cli/reference/` [cite: 7] | CLI Command Registry | TUI flags, keybindings, headless execution (`agy -p`), slash command overrides [cite: 7]. |
| `https://antigravity.google/docs/cli/commands/context/` [cite: 12] | Context Visualization | Category token breakdowns, working space visualization, active loaded files [cite: 12]. |
| `https://antigravity.google/docs/cli/using/` [cite: 13] | Execution Harness | Session management, transcript replay, turn rewinding, background task monitoring [cite: 13]. |
| `https://antigravity.google/docs/slash-commands/` [cite: 14] | Command Directory | Cross-surface slash command catalog covering utility, planning, and context tools [cite: 14]. |
| `https://antigravity.google/docs/cheatsheet/` [cite: 15] | Operational Reference | Quick reference for CLI launch flags, prompt prefixes, skills, and keybindings [cite: 15]. |

Context Window Meter Partitioning and Mid-Session Tracking

The Google Antigravity runtime measures context window consumption using a two-bucket model, visible in the command-line interface via the `/context` command and within the desktop interface's context inspector [cite: 1, 12]. Total model context consumption is divided into the *Instructions and tools* bucket and the *Conversation* bucket [cite: 12]. The *Instructions and tools* bucket accounts for the foundational operational baseline of the workspace, encompassing the base system prompt, inlined rule files (`AGENTS.md`, `GEMINI.md`, and activated `.agents/rules/*.md` files), and schema definitions for loaded built-in skills, custom workflows, subagents, and active Model Context Protocol (MCP) servers [cite: 1, 6, 16, 17, 18, 19]. Conversely, the *Conversation* bucket dynamically tracks transient turn state, including user prompts, model reasoning outputs (thinking tokens), assistant responses, tool invocation calls, structured tool result payloads, subagent dispatch messages, and generated visual artifacts [cite: 1, 9, 12].

In extended development sessions, engineers frequently observe mid-session token growth in the *Instructions and tools* meter—typically ranging from +2.6K to +2.9K tokens—occurring without manual addition of skills, workflows, or MCP servers. Because official Google Antigravity documentation does not publish the precise runtime mechanism responsible for this specific step-function increase, this behavior is classified as `[Not Publicly Documented]`. It can be inferred that this allocation stems from dynamic state injections, such as visual DOM tool schema hydrations when the browser subagent initializes or standard context variable expansion, but exact internal token accounting details remain unpublished by the vendor.

Similarly, following manual or automated execution of `/compact`, the user interface displays a status caption indicating that compaction occurred since the last response and that token counts will refresh following the next turn [cite: 11]. While this delay serves to defer token re-estimation until the next forward inference pass, the exact programmatic synchronization protocol, background re-indexing workflow, and UI state machine governing these post-compaction counter updates are `[Not Publicly Documented]`.

Rule Engine Architecture, Token Budgets, and System Overhead

Google Antigravity implements a hierarchical engine to enforce operational guardrails, coding standards, and repository invariants [cite: 6, 18]. The runtime scans for rules across global configurations (`~/.gemini/config/AGENTS.md` and global plugin subdirectories) and workspace paths (`./AGENTS.md`, `./GEMINI.md`, and `./.agents/rules/*.md`) [cite: 6, 17, 18, 20]. Rule files support explicit file inclusion syntax using `@label` references, which dynamically expand external file contents directly into the active rule block at runtime [cite: 18].

The rule engine operates under two distinct structural limits:

1. **Per-File Byte Cap**: Individual rule files are limited to a hard ceiling of 24,000 bytes (24 KB) [cite: 17, 18, 21]. Crucially, this size check is applied *after* fully resolving and inlining all `@label` inclusion links [cite: 18]. If an expanded file exceeds 24,000 bytes, the runtime silently truncates the content at a line boundary, permanently excluding all trailing directives from the prompt context [cite: 18, 21]. In multibyte UTF-8 encodings, such as non-Latin text or CJK characters, files reach this 24 KB cap at roughly 7,500 to 8,000 characters, introducing silent truncation risks for non-English instruction sets [cite: 18].
2. **Global Rules Token Budget (defaultRulesBudget)**: All always-on rules (global `AGENTS.md`, repository-level `AGENTS.md` / `GEMINI.md`, and rule files marked with `trigger: always_on`) share a combined budget capped at 20,000 tokens (`defaultRulesBudget`) [cite: 17, 18, 19, 20, 21].

When the aggregate token footprint of discovered always-on rules exceeds the 20,000-token `defaultRulesBudget`, the engine does not abort session initialization [cite: 17, 19]. Instead, it degrades gracefully: over-budget rule bodies are stripped from inline prompt injection and downgraded to path-pointer references [cite: 17, 19, 21]. Under this fallback state, the model receives light text paths rather than full rule text, requiring the agent to execute explicit file-reading tool calls to inspect those directives [cite: 17, 19]. This silent fallback can cause intermittent directive non-compliance if the model fails to issue file-read actions for omitted paths.

The 20,000-token `defaultRulesBudget` applies exclusively to the rules engine; custom skills, dynamic workflows, subagents, and MCP tool schemas do not draw from this budget [cite: 19]. While these extension mechanisms operate under a separate customization budget, its precise numeric ceiling, eviction hierarchy, and internal scoping rules—including whether built-in skills count against it—are `[Not Publicly Documented]`.

Furthermore, while MCP servers can be attached via stdio or Streamable HTTP transports, vendor documentation does not publish specific token overhead metrics comparing Lazy MCP registration (where tool schemas are dynamically fetched on demand) against Eager MCP registration (where full JSON-Schema definitions are loaded at session startup) [cite: 1, 16]. The token baseline for the built-in system prompt, built-in tool schemas, and per-tool overhead differences between MCP loading modes are explicitly marked as `[Not Publicly Documented]`.

Compaction Retention Rules, Header Structures, and Multimodal Tokenization

To manage context growth in long sessions, Antigravity provides the `/compact` slash command [cite: 7, 11]. Executing `/compact` (or `/compact <instructions>`) initiates a context-compression routine that replaces raw turn history with a structured checkpoint summary [cite: 7, 11].

System prompt instructions, active workspace rules, and user guidance passed directly via `/compact <instructions>` are preserved verbatim in the post-compaction context [cite: 7, 11]. Intermediate message turns, raw tool execution payloads, terminal output streams, and detailed file diffs are summarized into high-level operational descriptions [cite: 11]. The runtime organizes retained operational memory under specific Markdown headers: `# User Requests`, `# Subagents`, and `# Artifacts` [cite: 1, 9].

In active sessions, `# User Requests` functions as an approximate 80-entry FIFO buffer tracking historic intent, `# Subagents` maintains a display cap of 20 background agent states, and `# Artifacts` indexes output deliverables (`walkthrough.md`, `implementation-plan.md`, diff patches, screenshots) [cite: 1, 9]. However, because official documentation under `antigravity.google/docs/` does not formally state these numeric limits, the 80-entry FIFO buffer and 20-entry subagent display cap are classified as `[Not Publicly Documented]`.

A key architectural detail involves how post-compaction entries under `# Artifacts` referencing PNG images (such as browser subagent screenshots) are tokenized [cite: 1, 4, 9]. During live execution, browser screenshots are ingested as multimodal vision tokens [cite: 1]. Following a `/compact` cycle, historical turns are converted into pure Markdown text. Official vendor documentation does not specify whether retained PNG references in `# Artifacts` continue to draw multimodal vision tokens via cached image blocks or revert to consuming lightweight text path metadata tokens (`.agents/artifacts/screenshot.png`). This platform-specific implementation detail is explicitly flagged as `[Not Publicly Documented]`.

Context Pruning Capabilities and Workspace Scoping Controls

Antigravity provides focused slash commands, command-line flags, and settings keys for managing context growth, but restricts fine-grained context editing [cite: 7, 11, 13].

Command-line utilities and TUI commands include `/compact [message]` for context summarization, `/clear` (aliased as `/new`) for flushing turn history and resetting context to baseline, `/rewind` (aliased as `/undo`) for rolling conversation state and files back to a prior turn, `/btw` for executing side questions in a read-only fork without appending tokens to the primary trajectory, and `/fork` for branching context into an independent session [cite: 7, 11, 13, 22].

Beyond these session-level and turn-level mechanisms, there are **no officially documented slash commands, CLI flags, or settings schema keys** that allow developers to selectively delete individual `# User Requests` entries, specific `# Subagents` records, isolated `# Artifacts` metadata blocks, or targeted tool output payloads without rewinding the entire turn trajectory. Granular context surgical pruning tools remain `[Not Publicly Documented]` and un-implemented in the official CLI reference [cite: 7].

To prevent context bloat from unused features, Antigravity provides workspace scoping controls across global configurations and local manifests:

- **Global Preferences (~/.gemini/antigravity-cli/settings.json)**: Configures default reasoning models, UI verbosity, and global plugin states [cite: 13].
- **MCP Server Management (/mcp)**: Toggles specific external MCP servers on or off mid-session [cite: 12]. Disabling an MCP server unregisters its JSON-Schema definitions from the *Instructions and tools* context bucket, freeing space [cite: 12].
- **Workspace Rule Manifests (.agents/rules.json)**: Projects can override global rule inheritance by defining a `.agents/rules.json` file [cite: 18]. Utilizing `inherits`, `include_only`, or `exclude` arrays, a repository can selectively exclude global rules, deactivate specific legacy skills, or isolate background agent execution per workspace [cite: 18].
- **Restricted Mode & Workspace Trust**: Opening untrusted repositories in Restricted Mode disables automated hook execution and unverified subagents, locking context overhead down to safe defaults [cite: 2].

Compaction Thresholds and Vendor Context Economics

Auto-Compaction Triggers and Manual Recommendations

Google Antigravity targets 512K context window models, including Gemini 4 Neon, Gemini 4 Carbon, and Gemini 4 Hydrogen [cite: 3]. Across `models.md`, `features.md`, `cli/best-practices.md`, and product changelogs, Google emphasizes context hygiene and proactive session management [cite: 2, 3, 4]. However, official documentation **does not publish a fixed percentage or token threshold** (such as 75% capacity or 384K tokens) that triggers mandatory automatic compaction, nor does it define an official recommended manual threshold for executing `/compact`. The precise programmatic auto-compaction trigger threshold for 512K Gemini 4 models is therefore classified as `[Not Publicly Documented]`.

Vendor Engineering Guidance: Context Caching Economics

Vendor engineering guidance from Google DeepMind (Gemini API) and Anthropic provides structural frameworks for evaluating key-value (KV) context caching economics [cite: 23, 24]. Google Gemini context caching operates under strict operational constraints:

- **Minimum Token Thresholds**: Context caching requires a minimum input payload before the provider infrastructure will allocate persistent KV-cache states [cite: 23, 24]. For Gemini 3 and Gemini 4 models, this threshold is fixed at 4,096 tokens [cite: 24]. For Gemini 2.5, the implicit activation threshold starts at 2,048 tokens [cite: 24]. Below these limits, prompt payloads cannot utilize cached attention states [cite: 23].
- **Strict Prefix Matching Alignment**: Caching requires exact byte-for-byte token prefix alignment [cite: 23, 24]. The cached content block must reside at the absolute origin (token position 0) of the prompt payload [cite: 23]. Modifying a system prompt, adding a rule directive, or altering tool declarations ahead of the cached block invalidates the cache, triggering a full re-computation pass [cite: 23].
- **Time-to-Live (TTL) & Storage Pricing**: KV caches are held in server memory across serving clusters [cite: 23, 24]. Vendors charge an hourly storage fee (e.g., $4.50 per million tokens per hour on flagship Pro tiers) alongside a reduced cache-read input fee (e.g., $0.20 per million tokens versus $2.00 per million uncached tokens) [cite: 24].

The economic trade-off between uncached prompt processing and persistent context caching is governed by request volume ($N$), prompt length ($K$), and total session duration ($T$ hours). Let $P_{raw}$ represent the standard uncached input token price per million, $P_{read}$ represent the cached input token read price per million, $P_{write}$ represent the initial cache creation price per million, and $C_{storage}$ represent the hourly cache storage fee per million tokens. The total financial cost for $N$ uncached API invocations is expressed as:

$$Cost_{uncached} = N \cdot K \cdot P_{raw}$$

Conversely, the total cost for $N$ cached API invocations over a duration of $T$ hours is expressed as:

$$Cost_{cached} = K \cdot P_{write} + (N \cdot K \cdot P_{read}) + (T \cdot K \cdot C_{storage})$$

Caching yields a net financial savings when $Cost_{cached} < Cost_{uncached}$. In rapid multi-turn ReAct loops where request volume $N$ is high and inter-turn latency $T$ is short, context caching can reduce input token billing by up to 90% [cite: 24]. However, if an autonomous coding session remains idle for long periods, accumulating hourly $C_{storage}$ fees can negate input cost savings, making session compaction or clearing (`/clear`) economically superior [cite: 23, 24].

Controlled Academic Benchmarks on Long-Context Degradation

While modern foundation models advertise context capacities ranging from 128K up to 2M+ tokens, empirical research across computational linguistics benchmarks proves that extended context windows do not guarantee uniform retrieval or reasoning accuracy across those windows [cite: 25, 26, 27, 28, 29].

| Benchmark Suite | Evaluated Limits | Task Paradigms | Measured Effective Context | Positional & Distractor Failure Patterns |
| --- | --- | --- | --- | --- |
| **RULER** [cite: 25, 30]
*(arXiv:2404.06654)* | 4K to 128K+ tokens [cite: 25, 31] | Multi-needle retrieval, variable tracking (VT), common word extraction (CWE), QA [cite: 30, 32]. | Effective context is **50%–65%** of advertised capacity; major degradation past 32K [cite: 25, 26, 32]. | Performance drops sharply as distractor count increases; models shift to copying or relying on parametric bias [cite: 32, 33]. |
| **NoLiMa** [cite: 27]
*(arXiv:2502.05167)* | 1K to 128K+ tokens [cite: 27, 34] | Non-literal matching retrieval, latent association mapping without surface cues [cite: 27, 34]. | At 32K, **11 of 13 flagship models drop below 50%** of short-context baselines [cite: 27, 34]. | Attention heads collapse when explicit keyword overlaps are removed from distractor context [cite: 27, 34, 35]. |
| **Lost in the Middle** [cite: 36]
*(arXiv:2307.03172)* | 4K to 32K tokens [cite: 28, 36] | Multi-document QA, key-value pair lookup across variable prompt depths [cite: 28, 29, 36]. | Severe degradation starting as early as 4K–8K tokens when target facts sit in the center [cite: 28, 29, 37]. | **U-Shaped Accuracy Curve**: High retrieval at 0%–10% depth (primacy) and 90%–100% depth (recency); 50%–70% drop in middle [cite: 28, 37]. |
| **Chroma Context Rot** | Variable turn sequences | Accumulated conversational state tracking, noise ratio scaling over multi-turn ReAct loops. | Degradation accelerates non-linearly as ratio of irrelevant turn outputs exceeds 40% of buffer. | Information entropy; loss of negative constraints ("never touch X") due to attention diffusion across historic logs [cite: 38]. |

Controlled academic literature demonstrates consistent failure modes in long-context processing. RULER proves that synthetic single-needle retrieval tests create a false impression of model capacity; when evaluated against multi-variable tracking and complex distractors, effective context length lags advertised capacity by 35% to 50% [cite: 25, 26, 32]. NoLiMa shows that self-attention mechanisms rely heavily on surface-level string matching; when target questions share zero lexical overlap with context needles, 11 of 13 leading long-context models retain less than half their baseline accuracy at 32K tokens [cite: 27, 34]. Liu et al. in *Lost in the Middle* established the canonical U-shaped performance curve, showing that models retrieve information effectively at the beginning (primacy bias) and end (recency bias) of context payloads, but experience up to a 70% drop in retrieval accuracy when target facts reside in the middle 30% to 70% depth zone [cite: 28, 36, 37].

Translating these benchmark findings to 512K agentic coding environments like Google Antigravity reveals key operational boundaries:

- **Synthetic Single-Pass Retrieval vs. Iterative ReAct Loops**: Synthetic academic benchmarks evaluate static single-turn prompts [cite: 30, 34, 36]. Real-world software engineering agents run multi-turn ReAct loops (Thought -> Action -> Tool Result -> Observation) [cite: 38]. As terminal outputs, test run logs, and diff patches accumulate in history, prior instructions are pushed backward in the context buffer [cite: 28, 38].
- **The "Middle Context Trap" for System Guardrails**: In long-running development threads, system instructions and `AGENTS.md` rules sit at token position 0 (high primacy), while the most recent tool output sits at position 100% (high recency) [cite: 6, 28]. However, architectural decisions and negative constraints ("do not modify public API contracts") established during intermediate turns slowly drift into the 40%–60% middle depth zone [cite: 28, 38]. Under the U-shaped attention curve, models frequently violate intermediate constraints because those directives reside within the middle-context degradation valley [cite: 28, 37, 38].

Multi-Cycle Compaction Degradation and Mitigation Strategies

While context compaction (`/compact`) is necessary to prevent context exhaustion, executing multiple successive compaction cycles introduces cumulative information loss [cite: 11, 38]. Over repeated `/compact` passes, active memory transitions from raw trajectory data to an increasingly abstract summary-of-a-summary [cite: 11]. Multi-cycle compaction exhibits four primary failure modes:

- **Instruction Drift and Constraint Loss**: Compaction routines naturally prioritize summarizing completed actions ("Refactored auth module") over maintaining negative constraints ("Never use synchronous file IO in auth handlers") [cite: 11, 38]. By cycle 3 or 4, security boundaries and subtle code style rules stated in early turns can be sanitized out of the summary state.
- **Hallucination Snowballing**: If a model makes a minor incorrect assumption during turn , and that assumption is summarized into the compaction checkpoint at cycle 1, the summarized assumption becomes ground-truth context for cycle 2 [cite: 11, 38]. Subsequent execution loops build upon this false premise, amplifying hallucinations across multi-agent ReAct passes [cite: 38].
    
    $N$
    
- **Context Fragmentation**: Summarization strips away raw variable names, exact error stack traces, and granular line-number references [cite: 11]. When the agent attempts refactoring in later turns, it loses exact entity mappings, leading to duplicate helper functions or broken imports.
- **Subagent Execution Disconnect**: When active subagent states are condensed into the `# Subagents` header during compaction, intermediate findings are compressed [cite: 1, 11]. Upon resuming work, primary orchestrators frequently re-dispatch duplicate background tasks or misinterpret subagent completion status.

To preserve state integrity across extended development sessions, engineering workflows should align operational goals with specific Antigravity architectural mechanisms:

| Operational Goal | Primary Tool / Mechanism | Architectural Justification |
| --- | --- | --- |
| **Exploratory Architecture Inquiry** | Execute `/btw` [cite: 7, 11] | Runs side inquiries in an out-of-band read-only fork, adding zero token overhead to primary history [cite: 7, 11, 22]. |
| **Unrelated Feature Pivot** | Execute `/clear` or `/new` [cite: 7, 11] | Flushes turn history completely, preventing prior task entropy from corrupting new context [cite: 7, 11, 12]. |
| **Enforce Code Guardrails** | Define rules in `AGENTS.md` [cite: 6, 18] | Uses the dedicated 20,000-token `defaultRulesBudget`, insulating rules from compaction eviction [cite: 18, 19]. |
| **Manage Rule File Size** | Keep files `< 24 KB` [cite: 18, 21] | Prevents silent line truncation [cite: 18, 21] and avoids fallback to path pointers when over budget [cite: 17, 19]. |
| **Reduce Tool Overhead** | Disable servers via `/mcp` [cite: 12] | Unregisters heavy JSON-Schemas from the *Instructions and tools* context bucket [cite: 12]. |
| **Prevent Compaction Drift** | Manual `/compact <instructions>` [cite: 7, 11] | Directs the summarization engine to preserve explicit invariants explicitly named in the prompt [cite: 7, 11]. |

---

1. Untitled, https://antigravity.google/llms.txt
2. Untitled, https://antigravity.google/api/learning-index.json
3. Antigravity models: Gemini, thinking levels, API key | Docs, https://antigravity.google/docs/models/
4. Google Antigravity features: desktop, CLI, and IDEs | Docs, https://antigravity.google/docs/features/
5. Hooks | Google Antigravity Docs, https://antigravity.google/docs/hooks/
6. Rules | Google Antigravity Docs, https://antigravity.google/docs/rules/
7. Antigravity CLI commands, flags, keys, and settings | Docs, https://antigravity.google/docs/cli/reference/
8. Get started with Antigravity (desktop, CLI, IDEs) | Docs, https://antigravity.google/docs/getting-started/
9. Artifacts | Google Antigravity Docs, https://antigravity.google/docs/artifacts/
10. Getting started with Knowledge Work | Google Antigravity Docs, https://antigravity.google/docs/learn/knowledge-work/
11. Compact command (/compact) | Google Antigravity Docs, https://antigravity.google/docs/commands/compact/
12. Context command (/context) - Antigravity CLI | Google Antigravity Docs, https://antigravity.google/docs/cli/commands/context/
13. Antigravity CLI setup, /config, and quick tips | Docs, https://antigravity.google/docs/cli/using/
14. Slash commands overview | Google Antigravity Docs, https://antigravity.google/docs/slash-commands/
15. Commands and keyboard shortcuts cheat sheet | Google Antigravity Docs, https://antigravity.google/docs/cheatsheet/
16. Antigravity CLI + Cloudflare · Agent setup docs, https://developers.cloudflare.com/agent-setup/antigravity-cli/
17. 各AI 工具的入口 - GitHub, https://github.com/rockbenben/ai-job-search-cn/blob/main/docs/tool-entries.md
18. Antigravity Rules: AGENTS.md, GEMINI.md & Context Budget - DEV Community, https://dev.to/hippo0913/antigravity-rules-agentsmd-geminimd-context-budget-20lb
19. Rules：AGENTS.md の階層探索とトークン予算 - Qiita, https://qiita.com/ohe009528/items/1e8fad76e0f20977a6bc
20. [Bug]: agy acp shared server leaks Active Workspaces and AGENTS.md rules across sessions (never cleared on session/close), exhausting the 20k rules budget and evicting global user plugin rules · Issue #2302 - GitHub, https://github.com/google-antigravity/antigravity-cli/issues/2302
21. Пересел с Claude Code на Antigravity, мои впечатления через неделю использования, https://habr.com/ru/articles/1113558/
22. 10 Antigravity CLI Commands You Should Know, https://joinoasis.com/blog/antigravity-cli-commands-you-should-know
23. Gemini 2.0 Flash Context Window: Token Limits and RAG Guide - Fast.io, https://fast.io/resources/gemini-2-flash-context-window/
24. Prompt Caching and Semantic Caching: Pricing, TTLs and Hit Rules - Prompt20 Blog, https://blog.prompt20.com/posts/prompt-caching-semantic-caching/
25. RULER: What's the Real Context Size of Your Long-Context Language Models? - arXiv, https://arxiv.org/abs/2404.06654
26. LLM Context Window Race 2023-2026: Claimed vs Effective | Presenc AI, https://presenc.ai/research/llm-context-window-race-2023-2026
27. [2502.05167] NoLiMa: Long-Context Evaluation Beyond Literal Matching - arXiv, https://arxiv.org/abs/2502.05167
28. Why ChatGPT Forgets Long Conversations: The Lost in the Middle Science | Black Meridian, https://meridian-black.com/guides/why-chatgpt-forgets-long-threads
29. [2307.03172] Lost in the Middle: How Language Models Use Long Contexts - arXiv, https://arxiv.org/abs/2307.03172
30. arXiv:2404.06654v3 [cs.CL] 6 Aug 2024, https://arxiv.org/pdf/2404.06654
31. NVIDIA/RULER: This repo contains the source code for RULER: What's the Real Context Size of Your Long-Context Language Models? - GitHub, https://github.com/NVIDIA/RULER
32. RULER: What Is the Real Context Size of Your Long-Context Language Model? | by Izzet Can Sorna - Medium, https://medium.com/@izzetcansorna/ruler-what-is-the-real-context-size-of-your-long-context-language-model-f994518b07e7
33. Ruler: What's the Real Context Size of Your Long-Context Language Models? - arXiv, https://arxiv.org/html/2404.06654v3
34. NoLiMa: Long-Context Evaluation Beyond Literal Matching - arXiv, https://arxiv.org/pdf/2502.05167
35. NoLiMa: Long-Context Evaluation Beyond Literal Matching - arXiv, https://arxiv.org/html/2502.05167v1
36. Lost in the Middle: How Language Models Use Long Contexts - arXiv, https://arxiv.org/html/2307.03172v1
37. Lost in the Middle: How Language Models Really Use Long Context (And Why It Matters), https://arafetlamari.medium.com/lost-in-the-middle-how-language-models-really-use-long-context-and-why-it-matters-f80947336870
38. Why Naive AI Agent Loops Collapse: ReAct and Its Five Failure Modes - Level Up Coding, https://levelup.gitconnected.com/why-naive-ai-agent-loops-collapse-react-and-its-five-failure-modes-1f957fc4df53
