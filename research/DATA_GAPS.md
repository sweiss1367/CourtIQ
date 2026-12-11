# Data Gaps

Tracks data the project needs but has not found, cleared, or validated. Entries describe **needs and status**, not findings; do not record availability claims without registry evidence. Research owner: Antigravity. Formal independent reviewer for Codex changes: Claude Code. Decision and gate owner: Stephen.

## Entry Fields
`ID (GAP-###)` · Needed data · Engine/requirement · Required skill coverage · Why needed · Candidate sources (registry IDs) · Status (`Open` / `Candidate found` / `Mitigated` / `Accepted`) · Mitigation options · Impact if unresolved · Owner · Last reviewed

## Data Needs and Status
| ID | Needed data | Engine / Req | Skill coverage needed | Status |
|---|---|---|---|---|
| GAP-001 | Shot-by-shot sequences with shot type, **observed placement and outcomes**; record **intended target separately — mark intent `Unknown` when not supported by the source** | Shot Behavior (FR-13) | Recreational, competitive amateur, pro | Open |
| GAP-002 | Observed return distributions by incoming shot and player skill — used as **evidence for calibrating integrated prediction**, not as direct single-engine inputs | Integrated prediction (FR-13, FR-14a) | All levels, amateur-priority | Open |
| GAP-003 | **Synchronized ball and player tracking** in shared court coordinates with timestamps, and annotated contact, bounce and interception events; sampling rate and quality (latency, dropout, position error) documented | Movement, Physics (FR-11, FR-12) | All levels | Open |
| GAP-004 | Reaction time, speed and acceleration norms for relevant populations | Movement (FR-12) | Varied ages/fitness | Open |
| GAP-005 | Anthropometrics (height, wingspan, reach) vs. performance | Movement (FR-12) | General | Open |
| GAP-006 | Ball aerodynamics, spin and bounce measurements for pickleballs | Physics (FR-11) | n/a | Open |
| GAP-007 | Paddle/ball contact: speed, spin and launch-angle distributions by skill | Execution (FR-14); realized launch feeds Physics (FR-11) | All levels | Open |
| GAP-008 | Placement accuracy and error rates by shot type and skill — **realized placement vs. intended target** (intent `Unknown` when unsupported); execution events separated from physical outcomes | Execution (FR-14) | All levels | Open |
| GAP-009 | Rating (DUPR or equivalent) linked to match/shot data; terms of use | Profiles (FR-08) | All levels | Open |
| GAP-010 | Amateur-vs-pro behavioral differences evidence | Shot Behavior (DR-02) | Amateur and pro | Open |
| GAP-011 | Three distinct evidence types, tracked separately: (a) **predictive ground truth** (observed outcomes), (b) **expert tactical assessment** (SME judgments), (c) **evidence of actual performance improvement** (outcome studies of players following recommendations) | G3 validation, G5 | All levels | Open |

## Notes
- Skill-level coverage is a first-class requirement (DR-01, DR-02): pro-only data must be flagged and not assumed representative of amateurs.
- Mitigation options are to be researched at G0; none is selected. Candidates for discussion only: new data collection, partnerships, synthetic data with stated assumptions, or restricted scope.

## Stage A review, 2026-12-11

| Gaps | Evidence and remaining need | Proposed mitigation and next owner |
|---|---|---|
| GAP-001/002/009/010 | **Unresolved question.** No verified rights-cleared candidate connects observed competitive doubles sequences to usable ratings. RES-006 constrains automated access. Coverage of 3.5–5.0 and transfer from pros are unverified. | Antigravity to investigate documented partner datasets and source terms in Stage A. Compare separately licensed partner access, consented capture and reduced output scope under D-013. Self-reported bands require their own validation. |
| GAP-003 | **Verified fact.** RES-004/005 describe ball-tracking methods. Neither source establishes synchronized, calibrated four-player pickleball tracking for this scope. | Antigravity to compare metadata for camera geometry, shared time, contact/bounce labels, occlusion and dropped frames. Any measurement needs a later authorized acquisition. |
| GAP-004/005 | **Verified fact.** DS-001 covers general anthropometry. RES-003 describes a limited forehand protocol. Target-band reaction, acceleration, reach and recovery remain open. | Antigravity to source movement studies. Codex to review parameter transfer and sensitivity. |
| GAP-006/007/008 | **Verified fact.** RES-001/002 provide flight and equipment leads. RES-003 describes drill observations. Calibrated spin, bounce, launch and paired intent/realization evidence remain open. | Codex to audit reference cases and evidence needs. Antigravity to identify measured sources. Keep intent unknown unless supported and keep physical outcomes distinct from execution events. |
| GAP-011 | **Unresolved question.** No held-out predictive evidence, independent tactical assessment or recommendation benefit study was established. | Codex to propose predictive evaluation, Stephen to define SME review, and G5 owners to plan distinct consented outcome evaluation. |

## Proposed measurable closure criteria

Each criterion is a proposed evidence check. Stage A records metadata feasibility. Measurement, label audits and reserved-data evaluation belong to separately authorized stages. Before acquisition planning, propose tolerances from the smallest decision-relevant difference and sample targets from precision and independent group counts. Stephen approves thresholds before G3 testing. All gaps remain open and sources only support the uses listed.

| Gap | Measure or deliverable for resolution | Evidence path and proposed owner |
|---|---|---|
| GAP-001 | Audit field availability for shot type, observed location and end state by skill and shot family. Report eligible-shot and documented-intent coverage, inter-rater agreement and Unknown rate on a double-coded sample. | RES-004/005/016 inform schema only. Antigravity investigates target footage and labels. |
| GAP-002 | For every retained skill/context bin, report independent-player and rally counts, coverage, log loss, Brier score and calibration intervals versus pooled and stratified baselines. Require approved precision and selective coverage on held-out doubles. | Requires matched return sequences, ratings and incoming-shot context. Codex proposes evaluation. |
| GAP-003 | Show common court coordinates and clock; measure median and 95th-percentile synchronization and reprojection/world-coordinate error, event timing error, jitter and dropout by camera and occlusion stratum. Log imputed intervals. | RES-004/005/012/013/017 inform instrumentation. Antigravity assesses candidate coverage. |
| GAP-004 | Measure independently defined cue-to-movement delay, speed, acceleration and recovery interval; report distributions, uncertainty and test–retest error for retained groups. | RES-003/013 inform instrumentation. Target task and population still required. Antigravity sources studies. |
| GAP-005 | Identify representative height data and weighted reference quantiles. Pair measured reach and interception with on-court outcomes, report coverage and held-out error by relevant profile or missing-profile group. | DS-002 supplies height only; DS-003 supports methods cross-check. Codex assesses transfer assumptions. |
| GAP-006 | For each supported ball model, surface and speed/spin regime, report replicate counts, parameter uncertainty and held-out errors for time of flight, net height, landing and rebound. Compare with a zero-drag reference and equipment constraints. | RES-001/002/011 and DS-004 supply priors, standards or environmental inputs. Equipment-specific measurements still required. Codex assesses reference criteria. |
| GAP-007 | Record pre/post-contact states and launch speed, elevation, azimuth and spin units; report instrumentation error, valid measurement rate and distribution uncertainty by shot and skill group. | RES-003/012/017 inform protocol. Equipment-specific launch observations still required. Antigravity investigates provenance. |
| GAP-008 | Collect paired intended targets and realizations under a documented elicitation protocol. Report double-coded agreement, paired coverage and residual uncertainty by skill/context, with execution-event definitions that exclude net/out results. | Match intent and launch on the same attempt. Antigravity investigates elicitation feasibility; Codex reviews residual definitions. |
| GAP-009 | Audit rating provenance, scale, date, uncertainty and linkage permissions. Report linkage completeness and coverage by rating band and independent player, and overlap or disagreement where self-report is compared with verified ratings. | RES-006 restricts standard access. Antigravity evaluates written partner terms and self-report evidence. |
| GAP-010 | Estimate amateur and professional differences on common outcome/context definitions with uncertainty and a target-amateur holdout; check shifts and abstain outside supported groups. | Cross-sport or pro-only references provide methods only. Codex evaluates transport. |
| GAP-011 | Obtain three distinct deliverables: reserved-data prediction scores and intervals, independent SME rubric ratings and agreement, and a separately authorized comparative benefit study with predeclared endpoint, effect and uncertainty. | Codex proposes prediction measures; Stephen defines SME review; later outcome-study owner to be assigned. |
