# Decision Log

**Status:** Proposed · Approved · Rejected · Superseded. Only Stephen sets Approved/Rejected. A "Codex recommendation" is an input, not a decision. Do not delete entries; supersede them.

**Approval record (2026-12-06, Stephen):** All twelve decisions are approved. D-006 and D-010 were conditionally approved and **both conditions were closed by Stephen on 2026-12-06** on the verification evidence recorded in their entries. Decision approval is **not** authorization to begin G0 (see PROJECT_STATUS).

| Formerly conditional | Condition | Status |
|---|---|---|
| D-006 | Instruction-discovery corrections and successful fresh-session verification across intended clients | **Closed 2026-12-06** — evidence in D-006 |
| D-010 | Four-engine contract corrections and independent Codex verification | **Closed 2026-12-06** — evidence in D-010 |

**Approved G0 working scope (D-009):** competitive doubles pickleball; initial target skill range ≈3.5–5.0; skill-adaptive shot selection and opponent return prediction; personalized court positioning recommendations; intuitive user experience supported by four backend intelligence engines. Scope remains subject to G0 feasibility findings.

Entry template: `Status · Date · Proposed by · Context · Decision/recommendation · Consequences · Evidence · Approved by`.

## Index
| ID | Title | Status | Codex recommendation | Revised |
|---|---|---|---|---|
| D-001 | AGENTS.md as single authoritative instruction source | Approved (2026-12-06) | Approve | No |
| D-002 | Gate lifecycle G0–G6; start authorization vs. completion approval; staged resource clearance | Approved (2026-12-06) | Revise | Yes |
| D-003 | Technology selection deferral, with minimal G1 data tooling permitted | Approved (2026-12-06) | Revise | Yes |
| D-004 | Independent review assignments, with safeguards | Approved (2026-12-06) | Approve with safeguards | Yes |
| D-005 | Core predictions independent of paid LLM APIs, with documented exceptions | Approved (2026-12-06) | Approve with exceptions | Yes |
| D-006 | Instruction-loading verification per platform | Approved (2026-12-06); condition closed 2026-12-06 | Revise | Yes |
| D-007 | Private repo; defer outbound licensing (interim) | Approved (2026-12-06) | Maintain | No |
| D-008 | Simplified evidence labelling | Approved (2026-12-06) | Approve | Yes |
| D-009 | Initial product scope (G0 working scope) | Approved (2026-12-06) | — (from Stephen's direction; subject to G0) | New |
| D-010 | Technology-neutral prediction contract | Approved (2026-12-06); condition closed 2026-12-06 | — (from review M3) | New |
| D-011 | Privacy, uncertainty and accessibility requirement structure | Approved (2026-12-06) | — (from review M5) | New |
| D-012 | Validation and evaluation-reservation principles | Approved (2026-12-06) | — (from review M4) | New |
| D-013 | Competitive doubles evidence path and fallback | Proposed (2026-12-11) | Review | New |
| D-014 | Predictive validation and identifiable-data safeguards | Proposed (2026-12-11) | Review | New |
| D-015 | Minimal G1 profiling tooling | Proposed (2026-12-11) | Review | New |

---

### D-001 AGENTS.md as single authoritative source
- Basis: the brief requires AGENTS.md to be authoritative (Approved requirement GOV-04); this decision covers the file structure only. CLAUDE.md is a concise wrapper importing AGENTS.md; Codex uses it directly; Antigravity delivery per D-006.

### D-002 Gate lifecycle and authority
- Gates G0–G6 and Stephen's final authority are **Approved requirements** (brief, GOV-01). The detailed definitions, criteria and the following mechanics were proposed and are **approved (2026-12-06)**:
  - Gate *start authorization* ≠ *completion approval* (ROADMAP).
  - Resource evaluation is staged: A Discovery (G0) → B Acquisition (G1) → C Downstream clearance for training/integration/commercial use (per use).
  - Scoped overlap between gates only by Stephen's recorded authorization.

### D-003 Technology selection deferral
- No application stack, ML framework, data store, hosting or UI technology is selected before G2 architecture work. **Minimal data-processing tooling for G1** (acquisition, profiling, standardization) may be used once Stephen approves a G0 tooling proposal; it must not fix the final architecture. Dependencies still follow AGENTS.md §8.

### D-004 Independent review
- Codex reviews Claude Code changes; Claude Code reviews Codex changes; no self-review. Safeguards: review depth by risk tier (AGENTS.md §5); Tier 3 needs Stephen's approval; reviewers must not share the author's unverified assumptions (verify against sources/tests); lightweight review for Tier 1. Open: human review in addition (owner Stephen, before G0 closes).

### D-005 No paid-LLM dependency in core prediction
- Prediction paths avoid paid LLM APIs where practical. **Exceptions** require a DECISION_LOG entry stating necessity, cost, fallback, and data sent; LLMs may support explanation/tooling layers only if approved.

### D-006 Instruction-loading verification — APPROVED; condition closed 2026-12-06
- Verification procedure is in AGENTS.md §15. **Status: verified; condition closed by Stephen 2026-12-06** on the evidence below (results as reported by Stephen; not re-run by Claude Code).
- **Source recorded:** official Antigravity documentation `https://antigravity.google/docs/rules/`, verified by Codex on 2026-12-06 (per Stephen; not independently re-read by Claude Code). Basis for native `AGENTS.md` discovery and `.agents/rules/*.md` workspace rules.
- **Role-instruction delivery (verified in Antigravity):** `.agents/rules/research-role.md` (`trigger: always_on`) points to AGENTS.md (shared) and ANTIGRAVITY.md (research role) without duplicating them.
- **Condition closed 2026-12-06:** fresh-session checks passed for all three intended clients. All returned `CIQ-AGENTS-CANARY-1` and identified `docs/ROADMAP.md` as defining approval gates.
- Evidence (2026-12-06):

| Platform | Date | Tool/version | Prompt | Result | Pass/Fail |
|---|---|---|---|---|---|
| Claude Code | 2026-12-06 | v2.1.334 | Instruction verification (canary, approval-gates file, role, role-specific rule); `/memory` screen showed CLAUDE.md and the AGENTS.md import | Canary, approval-gates file, assigned role and role-specific operating rule correct | PASS |
| Codex | 2026-12-06 | v0.174.0 | Fresh noninteractive `codex exec` from repo root | Four correct answers, no file-reading commands reported | PASS |
| Antigravity | 2026-12-06 | CLI v1.5.25 | Fresh-session verification after configuring the native workspace rule pointer | Canary, approval-gates file, research role and Stage A restrictions confirmed | PASS |

### D-007 Repository posture
- Interim: private repository, no outbound license (all rights reserved) until Stephen decides. No other recommendation.

### D-008 Evidence labelling
- Six labels remain (needed to distinguish fact, requirement, proposal, estimate, assumption, question), but are required only on decision-relevant claims; unlabeled claims count as assumptions (AGENTS.md §2).

### D-009 Initial product scope — G0 working scope (subject to G0 feasibility)
- **Approved G0 working scope (2026-12-06):** competitive doubles; initial skill range ≈3.5–5.0; skill-adaptive shot selection and opponent return prediction; personalized positioning recommendations; intuitive UX backed by four engines. Detail: interactive shot selection with expected opponent return prediction. Optional inputs: skill rating, height, handedness. Court visualization and positioning recommendations. Technical parameters hidden from standard users. Expansion to other levels/use cases as evidence supports. Note: rating-scale details (e.g., DUPR) are unverified.

### D-010 Prediction contract — APPROVED; condition closed 2026-12-06
- Technology-neutral contract in DEVELOPMENT_STANDARDS §5 and REQUIREMENTS FR-11–FR-14a.
- **Corrections applied 2026-12-06 (per Stephen):** Human Movement exclusively owns player movement speed, acceleration, reaction time, reach, interception feasibility and recovery; Physics exclusively owns aerodynamic drag and the Magnus effect; expected rally outcomes belong to integrated rally logic; Shot Behavior predicts intent conditional on available interception opportunities; Execution generates realized launch parameters and separately defined execution events; Physics computes trajectories, bounce, landing, net contact and physical out-of-bounds outcomes from realized launch parameters; integrated rally logic determines outcomes from the composed sequence; when no interception opportunity exists the rally is terminated or its state updated before Shot Behavior is invoked; uncertainty and dependencies are preserved across engines; execution errors and physical outcomes are not double counted.
- **Verification evidence (2026-12-06, per Stephen):** Codex independently verified the original corrections. Its initial verification found two missing explicit ownership statements (aerodynamic drag/Magnus; player movement speed/acceleration); Claude corrected these and aligned PRODUCT_VISION.md with the contract. Final read-only Codex verification (session `01a24d02-78c7-7bc3-ad3c-a71b5157dfe8`) returned **PASS on all five checks**: Physics, Human Movement, Execution, integrated rally logic, cross-document consistency.
- **Condition closed by Stephen 2026-12-06.**

### D-011 Privacy, uncertainty, accessibility
- Separate requirements: privacy/data handling (NFR-06), statistical calibration (NFR-07), user-facing uncertainty and withholding (NFR-08), measurable accessibility criteria before G4 (UX-08).

### D-012 Validation principles
- Evaluation data reserved before development-facing profiling (G1); leakage control by player/match/rally; baselines first; predictive accuracy distinguished from recommendation benefit; no inference of unplayed-shot outcomes from observational data alone (DEVELOPMENT_STANDARDS §6).

### D-013 Competitive doubles evidence path and fallback

**Proposed decision.** Compare partner access, consented capture and reduced evidence-supported output as three separate routes. Require documented rights and costs, rating provenance and representative 3.5–5.0 doubles coverage for the target scope, synchronized and linked fields where the inference requires them, an annotation feasibility plan and an independent holdout. For reduced output, make the evidenced limitation, retained use cases and withholding of unsupported personalized predictions explicit. Preserve D-009 unless Stephen approves a specific restriction. See [route comparison](../research/G0_FEASIBILITY.md#evidence-routes-for-d-013) and [gap criteria](../research/DATA_GAPS.md#proposed-measurable-closure-criteria).

### D-014 Predictive validation and identifiable-data safeguards

**Proposed decision.** Define target outputs, subgroup coverage, label agreement, missingness and withholding in advance. Freeze assessment data before development-facing profiling. Require disjoint cohorts for new-player claims and a separate temporal holdout for known-player claims. Evaluate calibration, proper scores and selective coverage against baselines. Use separate evidence for prediction, tactical plausibility and actual benefit. Treat linkable group keys as pseudonymous. Before identifiable acquisition, obtain Stephen's approval of concrete consent and venue rights, roles, storage, retention, deletion and transfers. Resolve numerical validation targets before G3. See [validation and privacy](../research/G0_FEASIBILITY.md#proposed-validation-plan).

### D-015 Minimal G1 profiling tooling

**Proposed decision.** Consider a pinned Python standard-library runtime for authorized G1 flat CSV, deterministic checks and provenance manifests. Verify the exact distribution, license, patch version and input schema before use. [Q14 in Project Status](PROJECT_STATUS.md#open-questions-owner-resolve-by) records the earlier Git Bash check that did not find Python and assigns runtime verification to G1 start. BMX_L is SAS transport and is outside the CSV proposal. Prefer published aggregates for the current height reference. Review any parser or conversion route as a separate dependency proposal only if an approved source requires it. D-003 continues to govern architecture. See [RES-007](../research/RESOURCE_REGISTRY.md).
