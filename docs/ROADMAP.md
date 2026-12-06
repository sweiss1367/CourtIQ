# Roadmap and Approval Gates

**Stephen is the approval authority for every gate.** Gate definitions are approved (D-002, 2026-12-06). Acceptance criteria are initial drafts, refined during G0 (refinements need Stephen's approval). No dates are committed.

## Gate Authority Model
- **Start authorization:** Stephen permits named work in a gate to begin. Recorded in PROJECT_STATUS with its scope. Does not approve any deliverable.
- **Completion approval:** Stephen accepts the gate's completed deliverables against its acceptance criteria.
- Default order is sequential. Stephen may authorize scoped overlap (e.g., minimal tooling for G1 before G0 closes); such exceptions are recorded in PROJECT_STATUS.
- Agent or Codex recommendations never substitute for either action.

**Universal blockers** (any gate): unmet acceptance criterion; undocumented or fabricated evidence; unresolved license/rights question on a used resource; required tests failing or unrun; missing independent review (per AGENTS.md §5 tier); known critical security/privacy issue; docs not updated.

## Resource Clearance Stages (cross-gate)
| Stage | Gate | Purpose |
|---|---|---|
| A. Discovery | G0 | Source verification, candidate discovery, preliminary licensing assessment, identification of unknowns. No data downloads or external code execution. |
| B. Acquisition | G1 | Authorized acquisition, profiling, standardization after rights and privacy checks. |
| C. Downstream clearance | Per use (G2+) | Separate Stephen approval for model training, product integration, and commercial use. |

Current gate and authorizations: [PROJECT_STATUS.md](PROJECT_STATUS.md).

---

## G0 — Discovery and Feasibility
- **Objective:** Determine feasibility, reusable resources and key unknowns before committing to data acquisition or architecture.
- **Deliverables:** Registry entries (verified only) from Stage A work; preliminary license and commercial-use assessment per candidate with unknowns listed; data-gap analysis; per-engine reuse-vs-build assessment; engine feasibility notes against the prediction contract (DEVELOPMENT_STANDARDS §5); technology *options* (not selections); proposed success metrics and baseline definitions; proposed initial scope assessment (PRODUCT_VISION); G1 data-processing tooling proposal; privacy and data-handling requirements draft.
- **Dependencies:** Start authorization from Stephen.
- **Acceptance criteria:** Every engine has a reuse assessment citing registry IDs; licenses read from primary sources; unknowns explicit; amateur-data availability for the 3.5–5.0 doubles scope stated; risks ranked; metrics, baselines and holdout principles proposed.
- **Validation:** Codex reviews feasibility reasoning; spot-check of registry facts.
- **Approval authority:** Stephen.
- **Blocked by:** Unverified licenses on candidates recommended for use; no viable data path for the proposed scope and no mitigation proposed.

## G1 — Data Acquisition, Profiling and Standardization
- **Objective:** Acquire approved data and make it documented, reproducible and safe to use.
- **Deliverables:** Approved datasets acquired with provenance (Stage B); privacy review and approved data-handling requirements (access, consent, storage, retention, deletion, third-party transfer) **before** any identifiable data; **evaluation-data reservation** defined and executed before development-facing profiling (grouped by player, match and rally to prevent leakage; stored with restricted access); scripted data profiles (measured); standardized schema, court coordinate system and time base; G1 environment verification (e.g., scripting runtime availability); reproducible ingestion scripts; data-quality report.
- **Dependencies:** G0 completion approval or Stephen's scoped start authorization; dataset entries cleared for acquisition.
- **Tooling allowance:** Minimal, approved data-processing tooling (e.g., scripting, notebooks or data libraries) may be used. It does not select or constrain the final application architecture (D-003).
- **Acceptance criteria:** Pipelines rerun to identical outputs; schema documented; profile statistics script-generated; license/consent recorded for all acquired data; holdout reserved and untouched by development.
- **Validation:** Automated data tests; independent re-run of profiling; checksum verification.
- **Approval authority:** Stephen.
- **Blocked by:** Unclear license/consent; identifiable data without approved privacy requirements; irreproducible pipeline; no evaluation reservation; severe skill-level coverage gaps without an approved mitigation.

## G2 — Architecture and Backend Intelligence Development
- **Objective:** Define architecture and build the four engines and their integration per the prediction contract.
- **Deliverables:** Architecture decision records; engine interfaces implementing the shared rally state and uncertainty propagation; Stage C clearance for training/integration of each resource used; baseline models before complex models; parameter provenance; unit and integration tests; reproducible run instructions; latency/size budgets.
- **Dependencies:** G1 completion (physics may start earlier only by scoped authorization).
- **Acceptance criteria:** Engines pass analytic/reference tests; contract satisfied without duplicated calculation or double-counted error; baselines implemented; dependency and license audit clean; independent architecture review complete.
- **Validation:** Codex architecture and code review; physics/maths verification; recorded test output.
- **Approval authority:** Stephen.
- **Blocked by:** Unreviewed architecture; unsourced critical parameters; uncleared resources used for training or integration; unpinned dependencies.

## G3 — Prediction Testing and Validation
- **Objective:** Quantify accuracy, calibration and skill-band performance, and assess evidence for recommendation value.
- **Deliverables:** Pre-registered validation protocol (metrics, splits, thresholds); results versus baselines on the reserved evaluation data; calibration analysis; per-skill-band results; ablations; error analysis; limitations report; a separate statement of what evidence supports (or does not support) claims that recommendations improve performance.
- **Dependencies:** G2 completion; reserved evaluation data intact.
- **Acceptance criteria:** Thresholds (set by Stephen before testing) met; no leakage; calibration within agreed tolerance; recommendations withheld or narrowed where evidence is insufficient; no claim of strategy benefit based solely on predictive accuracy or observational data about unplayed shots.
- **Validation:** Independent re-execution; Stephen's SME review of tactical plausibility.
- **Approval authority:** Stephen.
- **Blocked by:** Leakage; thresholds not pre-registered; unrun or irreproducible experiments; unacceptable performance in a targeted band without an approved scope limit.

## G4 — User Experience Integration
- **Objective:** Deliver the mobile-first interactive court experience on validated engines.
- **Deliverables:** UX design and prototypes; court visualization of trajectories, expected returns and positions; explanation and progressive-disclosure layers; optional profile inputs with defaults; user-facing uncertainty design; **measurable accessibility criteria defined before integration begins**, and audit results; performance budget results.
- **Dependencies:** G3 completion (or approved scoped subset); accessibility criteria approved.
- **Acceptance criteria:** Users can answer the four questions with minimal inputs and no technical configuration; accessibility criteria met; budgets met; low-evidence cases show narrowed or withheld recommendations; UI makes no unvalidated claims.
- **Validation:** Usability testing; accessibility audit; cross-device tests; UI tests.
- **Approval authority:** Stephen.
- **Blocked by:** Scientific configuration exposed to standard users; accessibility or performance failure; unvalidated predictions presented as fact.

## G5 — Real-World Testing and Refinement
- **Objective:** Test with real players and refine from evidence.
- **Deliverables:** Test plan with consent and privacy handling; pilot results; recommendation-usefulness measures; defects and drift findings; prioritized refinements; updated limitations.
- **Dependencies:** G4 completion; Stephen-approved participant consent process.
- **Acceptance criteria:** Pilot covers the target skill band; G0 success metrics evaluated on real data; critical defects resolved; model changes re-validated per G3.
- **Validation:** Pre-planned analysis; independent review of analysis.
- **Approval authority:** Stephen.
- **Blocked by:** Consent/privacy gaps; unresolved critical defects; unmet metrics without an approved path.

## G6 — Production Readiness and Potential Commercialization
- **Objective:** Confirm the product is safe, supportable and legally clear to release.
- **Deliverables:** Commercial-use clearance (Stage C) audit of all dependencies, data and models; security and privacy review; operations and cost model; support/update plan; release and rollback plan; commercialization proposal if pursued.
- **Dependencies:** G5 completion.
- **Acceptance criteria:** All shipped resources cleared for commercial use; security/privacy findings resolved; cost within approved budget; rollback exists.
- **Validation:** Independent security and license audit; load/cost testing; release rehearsal.
- **Approval authority:** Stephen (legal counsel input recommended for commercialization).
- **Blocked by:** Non-commercial or unknown-license resource in the shipped product; open critical/high security issue; no rollback plan.
