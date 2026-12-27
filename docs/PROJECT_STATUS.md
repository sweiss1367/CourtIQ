# Project Status

Last updated: 2026-12-27 · Updated by: ChatGPT · Only file recording current gate, authorizations and progress.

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
- Stage A discovery documentation merged in [PR #2](https://github.com/sweiss1367/CourtIQ/pull/2) on 2026-12-16. Claude Code's [PASS recommendation](https://github.com/sweiss1367/CourtIQ/pull/2#issuecomment-7630206691) covers the complete reviewed head. Verified on 2026-12-27: the live main merge has the original base and exact reviewed head as ordered parents. Stephen confirmed the intentional merge and public visibility.
- Stephen approved D-013–D-015 and the prior private GitHub Free procedure D-016 (recorded in [DECISION_LOG](DECISION_LOG.md)). These decisions approve the strategy, principles and bounded tooling proposal, not a dataset acquisition, final scope restriction or gate start.

## Not Started
Dataset acquisition, empirical profiling, technology selection, application implementation, model tests and training remain unstarted. No measured research results exist.

## Foundation Status
**Foundation documentation complete (2026-12-06).** All twelve decisions D-001–D-012 are approved with **no open conditions**; D-006 and D-010 conditions were closed by Stephen on the evidence in DECISION_LOG. Stephen subsequently issued the scoped authorization above.

- **D-006 closed:** Claude Code v2.1.334, Codex v0.174.0 and Antigravity CLI v1.5.25 each passed fresh-session loading verification (canary `CIQ-AGENTS-CANARY-1`, `docs/ROADMAP.md`, role rules). Antigravity uses the pointer rule `.agents/rules/research-role.md`.
- **D-010 closed:** Codex final read-only verification PASS on all five checks (session `01a24d02-78c7-7bc3-ad3c-a71b5157dfe8`).
- Evidence: DECISION_LOG D-006 and D-010 (results as reported by Stephen).

**Approved G0 working scope (D-009):** competitive doubles; ≈3.5–5.0; skill-adaptive shot selection and opponent return prediction; personalized positioning recommendations; intuitive UX on four engines. Subject to G0 feasibility.

**Still pending:**
Independent external-source spot-check (reviewer's external access was limited), Q15 evidence-route selection, G0-close product decisions (Q2–Q5 and Q7), any necessary acceptance-criteria refinements, and Stephen's explicit G0 completion approval. D-017 and exact branch-protection verification are separate governance items. No new data acquisition or implementation is authorized.

## Open Questions (owner, resolve by)
| # | Question | Owner | Resolve by |
|---|---|---|---|
| Q1 | ~~Confirm initial scope~~ Resolved 2026-12-06 (D-009 approved); feasibility checked at G0 | Stephen | Closed |
| Q2 | Platform target (native/PWA/cross-platform), offline need | Stephen, Codex proposes options | G0 close |
| Q3 | Singles/rule variants in scope? | Stephen | G0 close |
| Q4 | Tendency input method (manual vs. imported match/video data) | Stephen, Antigravity feasibility | G0 close |
| Q5 | Success metrics and thresholds | Stephen approves; Codex proposes | Metrics proposed at G0; thresholds before G3 |
| Q6 | Outbound repository license beyond interim (D-007; public visibility owner-confirmed, D-017) | Stephen | Before G6 |
| Q7 | Human review in addition to Codex (D-004) | Stephen | G0 close |
| Q8 | Cost and compute budget | Stephen | G2 start |
| Q9 | Privacy/data-handling requirements for identifiable data | Stephen approves; Codex drafts | Before any G1 identifiable-data acquisition |
| Q10 | Accessibility measurable criteria | Stephen approves; Codex/Claude Code draft | Before G4 start |
| Q11 | ~~Fresh-session instruction-loading verification~~ Closed 2026-12-06 (all three clients PASS; D-006) | Stephen | Closed |
| Q13 | ~~Specify and verify D-010 corrections~~ Closed 2026-12-06 (Codex verification PASS) | Codex | Closed |
| Q12 | GitHub change control for public GitHub Free | Stephen | **Open, targeted closure only.** Stephen confirmed the intentional public visibility and PR #2 merge. On 2026-12-27 GitHub returned `protected: true` and `protection.enabled: true` for `main`; live baseline `e87a324593a5b0765f4a271023077071a17ea362` matches the merge with the expected two parents. Detailed protection settings returned HTTP 403 and remain Unknown. Historical private-plan recovery and first-push protection are unverified. See [D-017](DECISION_LOG.md#d-017-public-repository-and-github-enforced-change-control) for the proposed replacement. Verify the previously authorized settings and obtain Stephen's explicit closure decision. |
| Q14 | Python (or chosen scripting runtime) availability and version: **G1 environment verification item**, not a G0 blocker. Observed 2026-12-06: `python` not found in the Git Bash shell on this machine (Windows alias only); not otherwise investigated | Stephen/Claude Code | G1 start |
| Q15 | Rights-cleared evidence path for competitive doubles at approximately 3.5–5.0 | Antigravity investigates, Codex reviews feasibility, Stephen decides | G0 close |

## Assumptions (unvalidated)
- Suitable amateur-level (3.5–5.0 doubles) data may be scarce.
- DUPR standard terms restrict commercial service use and automated access. Separate partner rights, rating linkage and self-report validity remain open.
- Existing physics and movement references were screened for feasibility. Target-domain parameter validity and downstream suitability remain unverified.

## Key Risks
Amateur data scarcity; license/commercial limits; pro-to-amateur generalization; calibration; four-engine scope; instruction drift; player-data privacy; evaluation leakage.

## Next Recommended Action
Finish the independent source spot-check and decide Q15 using the existing three evidence routes, not another broad discovery cycle. Resolve the remaining G0-close product questions and obtain Stephen's separate G0 completion decision. Review the narrow D-017 reconciliation and verify Q12's individual protections in parallel. See [G0 feasibility](../research/G0_FEASIBILITY.md) and [G0 criteria](ROADMAP.md#g0--discovery-and-feasibility).
