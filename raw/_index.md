# Raw Immutable Sources Catalog (`raw/_index.md`)

> **Policy (Day-1 Split per Agreement #4; Subagent Isolation & Coordinator-Only Writes per Agreement #3):** `raw/` is **strictly READ-ONLY** after ingestion. Do **not** preload `raw/` files during routine Q&A boots. Any inspection or synthesis of `raw/` artifacts MUST run inside a fresh disposable subagent returning distilled briefs `<= 1,500` tokens. Only the coordinator updates this index.

## Cataloged Sources

| File | Lines | Bytes | Provenance | SHA-256 | Summary |
| :--- | ---: | ---: | :--- | :--- | :--- |
| [handbook-independent-audit.md](handbook-independent-audit.md) | 436 | 32,444 | Historical ingest (`2026-12-19`, pre-decoupling) | `7779B9F05F31CCC11C9C488B4EEC292B20F773F2E4D0D8DE3DFDC0DE330CE540` | Independent technical audit of `context-window-management-guide.md` by Morgan Ellis (findings & severity catalog). |
| [handbook-remediation-plan.md](handbook-remediation-plan.md) | 1,381 | 61,810 | Historical ingest (`2026-12-19`, pre-decoupling) | `90C4CEF37F1D50A43BB4134D5F0006108687247BD8344E1BC1EC918BA8F66AE7` | Sequenced remediation plan (`HCM-001`–`HCM-015`) by Morgan Ellis; `HCM-011` already applied, remaining 14 patches tracked under `OPEN (0)` gate for `wiki/context-window-management-guide.md`. |
| [2026-12-20-independent-audit-prd.md](2026-12-20-independent-audit-prd.md) | 64 | 11,493 | `context-management @ ee5aff9` (relocated from root `2026-12-23`) | `984A54C9E8BBF6F23B7D10E9B65D1D24E0C10752C4E78E583D4582F4A83C7C7A` | Independent adverse-criticism audit of PRD v1 (six hardening safeguards resolved and ratified in `deliverables/2026-12-20-context-management-architecture-prd.md`). |
| [2026-12-20-independent-verbatim-audit-repo.md](2026-12-20-independent-verbatim-audit-repo.md) | 36 | 8,527 | `context-management @ fe43770` (relocated from root `2026-12-23`) | `30BA010512D3312878C602F94C4E7ECE6D2A526D5D4E592DBDE4AB59701F3151` | Independent verbatim audit of the 12 `context-management` governance files (all Gate A & Gate B Option 2 findings executed `2026-12-23`). |
