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
| DS-001 | NHANES Body Measures (BMX_L) | Anthropometrics | CDC general public-domain policy, exceptions to verify | Unknown for product use | General survey population, pickleball rating unavailable | A Preliminary |
| DS-002 | NCHS published anthropometric reference tables | Aggregate anthropometrics | CDC public-domain policy subject to exceptions | Assess notices for intended reuse | US general population | A Preliminary |
| DS-003 | OpenCap lab validation data without videos | Biomechanics benchmark | Bundle-specific terms Unknown | Unknown | Laboratory participants, pickleball ratings Unknown | A Preliminary |
| DS-004 | NWS station observations | Environmental observations | NWS open-data policy | Preliminary yes per API terms | Not applicable | A Preliminary |
| DS-005 | Tennis Abstract Match Charting Project | Shot-event data | CC BY-NC-SA 4.0 | No under stated license | Professional tennis | A Preliminary, C-Commercial Blocked |
| DS-006 | BaMP pickleball clip corpus lead | Video-derived trajectories and retargeted motions | Data rights Unknown | Unknown | Rating coverage Unknown | A Preliminary, B and C Blocked pending rights evidence |
| DS-007 | Professional women's doubles point endings, v1 | Coded points | CC BY 4.0 in DOI deposit, blank license in Figshare API | Confirm artifact terms | Professional | A Preliminary |
| DS-008 | Pickleball_gender_Asymmetries | Coded mixed-doubles observations | CC BY 4.0 in DOI deposit | Preliminary for covered data | Elite | A Preliminary |
| DS-009 | Forehand upper-limb coordinates and kinematic features | Drill biomechanics | CC BY 4.0 in DOI deposit | Preliminary for covered data | Coach/novice study lead | A Preliminary |
| DS-010 | Controlled-launch landing coordinates for two ball designs | Ball physics | Author request, no published grant verified | Unknown | Equipment study | A Preliminary |

## Entries
### DS-001 NHANES Body Measures (BMX_L)

- **Verified fact**, reviewed by Codex on 2026-12-11 from the [CDC codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/BMX_L.htm). The August 2021–August 2023 examination component documents standing height in centimeters and other body measures. Source protocol is linked from the codebook. File format is SAS transport. The data file was not inspected.
- **Intended application.** GAP-005 / FR-12 general-population height reference only. It does not establish pickleball reach, response speed, skill-band coverage or on-court performance.
- **Rights.** The [NCHS Data User Agreement](https://www.cdc.gov/nchs/policy/data-user-agreement.html) limits public-use files to statistical analysis or reporting and prohibits re-identification and linkage to individually identifiable files. [CDC's general reuse policy](https://www.cdc.gov/other/agencymaterials.html) does not supersede those conditions. Commercial product use and identifiable linkage are outside the proposed use. Participant consent documentation for CourtIQ-specific reuse is Unknown. See DS-002 for published summaries.
- **Validation and clearance.** Unreviewed as data. A Preliminary. B, C-Train, C-Integrate and C-Commercial Not assessed. Size and checksum unmeasured. Evaluation role unassigned. Format tooling and integration complexity unassessed.
- **Next action.** Assess whether a public reference table is sufficient. Any proposed later microdata use needs a documented purpose and explicit rights and handling review.

**Unresolved question.** The public-source review did not verify a dataset with synchronized four-player and ball observations, rally events, documented participant rights and a defensible ≈3.5–5.0 doubles skill breakdown. This is a finding about the sources inspected. The tracking and rating leads are indexed in the resource registry pending dataset-specific provenance.

### Additional Stage A candidates

Reviewed by Codex on 2026-12-11 from publisher documentation. All entries are unprofiled, with size and checksum Unknown and no evaluation assignment. Unless explicitly blocked, B, C-Train, C-Integrate and C-Commercial are Not assessed. No data or dependencies were acquired.

| ID | Provenance and content | Rights, collection, privacy and limitations | Proposed use and integration |
|---|---|---|---|
| DS-002 | [Published NCHS aggregate reference tables](https://www.cdc.gov/nchs/data/series/sr_03/sr03-050.pdf), August 2021–August 2023 NHANES; [publisher summary](https://www.cdc.gov/nchs/fastats/body-measurements.htm). | Published aggregates, no participant linkage proposed. The report notice identifies the contents as public domain, permits reproduction and requests citation. CDC’s general policy retains exceptions for separately sourced materials. General population with no skill or reach measurements. | GAP-005 height reference or sensitivity bounds. Low complexity for citing the report and its aggregate tables. |
| DS-003 | [OpenCap SimTK project](https://simtk.org/projects/opencap), lab validation bundle without video. Publisher describes marker-based capture, force data and processed kinematics. Exact bundle release Unknown. | License, privacy and consent basis for this particular bundle Unknown. Published article terms and consent to release some separate videos do not determine downstream rights. No target doubles coverage. | GAP-003/004/005 benchmark candidate for measurement methods. Medium to high complexity, archive schema and tool dependencies Unknown. |
| DS-004 | [NWS station observations](https://www.weather.gov/documentation/services-web-api), live station/timestamp records. | No participant data. Public API documentation states free use for any purpose; see [NWS conditions](https://www.weather.gov/disclaimer). Court-level representativeness Unknown. | GAP-006 wind and temperature context. Low to medium complexity. Station/time provenance and distance required. |
| DS-005 | [Tennis Abstract Match Charting Project](https://github.com/JeffSackmann/tennis_MatchChartingProject), live repository documentation for crowdsourced shot-level tennis annotations. | CC BY-NC-SA 4.0 for the data. Player identifiers and underlying observation/reuse arrangements for any CourtIQ use require assessment. Commercial reuse blocked under the stated license. | GAP-001/010 schema reference only. Transfer to competitive doubles pickleball unsupported. Integration complexity Unknown. |
| DS-006 | [BaMP v1 appendix A](https://arxiv.org/html/2612.08939v1), author-reported pickleball subset of a cross-sport robot training corpus. Derived motion and trajectories use video sources including YouTube. | Release, exact schema, rights chain, participant permissions and skill coverage Unknown. The preprint license does not grant rights to the source footage or derived corpus. B and C uses blocked pending evidence. | GAP-003/006/007 reconstruction method reference. Needs target-domain ground truth, full synchronization and provenance for any stronger claim. High integration complexity. |
| DS-007 | [Figshare v1 metadata](https://api.figshare.com/v2/articles/32846522/versions/1). The depositor describes coded points from professional women's doubles semifinals and finals on the 2023 PPA Tour. The listed SPSS file covers service outcome, rally-length bin, striking and finishing zones, point winner, ending mechanism and final stroke type. | The [deposited DOI record](https://api.datacite.org/dois/10.6084/m9.figshare.32846522.v1) names CC BY 4.0. Figshare's v1 API returned empty license fields. Confirm governing artifact terms before acquisition. Upstream footage and participant permissions are Unknown. | GAP-001/002/010/011. Can inform a pro point-ending baseline or taxonomy. It provides no documented full shot sequence, intended target, verified amateur ratings or synchronized trajectories. Medium complexity. |
| DS-008 | The [mixed-doubles pilot](https://doi.org/10.3390/sports13110397) identifies its [specific Zenodo deposit](https://doi.org/10.5281/zenodo.17086500). The study coded final and penultimate shots from elite PPA matches. Exact artifact schema and grouping IDs are Unknown. | [Zenodo's DOI metadata](https://api.datacite.org/dois/10.5281/zenodo.17086500) records author copyright and CC BY 4.0. Attribute covered material. The paper reports a study-specific waiver for public footage. Video rights and privacy for CourtIQ’s intended use remain Unknown. | GAP-001/002/010. Compare terminal sequence definitions with DS-007. Track overlap by tournament/match and keep cohorts distinct. Target-band coverage, intended target and continuous tracking are unverified. Integration complexity Unknown. |
| DS-009 | [Zhang's specific deposit](https://doi.org/10.5281/zenodo.21062621) describes 2D pose coordinates and derived upper-limb features in forehand-drive trials. Author, task and reported trial count match RES-003. An attempt-level crosswalk remains unverified. | [Zenodo's DOI metadata](https://api.datacite.org/dois/10.5281/zenodo.21062621) specifies CC BY 4.0. Direct Zenodo pages returned HTTP 403 in this review. The deposit declaration covers the described data. Video, participant permissions and re-use of external model assets require separate assessment. | GAP-004/007/008. Can inform elbow-feature definitions and pose error checks. Ball spin, intended target and four-player interception/recovery remain unsupported. Integration complexity Unknown. |
| DS-010 | Lin et al. describe per-launch landing coordinates for author-manufactured 36- and 40-hole designs in the [corrected publisher record](https://doi.org/10.1007/s12283-026-00577-0). | The authors report availability on reasonable request and no commercial or confidentiality restrictions. No public data file or artifact-specific reuse grant was verified. No request was made. | GAP-006. Candidate equipment-specific dispersion reference. Positions alone cannot isolate aerodynamic drag, lift, launch variability or rebound. Schema, license and integration complexity Unknown. |
