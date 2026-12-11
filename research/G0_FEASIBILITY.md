# G0 Stage A feasibility

**Verified fact.** Stephen authorized G0 Stage A discovery on 2026-12-11. This review used the repository at `00a8842` and public primary-source documentation. It establishes a feasibility plan and an evidence shortlist. The [data gaps](DATA_GAPS.md), [dataset registry](DATASET_REGISTRY.md) and [resource registry](RESOURCE_REGISTRY.md) record coverage, rights and limitations. The review did not acquire datasets or run external project code.

## Engine feasibility under D-010

| Component | Proposed reuse or build assessment | Evidence required before a defensible implementation |
|---|---|---|
| Physics, FR-11 | Review RES-001 equations as a candidate reference and RES-002 for equipment constraints. Independently establish a simple analytic baseline. | Source drag, lift/Magnus and bounce parameters by ball and regime. Compare zero-drag flight, net crossing, landing and bounce to analytic or measured references. Record equipment, SI units, uncertainty, parameter provenance and tolerances. |
| Human Movement, FR-12 | Review general height evidence from DS-001 and the task protocol in RES-003. A bounded time-to-reach baseline is a proposal. Evidence for target-band parameters is open. | Observe synchronized court positions, contact timing and reach/interception labels. Validate acceleration, reaction, recovery and partner coverage separately from ball-flight assumptions. Report subgroup and missing-profile sensitivity. |
| Shot Behavior, FR-13 | Reuse frequency tables or stratified frequency estimates as statistical baselines. RES-004/005 are potential observational tooling references. No reviewed source supports assigning intent probabilities to the target band today. | Annotate incoming-ball state and available interceptions. Document which sources truly support intent labels. Compare conditional predictions against pooled and stratified frequencies with sparse-group fallback. |
| Execution, FR-14 | Review the drill protocol in RES-003 for possible labeling ideas. Start feasibility planning from a centered launch-deviation baseline only after paired evidence exists. | Need paired intended target and realized speed, angle, spin and contact state plus defined execution events by skill and shot type. No net/out duplication. Report coverage, annotation agreement, missing intent and sensitivity to unknowns. |
| Integrated rally logic, FR-14a | Use the approved contract and verify the official doubles rule edition. Keep observed returns as calibration evidence for the composed prediction. | Test no-interception termination, event ownership, legal bounce and fault sequences, correlated uncertainty, and consistency between per-shot and rally outputs. Verify court coordinate and time conventions with reference fixtures. |

## Ranked risks and dependencies

1. **Critical, target population and rights.** None of the reviewed candidates establishes the needed competitive doubles dataset with documented rights and skill coverage. Investigate partner provenance or a consented, later-authorized pilot. If neither is feasible, propose an evidence-supported scope restriction, such as court constraints and conditional scenarios with explicit uncertainty. Seek Stephen's decision before committing to either path.
2. **High, measurement validity.** Occlusion, unsynchronized views, unknown intent and missing launch/spin can make engine effects indistinguishable. Require a recording/annotation specification and agreement protocol. Preserve unknowns and withhold unsupported outputs.
3. **High, privacy and license.** Verify separate rights for recording, annotations, weights, code, and derived data and each downstream purpose. Before any identifiable acquisition, Stephen must approve NFR-06 controls and authorize G1. Keep material in approved storage. Camera and consent feasibility affect whether imported video is viable.
4. **High, leakage and calibration.** Recurring players and partners or repeated clips can contaminate evaluation. Reserve assessment data before development-facing profiling. If connected player groups are too large to split, seek independently collected sessions or cohorts and record residual overlap before accepting any validation claim.
5. **High, recommendation benefit.** Tactical review can test plausibility. Benefit requires separate outcome evidence from an approved controlled or defensible quasi-experimental design. Observed returns cannot answer what would have happened on unplayed shots.
6. **Moderate, product and platform fit.** Decide offline needs, rule variants, tendency inputs, independent human review, accessibility criteria and budget at the milestones in PROJECT_STATUS. Use target-device latency, accessibility and interaction constraints to compare options.

## Proposed validation plan

- **Predictive truth.** For an observed shot context, compare return-zone probabilities to a pooled frequency baseline and a skill/context-stratified frequency baseline on frozen data. Predefine zone boundaries, rally-ending categories, missing-data rules, proper multiclass scoring (log loss and Brier score), spatial error for observed landing/contact, and calibration plots with confidence intervals and counts by skill band. Measure selective coverage and error as uncertainty-based withholding increases.
- **Engine and integration checks.** Compare physics to analytic and reference cases. Score interception feasibility against observed opportunities only where labels support it. Review intent label agreement and report execution residuals where intent and launch are both observed. Check rule fixtures and correlated uncertainty through the integrated loop. Do not substitute timing from video or ball tracking for reaction-time ground truth.
- **Holdout.** In G1, assign anonymized group keys for players, sessions/matches and rallies. Keep all clips from a rally together and overlapping players or duplicate footage out of the evaluation split where feasible. Restrict access, record manifest version and split provenance, and preregister metrics and exclusions before reserved-data evaluation. Stephen approves numerical tolerances and thresholds before G3 testing.
- **Tactics and benefit.** Use separate SME plausibility rubrics and, later, a consented comparative outcome study with a predeclared endpoint such as decision quality or successful positioning. Report predictive, tactical and outcome evidence separately. No measurements exist from this review.

## Proposed privacy requirements for Stephen's review

Minimize fields and document purpose per field. Obtain documented consent and recording/venue rights before identifiable collection, with notice for all captured participants and a plan for bystanders. Use approved encrypted storage, least-privilege access with audit history, and separated identity keys. Define retention and withdrawal/deletion procedures for raw footage, derived records, backups and evaluation sets. Require explicit review of any provider, processor or third-party transfer, contractual reuse rights and hosting locations. Publish only approved aggregates. Retention periods, authorized roles and providers are open. No collection is proposed during Stage A.

## Platform options and G1 tooling

| Option | What to evaluate in later approved work |
|---|---|
| Mobile web/PWA | Distribution, offline/cache limits across platforms, responsive court gestures and screen reader support |
| Cross-platform app | Shared UX, native accessibility and interaction fidelity, offline packaging and upgrade burden |
| Native apps | Offline distribution and device integration, platform-specific maintenance and build infrastructure |

**Proposed decision.** Compare these against offline needs, representative devices, touch and accessibility behavior, computational budget and maintenance cost. For G1 only, consider a pinned standard-library scripting runtime for documented flat formats (RES-007), with any parser addition justified by an approved input format. Keep acquired material and held-out data outside Git. D-015 records the proposal.

## Completion dependencies

Independent source and feasibility review, an approved treatment of the amateur data gap, and Stephen's G0 completion approval remain open. Further public-source investigation can proceed within authorized Stage A. Any acquisition, code implementation or experiment needs separate authorization.
