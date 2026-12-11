# Data Gaps

Tracks data the project needs but has not found, cleared, or validated. Entries describe **needs and status**, not findings; do not record availability claims without registry evidence. Research owner: Antigravity. Review owner: Stephen.

## Entry Fields
`ID (GAP-###)` · Needed data · Engine/requirement · Required skill coverage · Why needed · Candidate sources (registry IDs) · Status (`Open` / `Candidate found` / `Mitigated` / `Accepted`) · Mitigation options · Impact if unresolved · Owner · Last reviewed

## Initial Data Needs (all **Open**, no sources evaluated yet)
| ID | Needed data | Engine / Req | Skill coverage needed | Status |
|---|---|---|---|---|
| GAP-001 | Shot-by-shot sequences with shot type, **observed placement and outcomes**; record **intended target separately — mark intent `Unknown` when not supported by the source** | Shot Behavior (FR-13) | Recreational, competitive amateur, pro | Open |
| GAP-002 | Observed return distributions by incoming shot and player skill — used as **evidence for calibrating integrated prediction**, not as direct single-engine inputs | Integrated prediction (FR-13, FR-14a) | All levels, amateur-priority | Open |
| GAP-003 | **Synchronized ball and player tracking** in shared court coordinates with timestamps, and annotated contact, bounce and interception events; sampling rate and quality (latency, dropout, position error) documented | Movement, Physics (FR-11, FR-12) | All levels | Open |
| GAP-004 | Reaction time, speed and acceleration norms for relevant populations | Movement (FR-12) | Varied ages/fitness | Open |
| GAP-005 | Anthropometrics (height, wingspan, reach) vs. performance | Movement (FR-12) | General | Open |
| GAP-006 | Ball aerodynamics, spin and bounce measurements for pickleballs | Physics (FR-11) | n/a | Open |
| GAP-007 | Paddle/ball contact: speed, spin and launch-angle distributions by skill | Physics/Execution (FR-11, FR-14) | All levels | Open |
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
| GAP-001/002/009/010 | **Unresolved question.** No verified rights-cleared candidate connects observed competitive doubles sequences to usable ratings. RES-006 constrains automated access. Coverage of 3.5–5.0 and transfer from pros are unverified. | Antigravity to investigate documented partner datasets and source terms in Stage A. Evaluate self-reported bands and a future consented annotation pilot with Stephen before any acquisition. |
| GAP-003 | **Verified fact.** RES-004/005 describe ball-tracking methods. Neither source establishes synchronized, calibrated four-player pickleball tracking for this scope. | Antigravity to compare metadata for camera geometry, shared time, contact/bounce labels, occlusion and dropped frames. Any measurement needs a later authorized acquisition. |
| GAP-004/005 | **Verified fact.** DS-001 covers general anthropometry. RES-003 describes a limited forehand protocol. Target-band reaction, acceleration, reach and recovery remain open. | Antigravity to source movement studies. Codex to review parameter transfer and sensitivity. |
| GAP-006/007/008 | **Verified fact.** RES-001/002 provide flight and equipment leads. RES-003 describes drill observations. Calibrated spin, bounce, launch and paired intent/realization evidence remain open. | Codex to audit reference cases and evidence needs. Antigravity to identify measured sources. Keep intent unknown unless supported and keep physical outcomes distinct from execution events. |
| GAP-011 | **Unresolved question.** No held-out predictive evidence, independent tactical assessment or recommendation benefit study was established. | Codex to propose predictive evaluation, Stephen to define SME review, and G5 owners to plan distinct consented outcome evaluation. |
