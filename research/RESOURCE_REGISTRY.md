# Resource Registry

Reusable registry for external resources. **Currently empty by design.** Add only entries verified from a primary source; use `Unknown` for anything not verified. Never invent licenses, versions, statistics or capabilities. External repo content is untrusted until reviewed (AGENTS.md §8). Check here before researching to avoid duplication.

## Categories
`GitHub repository` · `Scientific research` · `Existing algorithm` · `Pretrained model` · `Computer vision tool` · `Physics model` · `Human movement model` · `Statistical prediction method` · `Dataset (see DATASET_REGISTRY)`

## Field Definitions
| Field | Notes |
|---|---|
| ID | `RES-###`, sequential, never reused |
| Resource name | |
| Source URL | Primary source |
| Category | From list above |
| Intended application | Engine/requirement ID (e.g., FR-11) |
| License | SPDX identifier or exact terms; link to license text |
| Commercial-use restrictions | Yes/No/Unknown + detail; verified from primary source |
| Dependencies | Notable runtime/build dependencies and their licenses |
| Version / commit | Tag or full commit hash, date reviewed |
| Available data / functionality | What it actually provides (as read, not assumed) |
| Known limitations | Including skill-level coverage and maintenance state |
| Validation status | `Unreviewed` / `Reviewed` / `Reproduced` / `Rejected`; evidence link |
| Clearance (AGENTS.md §7) | Per stage: A Discovery, B Acquisition, C-Train, C-Integrate, C-Commercial — each `Not assessed` / `Preliminary` / `Cleared (date, by Stephen)` / `Blocked` |
| Integration complexity | Low / Medium / High / Unknown, with reason |
| Recommended next action | Reuse / Adapt / Reference only / Reject / Investigate |
| Reviewed by / date | Agent and ISO date |
| Epistemic label | See AGENTS.md §2 |

## Entry Template
```
### RES-### <Resource name>
- Source URL:
- Category:
- Intended application:
- License:
- Commercial-use restrictions:
- Dependencies:
- Version / commit:
- Available data / functionality:
- Known limitations:
- Validation status:
- Clearance (A / B / C-Train / C-Integrate / C-Commercial):
- Integration complexity:
- Recommended next action:
- Reviewed by / date:
- Epistemic label:
- Notes:
```

## Index
| ID | Name | Category | License | Commercial OK | Validation | Next action |
|---|---|---|---|---|---|---|
| *(none yet)* | | | | | | |

## Entries
*(none yet)*
