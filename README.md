# CourtIQ

Skill-adaptive pickleball tactical intelligence. CourtIQ helps players choose where to hit, anticipate where the ball comes back, position with a partner, and understand why a strategy fits the matchup — adapting to the skill, physical traits, position and tendencies of all four players.

**Status:** Pre-G0. Foundation documentation is complete and all twelve decisions are approved with no open conditions; G0 start authorization is pending. No application code, data or technology choices exist. Current gate and progress: [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

## Four Questions the App Answers
1. Where should I hit?
2. Where should I expect the ball back?
3. Where should my partner and I move?
4. Why is this strategy appropriate for this matchup?

## Intelligence Engines (planned)
Physics · Human Movement · Shot Behavior · Execution — see [docs/PRODUCT_VISION.md](docs/PRODUCT_VISION.md).

## Documentation Map
| Document | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Authoritative shared AI operating instructions |
| [CLAUDE.md](CLAUDE.md), [ANTIGRAVITY.md](ANTIGRAVITY.md), `.agents/rules/research-role.md` | Role-specific agent notes and pointer (reference AGENTS.md) |
| [docs/PRODUCT_VISION.md](docs/PRODUCT_VISION.md) | Vision, users, UX principles |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | Requirements with approval status |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Approval gates G0–G6 |
| [docs/DEVELOPMENT_STANDARDS.md](docs/DEVELOPMENT_STANDARDS.md) | Engineering and validation standards |
| [docs/DECISION_LOG.md](docs/DECISION_LOG.md) | Decisions and approval state |
| [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) | Current status, risks, open questions |
| [research/](research/) | Resource, dataset and data-gap registries |

## Team
Stephen (product owner, final authority) · Claude Code (engineering) · OpenAI Codex (architecture, review, QA) · Google Antigravity (research) · GitHub (source of truth) · VS Code (IDE).

## Contributing
Read [AGENTS.md](AGENTS.md) first. Governance is risk-proportional: minor changes get lightweight review; standard changes get independent review; high-impact changes (engine logic, data/privacy, dependencies, architecture, governance) also need a DECISION_LOG entry and Stephen's approval before merge (AGENTS.md §5). Stephen remains final approval authority.

## License
Private repository; no outbound license (interim, D-007 approved).
