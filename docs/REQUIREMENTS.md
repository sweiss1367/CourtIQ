# Requirements

**Status values:** `Approved` (from Stephen's initial brief only; agent-authored items are never Approved) · `Proposed` (awaiting approval; decision approvals are in DECISION_LOG) · `Open` (question). Priority and acceptance criteria are `TBD` until G0 approval; do not treat TBD as met.

ID scheme: `FR-` functional, `NFR-` non-functional, `UX-` experience, `DR-` data, `GOV-` governance.

## Functional
| ID | Requirement | Status |
|---|---|---|
| FR-01 | Recommend shot selection and target placement | Approved |
| FR-02 | Predict expected opponent return locations (probabilistic) | Approved |
| FR-03 | Recommend positioning for the user and partner | Approved |
| FR-04 | Explain why a strategy suits the matchup | Approved |
| FR-05 | Identify opponent vulnerabilities | Approved |
| FR-06 | Suggest/compare shot sequences and tactical strategies | Approved |
| FR-07 | Interactive learning to improve decision-making and anticipation | Approved |
| FR-08 | Player profiles: DUPR/estimated rating, height, dominant hand, position, style, observed tendencies, optional physical traits | Approved |
| FR-09 | Predictions adapt to all four players' profiles | Approved |
| FR-10 | Missing profile fields use validated defaults with uncertainty | Approved |
| FR-11 | Physics engine: from **realized launch parameters**, compute trajectory, bounce, landing, net contact/clearance and physical out-of-bounds outcomes; **exclusively owns aerodynamic drag and the Magnus effect**, including their effects on trajectory, velocity and spin-dependent flight (parameters TBD) | Approved (scope); contract per D-010 (approved) |
| FR-12 | Human Movement engine: **exclusively owns** player movement speed, acceleration, reaction time, reach, interception feasibility and recovery; also coverage and partner coordination | Approved (scope); contract per D-010 (approved) |
| FR-13 | Shot Behavior engine: intended shot selection **conditional on available interception opportunities** (skill-specific, sequences, opponent adaptation); not invoked when no opportunity exists | Approved (scope); contract per D-010 (approved) |
| FR-14 | Execution engine: generates **realized launch parameters** and separately defined execution events (accuracy, consistency, error probability); does not decide physical outcomes | Approved (scope); contract per D-010 (approved) |
| FR-14a | Integrated rally logic: composes outputs from all four engines and exclusively owns expected rally outcomes (determined from the composed sequence); terminates or updates rally state when no interception opportunity exists; preserves uncertainty and dependencies across engines; prevents double counting of execution errors and physical outcomes | Approved (D-010) |
| FR-15 | Forward prediction, reverse optimization, positioning recommendation, strategy comparison | Approved (eventual) |

## Experience
| ID | Requirement | Status |
|---|---|---|
| UX-01 | Mobile-first | Approved |
| UX-02 | Interactive court as primary interface | Approved |
| UX-03 | Minimal required inputs; intelligent defaults | Approved |
| UX-04 | Visual trajectories and expected return areas | Approved |
| UX-05 | Simple positioning recommendations | Approved |
| UX-06 | Plain-language explanations; progressive disclosure of evidence | Approved |
| UX-07 | No required scientific/technical configuration | Approved |
| UX-08 | Accessibility is a product requirement; **measurable criteria** (e.g., a named WCAG level, contrast, touch-target and non-color-only encoding checks) defined and approved before G4 begins | Approved (D-011); criteria Open |
| UX-09 | Initial scope per D-009: interactive shot selection and expected return prediction for competitive doubles players ~3.5–5.0; optional rating/height/handedness inputs | Approved (D-009); subject to G0 feasibility |

## Non-Functional
| ID | Requirement | Status |
|---|---|---|
| NFR-01 | Core predictions run without paid LLM APIs where practical | Approved |
| NFR-02 | Modular engines with explicit interfaces | Approved |
| NFR-03 | Reproducible results (pinned versions, seeded, recorded provenance) | Approved |
| NFR-04 | Low operating cost; minimal dependencies | Approved |
| NFR-05 | Computational efficiency suitable for mobile-first use (latency/size budgets TBD) | Approved (budgets Open) |
| NFR-06 | Privacy and data handling: before identifiable player data is acquired, define and approve access, consent, storage, retention, deletion and third-party transfer; sensitive data lives in approved storage, not merely `.gitignore` | Approved (D-011) |
| NFR-07 | Statistical calibration: probabilistic outputs evaluated for calibration on reserved data with agreed tolerance | Approved (D-011) |
| NFR-08 | User-facing uncertainty: shown in plain language; recommendations withheld or narrowed when evidence is insufficient (thresholds TBD at G2/G3) | Approved (D-011) |
| NFR-09 | Validation: evaluation data reserved before development-facing profiling; leakage controls across players, matches and rallies; baselines first; predictive accuracy reported separately from evidence of recommendation benefit | Approved (D-012) |
| NFR-10 | Engines conform to the technology-neutral prediction contract (DEVELOPMENT_STANDARDS §5) | Approved (D-010) |

## Data
| ID | Requirement | Status |
|---|---|---|
| DR-01 | Evidence across recreational, competitive amateur and professional levels | Approved |
| DR-02 | No pro-to-amateur generalization without validation | Approved |
| DR-03 | License and commercial-use verification before any dataset/resource use, staged: G0 discovery, G1 acquisition, per-use downstream clearance (AGENTS.md §7) | Approved (requirement); staging Approved (D-002) |
| DR-04 | Documented provenance and profiling for each dataset | Approved |

## Governance
| ID | Requirement | Status |
|---|---|---|
| GOV-01 | Gates G0–G6 with Stephen as final approval authority | Approved (brief) |
| GOV-02 | Independent code review and automated testing | Approved (brief) |
| GOV-03 | Definition of Done (wording in AGENTS.md §14) | Approved (brief) |
| GOV-04 | Shared AI instructions centralized in AGENTS.md | Approved (brief; structure D-001) |
| GOV-05 | Gate start authorization distinct from completion approval; staged resource clearance | Approved (D-002) |
| GOV-06 | Risk-proportional governance and review tiers (AGENTS.md §5) | Approved (D-004) |

## Open Items
Platform targets (native/PWA/cross-platform), offline needs, singles support, scoring-rule variants, accounts/sync, video input, monetization — all **Open**; see PROJECT_STATUS.
