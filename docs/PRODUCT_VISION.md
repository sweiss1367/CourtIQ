# Product Vision

Status of this document: **Approved requirement** content comes from Stephen's initial project brief; items marked *proposed* are suggestions.

## Vision
CourtIQ is a skill-adaptive pickleball tactical intelligence platform that improves players' decision-making and anticipation through actionable, explainable recommendations on an interactive court.

## Goals
- Determine optimal shot selection and placement.
- Anticipate opponent responses.
- Optimize individual and partner positioning.
- Identify opponent vulnerabilities.
- Develop effective shot sequences and tactics.
- Improve decision-making and anticipation through interactive learning.

## The Four Questions
1. Where should I hit?
2. Where should I expect the ball back?
3. Where should my partner and I move?
4. Why is this strategy appropriate for the current matchup?

## Skill-Adaptive Principle
Predictions adapt to the skill level, physical characteristics, positioning and tendencies of **all four players**. Professional behavior is not assumed representative of amateur behavior. Missing profile data is handled with validated defaults and explicit uncertainty.

Player profile inputs: DUPR or estimated rating, height, dominant hand, court position, playing style, observed tendencies, optional physical/performance traits.

## Intelligence Engines
| Engine | Scope |
|---|---|
| Physics | Trajectory, velocity/deceleration, aerodynamic drag, spin/Magnus, bounce, landing, net contact/clearance, physical out-of-bounds outcomes, physically feasible return trajectories (all from realized launch parameters) |
| Human Movement | Positioning, movement speed/acceleration, reaction time, height/wingspan/reach, handedness, interception feasibility, coverage, recovery, partner coordination |
| Shot Behavior | Amateur vs. pro shot selection, skill-specific tendencies, conditional return probabilities, expected return locations, sequences, opponent adaptation |
| Execution | Realized launch parameters (placement accuracy, consistency, variability, shot quality) and separately defined execution events (error probability) |
| Integrated rally logic (composes all four engines) | Expected rally outcomes from the composed sequence of engine outputs; rule application; rally state updates |

Engine ownership is defined in DEVELOPMENT_STANDARDS §5 (D-010).

Together they should eventually support: forward shot prediction, reverse shot optimization, recommended positioning, and tactical strategy comparison.

## User Experience Principles
- Mobile-first, visually intuitive; interactive court as the primary interface.
- Minimal required inputs; intelligent defaults; no required scientific configuration.
- Clear trajectories and expected return locations; simple positioning recommendations.
- Understandable explanations; progressive disclosure of supporting evidence.

## Technical Principles
- Reuse-first (reuse → adapt → combine → build original only if necessary).
- Core predictions operate independently of paid LLM APIs where practical.
- Reliability, efficiency, maintainability, modularity, low operating cost, reproducibility, data quality, minimal dependencies.
- Avoid premature architectural complexity.
- Public availability of code/data does not imply commercial-use rights.

## Approved G0 Working Scope (D-009, approved 2026-12-06; subject to G0 feasibility)
- Competitive doubles pickleball; initial target skill range approximately 3.5–5.0.
- Primary audience: competitive doubles players in that range.
- Initial use case: skill-adaptive shot selection and expected opponent return prediction, with personalized court positioning recommendations.
- Skill rating, height and handedness are optional player inputs.
- Intuitive court visualization supported by the four backend intelligence engines.
- Technical modeling and scientific parameters stay hidden from the standard user experience.
- Expand to other skill levels and use cases as supporting evidence becomes available.

Broader audiences (recreational players, coaches, pros) remain long-term goals from the brief, not initial scope.

## Non-Goals (*proposed*)
Not a scoring/tournament manager, social network, or equipment marketplace. Real-time in-match video analysis is not assumed for the first release.

## Success Measures
**Not yet defined.** To be proposed at G0 (e.g., prediction accuracy vs. baseline, user comprehension, recommendation usefulness). No targets are established.
