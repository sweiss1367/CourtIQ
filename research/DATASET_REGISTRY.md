# Dataset Registry

Provenance and licensing record for every dataset considered or used. A dataset must be fully recorded and cleared here for each stage before use (AGENTS.md §7). Stage A (discovery) records metadata only; no data is downloaded until Stage B is authorized. Statistics must be **measured by script**, with the script and date recorded — never estimated or copied from marketing claims. Use `Unknown` where unverified.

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
| DS-001 | NHANES Body Measures (BMX_L) | Anthropometrics | CDC general public-domain policy, exceptions to verify | Preliminary | General survey population, pickleball rating unavailable | A Preliminary |

## Entries
### DS-001 NHANES Body Measures (BMX_L)

- **Verified fact**, reviewed by Codex on 2026-12-11 from the [CDC codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/BMX_L.htm). The August 2021–August 2023 examination component documents standing height in centimeters and other body measures. Source protocol is linked from the codebook. File format is SAS transport. The data file was not inspected.
- **Intended application.** GAP-005 / FR-12 general-population height reference only. It does not establish pickleball reach, response speed, skill-band coverage or on-court performance.
- **Rights.** [CDC agency materials policy](https://www.cdc.gov/other/agencymaterials.html) describes its usual public-domain posture and exceptions. Confirm dataset-specific conditions and commercial use before acquisition. Consent and handling applicability for CourtIQ are unverified. No participant linkage proposed.
- **Validation and clearance.** Unreviewed as data. A Preliminary. B, C-Train, C-Integrate and C-Commercial Not assessed. Size and checksum unmeasured. Evaluation role unassigned. Format tooling and integration complexity unassessed.
- **Next action.** Assess whether a public reference table is sufficient. Any proposed later microdata use needs a documented purpose and explicit rights and handling review.

**Unresolved question.** The public-source review did not verify a dataset with synchronized four-player and ball observations, rally events, documented participant rights and a defensible ≈3.5–5.0 doubles skill breakdown. This is a finding about the sources inspected. The tracking and rating leads are indexed in the resource registry pending dataset-specific provenance.
