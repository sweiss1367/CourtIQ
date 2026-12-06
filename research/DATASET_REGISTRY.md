# Dataset Registry

Provenance and licensing record for every dataset considered or used. **Currently empty by design.** A dataset must be fully recorded and cleared here for each stage before use (AGENTS.md §7). Stage A (discovery) records metadata only; no data is downloaded until Stage B is authorized. Statistics must be **measured by script**, with the script and date recorded — never estimated or copied from marketing claims. Use `Unknown` where unverified.

## Field Definitions
| Field | Notes |
|---|---|
| ID | `DS-###`, sequential |
| Dataset name | |
| Source URL | Primary source |
| Category | Match/shot tracking, player tracking, ratings, biomechanics, ball physics, video, other |
| Intended application | Engine/requirement ID |
| License | Exact terms; link |
| Commercial-use restrictions | Yes/No/Unknown + detail |
| Collection method and consent | How collected; participant consent/privacy status |
| Skill-level coverage | Recreational / competitive amateur / pro; rating range if known |
| Content | Fields, shot types, court coordinates, units, frame rate (as observed) |
| Size (measured) | Rows/matches/shots/hours + script reference |
| Version / checksum | Release tag/date and SHA-256 |
| Dependencies | Tools/format requirements |
| Known limitations and biases | |
| Validation status | `Unreviewed` / `Profiled` / `Rejected` |
| Clearance (AGENTS.md §7) | A Discovery (G0), B Acquisition (G1), C-Train, C-Integrate, C-Commercial: `Not assessed` / `Preliminary` / `Cleared (date, by Stephen)` / `Blocked` |
| Privacy | Identifiable data? Consent basis; access, storage, retention, deletion, third-party transfer status (NFR-06) |
| Evaluation role | Development / reserved evaluation / not assigned; grouping keys (player, match, rally) |
| Integration complexity | Low / Medium / High / Unknown |
| Recommended next action | |
| Reviewed by / date | |

## Entry Template
```
### DS-### <Dataset name>
- Source URL:
- Category:
- Intended application:
- License:
- Commercial-use restrictions:
- Collection method and consent:
- Skill-level coverage:
- Content / schema:
- Size (measured, script + date):
- Version / checksum:
- Dependencies:
- Known limitations and biases:
- Validation status:
- Clearance (A / B / C-Train / C-Integrate / C-Commercial):
- Privacy (identifiable? consent, storage, retention, deletion, transfer):
- Evaluation role and grouping keys:
- Integration complexity:
- Recommended next action:
- Reviewed by / date:
- Epistemic label:
```

## Index
| ID | Name | Category | License | Commercial OK | Skill coverage | Status |
|---|---|---|---|---|---|---|
| *(none yet)* | | | | | | |

## Entries
*(none yet)*
