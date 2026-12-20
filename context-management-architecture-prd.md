To prevent context rot across a multi-day research project in the Google Antigravity desktop app, you do not need custom vector databases or invented folder schemes. The proven approach combines **Google Antigravity's native progressive-disclosure layout** with three field-tested agent architectures: **Andrej Karpathy's LLM Wiki pattern** (for indexing large raw sources without re-reading them), **Cline's Memory Bank + Anthropic's Long-Running Agent Harness** (for minimal-token fresh-chat handovers), and **Google Cloud's Antigravity Knowledge Worker separation** (keeping finished outputs strictly apart from raw inputs).

## 1. Recommended Workspace Folder Structure

Create this flat, single-level workspace structure inside your project folder. Research benchmarking long-context agents shows that **one level of flat index routing** outperforms deeply nested folder trees, which add tool-call overhead and can degrade retrieval accuracy.

```text
research-project/
├── AGENTS.md                        # Always-on router & rules (NOTE: exact filename)
├── index.md                         # Master catalog of wiki, raw, sessions, & deliverables
├── log.md                           # Append-only chronological activity log
│
├── .agents/                         # Google Antigravity native configuration
│   ├── rules/                       # Flat folder ONLY; every file needs YAML frontmatter
│   │   ├── research-protocol.md     # trigger: model_decision
│   │   └── deliverable-style.md     # trigger: glob ("deliverables/**")
│   └── skills/                      # Reusable SOPs loaded on demand via /skill-name
│       ├── ingest-source/
│       │   └── SKILL.md             # Reads raw/ -> creates wiki/ summaries -> updates index.md
│       └── session-handover/
│           └── SKILL.md             # Distills chat -> updates activeContext.md -> archives chat
│
├── memory-bank/                     # Cline Memory Bank + Anthropic Harness (continuity layer)
│   ├── projectBrief.md              # Static scope, core research questions, boundaries
│   ├── activeContext.md             # Compact handover doc (current focus, decisions, next steps)
│   └── tasks.json                   # Research milestones & status (JSON prevents accidental overwrites)
│
├── raw/                             # READ-ONLY immutable sources (PDFs, web exports, personal data)
├── wiki/                            # Compact, cross-linked Markdown summaries & entity notes
├── sessions/                        # Archived chat transcripts & dated session summaries
└── deliverables/                    # Final reports, briefs, tables, & drafts produced over time

```

---

## 2. Antigravity-Specific Rules You Must Follow

Google Antigravity has strict discovery rules that directly affect whether your files load automatically or get ignored:

* **Use `AGENTS.md` (or `GEMINI.md`), not `agent.md`:** Antigravity automatically discovers `AGENTS.md` or `GEMINI.md` at the workspace root and keeps it continuously active (`always_on`). Keep it short—it acts as your **routing map and guardrails**, not a data dump, because Antigravity enforces a **20,000-token combined rules budget** and truncates preloaded files past **24 KB**.
* **Keep `.agents/rules/` flat with valid YAML frontmatter:** Antigravity scans only immediate `.md` children inside `.agents/rules/` (subdirectories are ignored unless registered in `.agents/rules.json`). Every file inside `.agents/rules/` **must** start with YAML frontmatter declaring a snake_case `trigger:` (`always_on`, `model_decision`, `glob`, or `manual`)—if frontmatter is missing or camelCase (like `alwaysOn`), Antigravity **silently discards the rule**.
* **Use `.agents/skills/<name>/SKILL.md` instead of legacy Workflows:** Antigravity deprecated Workflows in favor of Agent Skills. Skills natively implement progressive disclosure: on every turn, Neon sees only each skill's `name` and `description` (recommended body under 500 lines). The full `SKILL.md` loads only when Neon detects a match or when you invoke `/ingest-source` or `/session-handover` manually.
* **Respect the per-read ceiling:** When Antigravity reads a file on demand, each read returns at most **800 lines or 45 KiB**. Splitting massive documents into focused notes inside `wiki/` prevents silent truncation during retrieval.

---

## 3. How Each Folder & File Achieves Your Two Goals

| Path | Proven Standard | When Neon Loads It | How It Prevents Context Rot |
| --- | --- | --- | --- |
| **`AGENTS.md`** | Antigravity Rules / Karpathy Schema | **Always-on** (every turn) | Holds only your directory map, read-first search protocol, and hard rules (e.g., *"Never read `raw/` unless explicitly asked"*). Costs under 500 tokens. |
| **`.agents/rules/*.md`** | Antigravity Modular Rules | **Progressive** (`model_decision` or `glob`) | Keeps formatting guidelines for deliverables out of context during research turns, loading them only when touching `deliverables/**`. |
| **`.agents/skills/`** | Open Agent Skills Standard | **On-demand** (autonomous or `/slash`) | Packages multi-step SOPs (source ingestion, handover, linting) so long procedure instructions don't sit in every prompt. |
| **`memory-bank/activeContext.md`** | Cline Memory Bank / Anthropic Handover | **Startup of every fresh chat** | Your compact resumption point: current hypothesis, recent decisions, open loops, and exact next actions. Rebuilds continuity without reading old chats. |
| **`memory-bank/tasks.json`** | Anthropic Long-Running Harness | **Startup & milestone checks** | Tracks research questions and deliverable milestones. Anthropic's testing showed models are far less likely to corrupt or prematurely mark items done in JSON than in Markdown. |
| **`index.md`** | Karpathy LLM Wiki | **First file read before any lookup** | A compact (~1,000–2,000 token) catalog listing every file in `wiki/`, `raw/`, `sessions/`, and `deliverables/` with a 1-line summary and path. |
| **`log.md`** | Karpathy LLM Wiki | **On-demand** (recent tail only) | Append-only chronological log (`## [YYYY-MM-DD] ingest | Topic`). Lets Neon check what changed recently without scanning the workspace. |
| **`raw/`** | Karpathy Raw Layer / Google Cloud `inbox/` | **Ingestion only** (cold storage) | Immutable source of truth. Because your 3 large research docs sit here untouched during normal Q&A, they never crowd the active context window. |
| **`wiki/`** | Karpathy Wiki Layer | **Targeted reads** (2–4 pages max) | Distilled concept, entity, and source-summary Markdown files with citations back to `raw/`. Real-world tests show this cuts token usage by up to 95%. |
| **`sessions/`** | Thread Archive Pattern | **Cold archive** (lookup via `index.md`) | Stores exported/saved raw chat histories (`YYYY-MM-DD-topic.md`) separately from `activeContext.md`, indexed by 1-line summaries in `index.md`. |
| **`deliverables/`** | Antigravity Artifacts / Briefs Separation | **On-demand** (when editing or citing) | Isolates finished reports, tables, and drafts from working notes so outputs stay clean and don't pollute ongoing research turns. |

---

## 4. Operational Lifecycle: How to Run Multi-Day Chats Without Bloat

Anthropic's context engineering research highlights that summarization alone isn't enough for multi-day work—reliable continuity requires combining **just-in-time retrieval**, **structured note-taking**, and **clean context resets**.

### A. Ingesting Heavy Documents (Isolating the Context Hit)

1. Drop your large research documents, web exports, or personal data files into `raw/`.
2. Open a dedicated **disposable ingestion chat** (or run `/ingest-source` in a fresh chat) so the massive raw tokens never pollute your main reasoning chat.
3. Instruct Neon (via your `ingest-source/SKILL.md`) to read one file at a time from `raw/`, write structured summary and topic pages into `wiki/` (citing exact filenames and sections), add 1-line entries with paths to `index.md`, and append a dated entry to `log.md`.
4. Close that ingestion chat. Your main research chats now query only the compact `wiki/` pages.

*Verification:* Open `index.md` and confirm every new `raw/` document has a path, a 1-line summary, and links to its corresponding `wiki/` pages.

### B. Selective Retrieval During Active Research

Add this explicit search protocol to your root `AGENTS.md`:

* *"Before answering any project question, read `index.md` first. Open only the 1–3 specific files in `wiki/`, `deliverables/`, or `sessions/` needed to answer. Never read files inside `raw/` unless I explicitly ask you to verify a raw quote or primary figure."*

*Verification:* Watch Antigravity's tool-call trace when you ask a question. Neon should read `index.md` followed by 2–4 targeted files, without touching `raw/` or scanning the whole directory.

### C. Starting a Fresh Chat With Minimal Context (Handover Protocol)

Before your current chat grows sluggish or hits high token usage:

1. Run `/session-handover` (your `session-handover/SKILL.md` skill).
2. Have Neon update `memory-bank/activeContext.md` (strictly capped under 150 lines: current focus, locked decisions, open questions, and exact next step), update statuses in `memory-bank/tasks.json`, save any valuable Q&A discoveries into `wiki/` or `sessions/`, and update `index.md`.
3. Open a **brand-new chat** in Antigravity and start with a single boot prompt: *"Read `memory-bank/activeContext.md`, `memory-bank/tasks.json`, and `index.md` to get up to speed, then wait for my next instruction."*

*Verification:* Neon should accurately summarize where you left off and list the next pending task while consuming only a tiny fraction of its context window—leaving nearly the entire window clean for the new session's reasoning.
