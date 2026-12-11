# Resource Registry

Reusable registry for external resources. Add only entries verified from a primary source; use `Unknown` for anything not verified. Never invent licenses, versions, statistics or capabilities. External repo content is untrusted until reviewed (AGENTS.md §8). Check here before researching to avoid duplication.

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

## Stage A shortlist

**Verified facts** below describe publisher documentation read by Codex on 2026-12-11. Review was limited to documentation and license terms. All entries are **A Preliminary**. B Acquisition and each downstream use (C-Train, C-Integrate, C-Commercial) are **Not assessed**, unless marked **Blocked** below. Integration complexity is preliminary.

| ID | Source and version reviewed | Application and limits | Rights and next action |
|---|---|---|---|
| RES-001 | [Pickleball Flight Dynamics](https://sportrxiv.org/index.php/server/preprint/view/456/version/580), SportRxiv v580 | FR-11 / GAP-006. Simplified flight model with a wind analysis. Reference for parameter sourcing and a flight baseline. Spin, bounce, ball-specific fit, equations and parameter ranges need independent review before use. | Preprint [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), which permits commercial reuse of covered material with attribution. Separate rights for any underlying data or code are unknown. Reference only. |
| RES-002 | [USA Pickleball equipment database](https://equipment.usapickleball.org/) and its [Equipment Standards Manual](https://equipment.usapickleball.org/docs/Equipment-Standards-Manual.pdf) link | FR-11 / GAP-006. Equipment standards and approved models are a starting point for equipment constraints. The landing page and manual availability were verified. Edition, numeric limits and applicability still need checking. | Reuse and commercial permissions for the manual/database are unknown. Cite as a reference. Verify the current doubles rulebook separately for rally-rule fixtures. |
| RES-003 | [Amateur pickleball upper-limb preprint](https://sportrxiv.org/index.php/server/preprint/view/915/version/1131), SportRxiv v1131 | FR-12/FR-14. Describes forehand-drive trials involving coaches and novice students. Useful for reviewing annotation ideas. The protocol does not establish movement or execution distributions for rated competitive doubles. | Preprint CC BY 4.0. Raw video, annotations, code, participant consent and reuse rights are unknown. Reference only. |
| RES-004 | [TrackNet-Pickleball README](https://github.com/AndrewDettor/TrackNet-Pickleball/tree/6c15f954df708d9f153abdc25a4a4ec34d3b5386), pinned commit | GAP-003. Describes a video-to-ball-track workflow with hand-labeled frames, GPU requirements for training/inference and externally hosted weights. Player synchronization, court calibration and skill coverage are unverified. High integration complexity. | GitHub metadata reported no detected license. Code, labels, footage and weights have unverified terms. B and C uses blocked pending rights evidence. Inspect as a methodological lead only. |
| RES-005 | [TrackNetV3 README](https://github.com/qaz812345/TrackNetV3/tree/6eda442ada1740573f200f836d93edc9a541ee86), pinned commit | GAP-003. Badminton shuttlecock tracking and occlusion repair with documented frame, visibility and pixel coordinates. Python/PyTorch per README. High domain-transfer and annotation burden. | [MIT-form license](https://github.com/qaz812345/TrackNetV3/blob/6eda442ada1740573f200f836d93edc9a541ee86/LICENSE) expressly covers the software, checkpoints and documentation subject to notice retention. Training-data rights and dependency terms require separate review. Reference only pending suitability and license review. |
| RES-006 | [DUPR Terms of Service](https://www.dupr.com/terms) and [Privacy Policy](https://www.dupr.com/privacy-policy), live pages | FR-08 / GAP-009. Terms expressly prohibit scraping and similar automated access. No approved source of rating-linked rally records was established. | Bulk use, API scope and commercial rights for CourtIQ are unknown. B and C uses blocked pending written rights and privacy approval. Evaluate optional self-report separately. |
| RES-007 | [Python 3.13 documentation and license](https://docs.python.org/3.13/license.html), [standard-library CSV documentation](https://docs.python.org/3.13/library/csv.html) | G1 tooling option for basic profiling and reproducible manifests. No third-party dependency is proposed for flat CSV. Other formats require separate review. | PSF License v2 permits use and distribution subject to its terms. Inspect the chosen distribution and pin the patch version before installation. Proposal only, see D-015. |
| RES-008 | [WCAG 2.2](https://www.w3.org/TR/WCAG22/), W3C Recommendation | UX-08. Source for drafting measurable accessibility criteria for touch interaction, contrast and non-color cues. | [W3C document license](https://www.w3.org/copyright/document-license/). Reference only. CourtIQ criteria remain open until Stephen approves them before G4. |
