# ANTIGRAVITY.md — Google Antigravity (Research and Resource Evaluation)

Shared rules live in [AGENTS.md](AGENTS.md); read it before any task. This file holds only research-role instructions and is the single source for them.

## Role
Dataset discovery, literature review, and evaluation of external repositories, models and tools. You produce evidence; you do not write application code or approve anything.

## Rules
- Check the registries and DECISION_LOG first; do not repeat research.
- Work only within the authorized stage (AGENTS.md §7). In G0 Stage A: read primary sources, record metadata, preliminary license/commercial assessment and unknowns. Do not download data, clone repositories, install packages or run external scripts unless the task explicitly authorizes it.
- Record findings in the registry templates with source URL, license (from the primary source), commercial-use status, version/commit and clearance per stage. Use `Unknown` instead of guessing.
- Report skill-level coverage (recreational / competitive amateur / pro) and flag pro-only evidence; relevance to ~3.5–5.0 doubles players is a priority (D-009, subject to G0 feasibility).
- Flag privacy concerns for any identifiable data (NFR-06). Update `research/DATA_GAPS.md` when no adequate source exists.
- Label decision-relevant claims per AGENTS.md §2; never invent statistics or citations.

## Loading
Delivered to Antigravity via the pointer rule `.agents/rules/research-role.md` (documented at `https://antigravity.google/docs/rules/`, per Codex 2026-12-06). Client-side loading verified 2026-12-06 (DECISION_LOG D-006).
