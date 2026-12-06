# Development Standards

Agent operating rules are in [AGENTS.md](../AGENTS.md) (authoritative). This file holds engineering standards. Technology-specific standards are deferred (D-003). Approved via D-003, D-010 (§5 prediction contract; condition closed 2026-12-06) and D-012 (validation).

## 1. Repository Layout (proposed)
`docs/` governance and design · `research/` registries · code, test and data directories created only when approved at G1/G2.

## 2. Branching and Commits
Branches `feat/ fix/ docs/ research/`. One logical change per commit; imperative subject ≤72 chars; cite DECISION_LOG IDs where relevant. Commit/push/merge only when the task allows; review depth per AGENTS.md §5.

## 3. Pull Requests
Include: gate and task, summary, test evidence (actual output), limitations/open questions, license/dependency impact, next owner (AGENTS.md §13). Checklist: criteria met · tests run · docs updated · no secrets/data/weights · licenses checked · review requested. Tier 1 changes may use a one-line description.

## 4. Code Quality (technology-neutral)
Modular engines with explicit typed interfaces, SI units, one documented coordinate system; deterministic by default with recorded seeds; config separate from logic; named, sourced constants; no speculative abstraction.

## 5. Prediction Contract (technology-neutral) — D-010

Defines how the four engines interoperate. It specifies responsibilities and data meaning, not implementation or technology.

**Three distinct questions — never conflated:**
1. *Feasible?* (Human Movement for interception; Physics for ball flight) — can the player reach it, and can the ball do this?
2. *Likely chosen?* (Shot Behavior) — what would this player intend to do?
3. *Realized?* (Execution then Physics) — what launch is actually produced, and what physical outcome follows?

### 5.1 Shared Rally State
A single state object passed between engines, containing: rule context (doubles/singles, serve/return rules, kitchen/non-volley zone rules, scoring variant); court coordinate system and units (single origin and axes, SI units, defined once); time representation (continuous time in seconds from a defined event, with discrete decision/contact events); ball state (position, velocity, spin, timestamp, last contact); four players' state (position, velocity, facing, handedness, anthropometrics, skill profile with uncertainty, tendencies); rally history (shot sequence); the shot-in-play identity and provenance of each quantity (measured, defaulted, estimated).

### 5.2 Engine Responsibilities (exclusive ownership)
| Component | Input | Output | Exclusively owns | Must not |
|---|---|---|---|---|
| Human Movement | Player states, ball trajectory, time available | Interception opportunities (where, when, quality), coverage, partner coordination | Player **movement speed, acceleration, reaction time, reach, interception feasibility and recovery** | Choose shots; model execution error; compute ball flight (incl. drag and Magnus) |
| Shot Behavior | Rally state, incoming-ball characteristics, **available interception opportunities**, skill, handedness, tendencies | Distribution over **intended** shots (type, target, speed class), conditional on those opportunities | Intent / shot selection | Assess feasibility or reach; add execution noise; model physics |
| Execution | Intended shot + player skill/state/pressure | **Realized launch parameters** (speed, spin, angles, contact point) and **separately defined execution events** (e.g., mishit, framing, unforced error as defined events) | Deviation between intent and realized launch; execution-event probabilities | Re-select intent; decide net/bounce/landing/out outcomes |
| Physics | Realized launch parameters + ball state | Time-indexed trajectory (position, speed, spin), bounce, landing, net contact/clearance, **physical out-of-bounds outcomes**, arrival times at candidate regions | Ball flight and all physical outcomes of a realized launch, including **aerodynamic drag and the Magnus effect** and their effects on trajectory, velocity and spin-dependent flight | Model intent, player capability (movement, reaction, reach) or execution deviation |
| Integrated rally logic | Outputs of all four engines + rule context | **Expected rally outcomes** from the composed sequence (point end, fault, continuation) and next rally state | Rule application; composition of all four engines' outputs into expected rally outcomes | Re-model any effect owned above |

### 5.3 Anti-Duplication and Double-Counting Rules
- Each effect has one owner (table above). Document the owner for every parameter.
- **Execution errors and physical outcomes are counted once:** Execution defines events and launch deviations; whether a realized launch hits the net, lands out or bounces short is determined only by Physics from those realized parameters. Execution must not also assign a "net/out" probability for the same cause.
- **Observed labels are decomposed before use:** a recorded "error" must be attributed to an execution event or to a physical outcome of a realized launch — not both. Where attribution is unsupported, record it as unknown.
- Observed return distributions are evidence for calibrating the **integrated** prediction (GAP-002), not direct inputs to a single engine.
- Player movement speed, acceleration, reaction time, reach, interception feasibility and recovery are modelled only in Human Movement (not in Physics, Behavior or Execution).
- Aerodynamic drag, the Magnus effect, and their effects on trajectory, velocity and spin-dependent flight are modelled only in Physics (not in Movement, Behavior or Execution).
- Validate the composition, not only the parts.

### 5.4 Iteration and Termination
Sequence per shot: Shot Execution (realized launch) → Physics (trajectory, bounce, landing, net, out) → Integrated rally logic (fault/out/winner checks) → Human Movement (interception opportunities) → **if no interception opportunity exists, rally logic terminates the rally or updates the state (e.g., second bounce, winner, fault) and Shot Behavior is not invoked** → otherwise Shot Behavior (intent conditional on available opportunities) → Execution → next shot. Stop at an outcome event or horizon limit. Outputs at each step are distributions; sampling versus analytic propagation is a later technology choice.

### 5.5 Uncertainty Propagation
- Every input and output carries uncertainty (distribution or interval + provenance). Dependencies are preserved across engines: shared latent quantities (player skill, fatigue, ball state, realized launch) are carried in the state and sampled or propagated jointly, never re-drawn independently per engine.
- Uncertainty from missing profile data (defaults) enters at the state and propagates through all engines.
- Propagation method must preserve dependence (same player/shot uncertainty not treated as independent per step).
- Output reports calibrated predictive uncertainty (NFR-07); user-facing summaries derive from it (NFR-08); insufficient evidence ⇒ narrow or withhold the recommendation.

### 5.6 Supported Uses
Expected return location prediction (forward); positioning recommendations (Movement + Behavior over expected returns); shot comparison (compare expected outcome distributions under candidate intents); eventual reverse shot optimization (search over candidate shots with the forward model). Reverse optimization must respect §6 (recommendation benefit is not established by predictive accuracy).

## 6. Scientific and Statistical Validation
- **Documentation:** equations, assumptions, valid ranges, units, parameter sources, uncertainty, metrics, and limitations recorded per model. Concise reusable validation records.
- **Evaluation reservation:** reserve evaluation data **before** model development and before development-facing profiling (G1). Hold it with restricted access; use only at G3 and for pre-registered checkpoints.
- **Leakage control:** split by group — never random by shot. Group by player (recurring players), match/session, and rally sequence as appropriate; check for duplicates, shared partners/opponents, and temporal leakage. Document the grouping chosen and its limits.
- **Baselines first:** implement simple baselines (e.g., frequency/lookup, physics-only, nearest-skill-band averages) before complex models; complexity must beat baselines on reserved data.
- **Metrics:** specify before testing: accuracy and proper scoring rules for probabilistic outputs, spatial error for locations, calibration, per-skill-band results. State confidence intervals and sample sizes.
- **Predictive accuracy ≠ recommendation benefit.** A model predicting returns well does not show a recommended shot wins more points. Claims about strategy improvement require separate evidence (e.g., controlled or quasi-experimental comparison, expert review, or user outcome studies).
- **Causal caution:** do not infer outcomes of unplayed shots from observational data alone; selection bias is expected (players choose shots by situation). Use causal methods with stated assumptions, physics/execution modelling, or experiments, and label results as estimates.
- **Skill coverage:** report results by skill band; pro-derived behavior is not assumed valid for 3.5–5.0 players.
- **Independent verification:** a second agent cross-checks derivations or re-runs validation.

## 7. Testing
Unit tests for logic; property/invariant tests for numerical code; analytic and reference-data comparisons with stated tolerances for physics; frozen-fixture regression tests for models; integration tests across the §5 contract; UI tests at G4. Record actual results; never assert untested results.

## 8. Reproducibility
Pinned dependencies, lockfiles, recorded versions, seeds, data checksums and parameters per run; scripted pipelines; results tied to the producing commit.

## 9. Dependencies and External Code
Per AGENTS.md §8. Record license, version/commit and purpose in RESOURCE_REGISTRY; prefer permissive licenses; flag copyleft/non-commercial/unknown. Review external code for network calls, telemetry and install hooks.

## 10. Security and Privacy
Per AGENTS.md §9 and NFR-06. Secrets via environment or secret manager. Identifiable player data only under approved access, consent, storage, retention, deletion and transfer rules, in approved storage. No personal data in logs. Dependency scanning once tooling exists.

## 11. Documentation
Update docs in the same change as code. PROJECT_STATUS stays current. Prefer concise tables and links over duplication.

## 12. Performance and Cost
Set latency, memory and size budgets at G2; measure, do not guess; log experiment cost.

## 13. Change Management
Tier 3 changes: Proposed in DECISION_LOG → independent review → Stephen decision → implementation → docs. Superseded decisions are marked, not deleted.
