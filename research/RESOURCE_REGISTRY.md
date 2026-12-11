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

**Verified facts** below describe publisher documentation and license terms read by Codex on 2026-12-11. Scientific results are author-reported. CourtIQ did not reproduce results or inspect datasets or weights. All entries are **A Preliminary**. B Acquisition and each downstream use (C-Train, C-Integrate, C-Commercial) are **Not assessed**, unless marked **Blocked** below. Integration complexity is preliminary.

| ID | Source and version reviewed | Application and limits | Rights and next action |
|---|---|---|---|
| RES-001 | [Pickleball Flight Dynamics](https://sportrxiv.org/index.php/server/preprint/view/456/version/580), SportRxiv v580 | FR-11 / GAP-006. Simplified flight model with a wind analysis. Reference for parameter sourcing and a flight baseline. The [paper](https://sportrxiv.org/index.php/server/preprint/download/456/958) omits spin, treats landing as an endpoint without a rebound model, and assumes constant horizontal wind. Its constant Cd ≈0.6 comes from a forward-facing Wiffle ball rather than a pickleball measurement. The appendix prints gravity as 9.18 m/s². The [author-linked plotting script at `304ad42`](https://github.com/0Strategist0/Pickleball/blob/304ad427695ecaacdb34001741a1d168d456d939/pickleball_plotting.py#L20) sets 9.81 m/s² and passes it to the solver. The exact revision used for every published result is Unknown. Use independently specified gravity and sensitivity bounds. | Preprint [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), which permits commercial reuse of covered material with attribution. The author-linked repo has no detected license and no root `LICENSE` at the inspected revision. A separate code or data grant is Unknown. Reference only. |
| RES-002 | [USA Pickleball Equipment Standards Manual](https://usapickleball.org/docs/rules/USAP-Equipment-Standards-Manual.pdf?source=rules), revision 3.0 (January 2025), linked from the [official rules site](https://usapickleball.org/rules/); [approved equipment database](https://equipment.usapickleball.org/) | FR-11 / GAP-006. Equipment standards and approved models are a starting point for equipment constraints. The linked manual documents ball diameter of 2.87–2.97 in (§2.D.3) and mass of 22.1–26.5 g (§2.D.4). §2.D.5 specifies a 30–34 in rebound from a 78 in drop onto granite under controlled conditions. Confirm edition applicability to the selected rules and ball before use. These acceptance limits are not flight or bounce coefficients. | Reuse and commercial permissions for the manual/database are unknown. Cite as a reference. Verify the current doubles rulebook separately for rally-rule fixtures. |
| RES-003 | [Amateur pickleball upper-limb preprint](https://sportrxiv.org/index.php/server/preprint/view/915/version/1131), SportRxiv v1131 | FR-12/FR-14. Describes single-phone forehand-drive trials with three expert coaches and ten novice students, all male (publisher-reported study design). Useful for reviewing annotation ideas. The protocol does not establish movement or execution distributions for rated competitive doubles. | Preprint CC BY 4.0. Raw video, annotations, code, participant consent and reuse rights are unknown. Reference only. |
| RES-004 | [TrackNet-Pickleball README](https://github.com/AndrewDettor/TrackNet-Pickleball/tree/6c15f954df708d9f153abdc25a4a4ec34d3b5386), pinned commit | GAP-003. Describes a video-to-ball-track workflow with hand-labeled frames, GPU requirements for training/inference and externally hosted weights. Player synchronization, court calibration and skill coverage are unverified. High integration complexity. | GitHub reports no detected license. The complete pinned tree contains no license, copying or notice filename. Rights for code, labels, footage and weights remain Unknown. B and C uses blocked pending rights evidence. Inspect as a methodological lead only. |
| RES-005 | [TrackNetV3 README](https://github.com/qaz812345/TrackNetV3/tree/6eda442ada1740573f200f836d93edc9a541ee86), pinned commit | GAP-003. Badminton shuttlecock tracking and occlusion repair with documented frame, visibility and pixel coordinates. Python/PyTorch per README. High domain-transfer and annotation burden. | [MIT-form license](https://github.com/qaz812345/TrackNetV3/blob/6eda442ada1740573f200f836d93edc9a541ee86/LICENSE) expressly covers the software, checkpoints and documentation subject to notice retention. Training-data rights and dependency terms require separate review. Reference only pending suitability and license review. |
| RES-006 | [DUPR Terms of Service](https://www.dupr.com/terms) and [Privacy Policy](https://www.dupr.com/privacy-policy), live pages | FR-08 / GAP-009. Standard terms limit service use to noncommercial internal business or personal use and expressly prohibit scraping and similar automated access. No approved source of rating-linked rally records was established. | Bulk use, API scope and commercial rights for CourtIQ are unknown. B and C uses blocked pending written rights and privacy approval. Evaluate voluntarily supplied self-report separately with documented provenance and privacy requirements. A paid or free rating feed needs separate written permission and data terms. |
| RES-007 | [Python 3.13 documentation and license](https://docs.python.org/3.13/license.html), [standard-library CSV documentation](https://docs.python.org/3.13/library/csv.html) | G1 tooling option for basic profiling and reproducible manifests. No third-party dependency is proposed for flat CSV. Other formats require separate review. | PSF License v2 permits use and distribution subject to its terms. Inspect the chosen distribution and pin the patch version before installation. Proposal only, see D-015. |
| RES-008 | [WCAG 2.2](https://www.w3.org/TR/WCAG22/), W3C Recommendation | UX-08. Source for drafting measurable accessibility criteria for touch interaction, contrast and non-color cues. | [W3C document license](https://www.w3.org/copyright/document-license/). Reference only. CourtIQ criteria remain open until Stephen approves them before G4. |
| RES-009 | [USA Pickleball Official Rulebook](https://usapickleball.org/rules/), 2026 edition identified by publisher | FR-14a / rule-state fixtures. The official PDF maps line calls to §8, dead balls/faults/hinders to §9, the two-bounce rule to §§10.A–10.A.2, non-volley-zone infractions to §11 and provisional rally scoring to §14.A. CourtIQ’s scoring variant remains open. Start the specification with the two-bounce rule, non-volley-zone faults, line calls and terminal state updates. | Official landing page is readable. The [linked viewer](https://ebooks.usapickleball.org/books/USAP-Official-Rulebook/) lists Non-Volley Zone Infractions at viewer navigation index 30. The [official 2026 PDF](https://usapickleball.org/docs/rules/USAP-Official-Rulebook.pdf?source=rules) begins §11 on printed page 25. These locators use different pagination schemes for the same section. Cite §11 and printed page 25. The PDF reserves all rights and directs readers to obtain written consent for copying or distribution. Cite clauses and use original wording for fixtures. Specific reuse permission remains open. Reference only. |
| RES-010 | [NCHS Anthropometric Reference Data, August 2021–August 2023](https://www.cdc.gov/nchs/fastats/body-measurements.htm) | FR-12 / GAP-005, DS-002. NCHS identifies the published tables as a general population reference. | The [report notice](https://www.cdc.gov/nchs/data/series/sr_03/sr03-050.pdf) identifies the report as public domain, permits reproduction and requests citation. [CDC general reuse policy](https://www.cdc.gov/other/agencymaterials.html) also identifies third-party exceptions. |
| RES-011 | [NASA Glenn atmosphere model](https://www.grc.nasa.gov/www/k-12/airplane/atmosmet.html), live reference | FR-11 / GAP-006. Metric pressure, temperature and density curve fits by altitude for reference scenarios. Does not estimate local court conditions or ball coefficients. | [NASA usage guidance](https://www.nasa.gov/nasa-brand-center/images-and-media/) calls for source acknowledgment and notes third-party and endorsement restrictions. Reference only. |
| RES-012 | [OpenCV calibration and 3D reconstruction](https://docs.opencv.org/4.13.0/d9/d0c/group__calib3d.html), 4.13.0 documentation | GAP-003/007. Candidate existing camera calibration, reprojection and triangulation algorithms. Requires matched points, synchronized views, camera calibration and field validation. Integration medium to high depending on capture. | [Apache-2.0 for OpenCV 4.5.0+](https://opencv.org/license/). Verify selected build, third-party notices and dependencies if later proposed. No dependency selection. |
| RES-013 | [OpenCap validation study](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011462), published 2023 | FR-12 / GAP-003/004/005. Two-smartphone movement pipeline compared against marker-based motion capture in laboratory tasks. Transfer to rapid four-player on-court motion, reaction and reach is Unknown. See DS-003 for associated data. | Article CC BY. Study reports consent to release some identifiable validation videos. Dataset, models, service and code terms require their own checks. Reference only. |
| RES-014 | [Gneiting and Raftery, Strictly Proper Scoring Rules](https://sites.stat.washington.edu/raftery/Research/PDF/Gneiting2007jasa.pdf), published 2007 | FR-13/14a and GAP-002/011. Mathematical reference for proper probabilistic scoring. Score calibration and selective coverage separately and use grouped uncertainty. | Free-to-read author-hosted paper. Redistribution rights Unknown. Cite the method. |
| RES-015 | [NWS Web API documentation](https://www.weather.gov/documentation/services-web-api), live | FR-11 / GAP-006, DS-004. Station observations can contextualize flight scenarios. Record station distance, time and uncertainty. | NWS describes API data as open and free for any purpose. See [reuse terms](https://www.weather.gov/disclaimer). |
| RES-016 | [Tennis Abstract Match Charting Project](https://github.com/JeffSackmann/tennis_MatchChartingProject), live README | GAP-001/010. Professional tennis shot-by-shot annotations illustrate a schema for observed shots and returns. Cross-sport transfer and target-population representativeness are unsupported. See DS-005. | CC BY-NC-SA 4.0 on the documented data. Commercial use blocked under those terms. Reference only. |
| RES-017 | [BaMP preprint](https://arxiv.org/html/2612.08939v1) v1 and [author project page](https://visual-ai.github.io/BaMP/) | GAP-003/006/007. Describes video-based ball trajectory reconstruction and alignment to retargeted racket-sport motion, including pickleball clips. Appendix A.5 uses synthetic tennis rallies for bounce localization in the absence of measured broadcast 3D truth. Pickleball bounce accuracy remains unverified. Target ratings, full four-player observations and actual launch/intent ground truth are Unknown. | arXiv non-exclusive distribution license for the paper. No independent data/code grant verified. Reference only. DS-006 tracks the corpus lead. |
| RES-018 | [OpenCap Processing at `72b5416`](https://github.com/opencap-org/opencap-processing/tree/72b5416bf6172fe3d9b42b01e1a02252362b20fc) and [license](https://github.com/opencap-org/opencap-processing/blob/72b5416bf6172fe3d9b42b01e1a02252362b20fc/LICENSE.md) | GAP-003/004. Existing open-source post-processing for movement kinematics. Distinct from capture service and model training/validation inputs. Integration complexity and target-court validity Unknown. | Repository declares Apache-2.0. Confirm version, dependency terms and any model assets independently if shortlisted. Reference only. |
