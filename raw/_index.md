# Raw Immutable Sources Catalog (`raw/_index.md`)

> **Policy (Day-1 Split per Agreement #4; Subagent Isolation & Coordinator-Only Writes per Agreement #3):** `raw/` is **strictly READ-ONLY** after ingestion. Do **not** preload `raw/` files during routine Q&A boots. Any inspection or synthesis of `raw/` artifacts MUST run inside a fresh disposable subagent (or targeted line-range read) returning distilled briefs `<= 1,500` tokens. Only the coordinator updates this index.

## Cataloged Sources

| File | Lines | Bytes | Provenance | SHA-256 | Summary |
| :--- | ---: | ---: | :--- | :--- | :--- |
| [handbook-independent-audit.md](handbook-independent-audit.md) | 436 | 32,444 | `zyne.store @ 2235f35` | `7779B9F05F31CCC11C9C488B4EEC292B20F773F2E4D0D8DE3DFDC0DE330CE540` | Independent technical audit of `context-window-management-guide.md` by Morgan Ellis (findings & severity catalog). |
| [handbook-remediation-plan.md](handbook-remediation-plan.md) | 1,381 | 61,810 | `zyne.store @ 2235f35` | `90C4CEF37F1D50A43BB4134D5F0006108687247BD8344E1BC1EC918BA8F66AE7` | Sequenced remediation plan (`HCM-001`–`HCM-015`) by Morgan Ellis; `HCM-011` applied in `zyne.store @ 8ee687d`, remaining patches unapplied under `OPEN (0)` gate. |
