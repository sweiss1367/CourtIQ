# Project Status

Last updated: 2026-12-11 · Updated by: Codex · Only file recording current gate, authorizations and progress.

## Current Gate
**G0 in progress.** Stephen authorized Stage A discovery on 2026-12-11. G0 completion approval and G1 start authorization are pending.

## Authorizations Log
| Date | Authorization | Scope | By |
|---|---|---|---|
| 2026-12-06 | Initialization documentation | 14 governance files | Stephen |
| 2026-12-06 | Documentation revisions | Remediate Codex review M1–M6; no research, code, installs, downloads, commits | Stephen |
| 2026-12-06 | Formal approval of D-001–D-012 (D-006, D-010 initially conditional); record in docs only | Not a gate authorization | Stephen |
| 2026-12-06 | Close D-006/D-010 conditions: documentation corrections only (no research, installs, downloads, code, commits) | Not a gate authorization | Stephen |
| 2026-12-06 | Close D-006 and D-010 conditions on verification evidence; finalize foundation documentation (no G0, installs, downloads, code, commits) | Not a gate authorization | Stephen |
| 2026-12-11 | G0 start authorization | Stage A discovery only. Document findings and proposals on a branch for PR review. Separate approval required for implementation or advancing beyond Stage A. | Stephen |

## Completed
- Foundation governance and documentation are tracked on main. Independent Codex verification passed for D-006/D-010 (see Foundation Status).
- Initial Stage A source and feasibility review documented for independent review in [G0 feasibility](../research/G0_FEASIBILITY.md).

## Not Started
Dataset acquisition, empirical profiling, technology selection, application implementation, model tests and training remain unstarted. No measured research results exist.

## Foundation Status
**Foundation documentation complete (2026-12-06).** All twelve decisions D-001–D-012 are approved with **no open conditions**; D-006 and D-010 conditions were closed by Stephen on the evidence in DECISION_LOG. Stephen subsequently issued the scoped authorization above.

- **D-006 closed:** Claude Code v2.1.334, Codex v0.174.0 and Antigravity CLI v1.5.25 each passed fresh-session loading verification (canary `CIQ-AGENTS-CANARY-1`, `docs/ROADMAP.md`, role rules). Antigravity uses the pointer rule `.agents/rules/research-role.md`.
- **D-010 closed:** Codex final read-only verification PASS on all five checks (session `01a24d02-78c7-7bc3-ad3c-a71b5157dfe8`).
- Evidence: DECISION_LOG D-006 and D-010 (results as reported by Stephen).

**Approved G0 working scope (D-009):** competitive doubles; ≈3.5–5.0; skill-adaptive shot selection and opponent return prediction; personalized positioning recommendations; intuitive UX on four engines. Subject to G0 feasibility.

**Still pending:**
Claude Code formal independent review under D-004 and Stephen's Tier 3 approval, the evidence path for rated amateur doubles, remaining proposed requirements, acceptance-criteria refinements and G0 completion approval.

## Open Questions (owner, resolve by)
| # | Question | Owner | Resolve by |
|---|---|---|---|
| Q1 | ~~Confirm initial scope~~ Resolved 2026-12-06 (D-009 approved); feasibility checked at G0 | Stephen | Closed |
| Q2 | Platform target (native/PWA/cross-platform), offline need | Stephen, Codex proposes options | G0 close |
| Q3 | Singles/rule variants in scope? | Stephen | G0 close |
| Q4 | Tendency input method (manual vs. imported match/video data) | Stephen, Antigravity feasibility | G0 close |
| Q5 | Success metrics and thresholds | Stephen approves; Codex proposes | Metrics proposed at G0; thresholds before G3 |
| Q6 | Repository license/visibility beyond interim (D-007) | Stephen | Before G6 |
| Q7 | Human review in addition to Codex (D-004) | Stephen | G0 close |
| Q8 | Cost and compute budget | Stephen | G2 start |
| Q9 | Privacy/data-handling requirements for identifiable data | Stephen approves; Codex drafts | Before any G1 identifiable-data acquisition |
| Q10 | Accessibility measurable criteria | Stephen approves; Codex/Claude Code draft | Before G4 start |
| Q11 | ~~Fresh-session instruction-loading verification~~ Closed 2026-12-06 (all three clients PASS; D-006) | Stephen | Closed |
| Q13 | ~~Specify and verify D-010 corrections~~ Closed 2026-12-06 (Codex verification PASS) | Codex | Closed |
| Q12 | GitHub remote and branch protection: protection must **not block the first local commit**; configure before the first push to a shared remote or any merge | Stephen | Before first push/merge. On 2026-12-11, the GitHub branch API reported `protected: false` and `protection.enabled: false` for `main`. The separate active-rules endpoint returned HTTP 403. Historical first-push protection is Unknown. Stephen authorized PR-only changes, conversation resolution, blocked force pushes and deletion, and no routine bypass. Required GitHub approvals are deferred until a distinct eligible reviewer exists, and required checks are deferred until CI exists. The protection write returned HTTP 403 (`Resource not accessible by integration`). **Open.** Verify effective settings before merge. D-004 independent review remains mandatory. |
| Q14 | Python (or chosen scripting runtime) availability and version: **G1 environment verification item**, not a G0 blocker. Observed 2026-12-06: `python` not found in the Git Bash shell on this machine (Windows alias only); not otherwise investigated | Stephen/Claude Code | G1 start |
| Q15 | Rights-cleared evidence path for competitive doubles at approximately 3.5–5.0 | Antigravity investigates, Codex reviews feasibility, Stephen decides | G0 close |

## Assumptions (unvalidated)
- Suitable amateur-level (3.5–5.0 doubles) data may be scarce.
- DUPR standard terms restrict commercial service use and automated access. Separate partner rights, rating linkage and self-report validity remain open.
- Existing physics and movement references were screened for feasibility. Target-domain parameter validity and downstream suitability remain unverified.

## Key Risks
Amateur data scarcity; license/commercial limits; pro-to-amateur generalization; calibration; four-engine scope; instruction drift; player-data privacy; evaluation leakage.

## Next Recommended Action
Claude Code independently reviews the revised Stage A PR under D-004. Stephen evaluates the proposed decisions, evidence paths and remaining G0 criteria after review. See [G0 feasibility](../research/G0_FEASIBILITY.md).
