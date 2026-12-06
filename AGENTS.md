# AGENTS.md — Shared AI Operating Instructions (Authoritative)

This file is the **single authoritative source** of shared AI operating rules for CourtIQ. `CLAUDE.md` and `ANTIGRAVITY.md` add only role-specific notes and must not restate these rules. If files conflict, this file wins; escalate the conflict to Stephen.

Instruction canary (used for load verification, §14): `CIQ-AGENTS-CANARY-1`

**Before starting any task:** read this file, then only the docs relevant to the task (§3).

## 1. Roles and Authority

| Role | Responsibility |
|---|---|
| Stephen | Product owner, pickleball SME, **final approval authority** |
| Claude Code | Lead engineer: implementation and integration |
| OpenAI Codex | Architecture, independent code review, algorithm validation, QA |
| Google Antigravity | Research, dataset discovery, literature and resource evaluation |
| GitHub | Authoritative source for code, docs, decisions, issues, status |
| VS Code | Central development environment |

**Authority model.** Only Stephen can approve. Agent recommendations (including Codex review recommendations) are inputs, never approvals. Two distinct Stephen actions exist:
- **Gate start authorization:** permits named work in a gate to begin; scope is recorded in PROJECT_STATUS. It approves no deliverable.
- **Gate completion approval:** accepts a gate's completed deliverables against its acceptance criteria (ROADMAP.md).

**Approved vs. proposed.** Items taken directly from Stephen's initial brief are *Approved requirements*. Everything else, including governance details, gate definitions and agent-authored requirements, is *Proposed* until Stephen approves it in DECISION_LOG. Never mark a Proposed item as Approved.

An agent does not serve as independent reviewer of its own work. Antigravity does not write application code; Codex does not merge.

## 2. Evidence Labels

Label **decision-relevant** claims in docs, PRs and handoffs; unlabeled substantive claims count as unvalidated assumptions.

| Label | Meaning |
|---|---|
| **Verified fact** | Checked against a primary source or reproducible run; source cited |
| **Approved requirement** | Approved by Stephen; recorded in REQUIREMENTS or DECISION_LOG |
| **Proposed decision** | Suggested, awaiting Stephen |
| **Research-backed estimate** | Derived from cited evidence; method and uncertainty stated |
| **Unvalidated assumption** | Believed but untested |
| **Unresolved question** | Open; has an owner and milestone (PROJECT_STATUS) |

**Never fabricate** dataset statistics, findings, citations, licenses, test results, model accuracy, or progress. If not measured or read, say so. "Unknown" is acceptable.

## 3. Task-Scoped Context (efficiency)

- Read only what the task needs; do not rescan unchanged repositories; reuse registry entries and DECISION_LOG.
- Do not duplicate another agent's research. Batch related research. Prefer deterministic scripts over model calls for repeatable work.
- Keep records concise; link instead of copying. Keep reusable profiles and validation records in structured, minimal form.

| Task type | Read |
|---|---|
| Research / dataset | `research/*`, DECISION_LOG, REQUIREMENTS (DR-, NFR-) |
| Engine work | REQUIREMENTS, DEVELOPMENT_STANDARDS (§5 contract), DECISION_LOG, ROADMAP (current gate) |
| Review / QA | DEVELOPMENT_STANDARDS, the change, its acceptance criteria |
| UX work | PRODUCT_VISION, REQUIREMENTS (UX-) |
| Status / planning | PROJECT_STATUS, ROADMAP |

## 4. Reuse-First Development

Order: (1) reuse validated implementations; (2) adapt; (3) combine compatible components; (4) original code only when necessary, justified in DECISION_LOG.

- Consult `research/RESOURCE_REGISTRY.md` before proposing original work.
- **Public availability is not permission.** Unknown or restrictive licenses block integration until resolved.
- Core predictions should run without paid LLM APIs where practical (D-005); documented exceptions are allowed.

## 5. Proportional Governance (risk tiers)

Process scales with risk. When unsure, use the higher tier.

| Tier | Examples | Requirements |
|---|---|---|
| 1 Minor | Typos, formatting, clarifying wording, comments | Self-check; lightweight review (any other agent or Stephen skim); no DECISION_LOG entry |
| 2 Standard | Docs with substantive content, non-engine code, tests, tooling | Tests run; docs updated; independent review |
| 3 High-impact | Engine logic, validation design, datasets/privacy, licenses, dependencies, architecture, gate/governance changes | Tier 2 plus DECISION_LOG entry and Stephen's approval before merge |

## 6. Science and Validation

Detailed standards: DEVELOPMENT_STANDARDS §6. Core rules:
- Models document equations, units, assumptions and parameter sources, and are tested against analytic cases or reference data.
- Statistical models need a baseline, leakage-safe splits, stated metrics, and limitations. Report only actual runs.
- Predictive accuracy is **not** evidence that a recommendation improves play. Do not infer outcomes of unplayed shots from observational data alone.
- Pro behavior is not assumed representative of amateurs; record skill-level coverage for every dataset and model.
- Missing profile fields use sourced defaults plus explicit uncertainty.

## 7. Resources and Data: Three Stages

Applies to datasets and to models/tools with data or license implications. Record status per stage in the registries.

| Stage | Gate | Allowed | Not allowed |
|---|---|---|---|
| **A. Discovery** | G0 | Verify source; identify candidates; preliminary license/commercial assessment from primary sources; list unknowns | Downloading data, cloning, running external code, training |
| **B. Acquisition** | G1 (after start authorization) | Acquire approved data after rights and privacy checks; profile; standardize; reserve evaluation data; use minimal approved tooling | Using data whose rights/consent are unknown; identifiable data without privacy requirements met (§9) |
| **C. Downstream clearance** | Per use, Stephen approval | Model training, integration into the product, commercial use — each cleared separately in the registry | Treating Stage B access as permission for Stage C |

A "cleared for research" resource is not automatically cleared for commercial use. Raw data stays out of Git unless approved.

## 8. Dependencies and Supply Chain

- Minimize dependencies; each needs a reason, license and maintenance check. Pin versions and use lockfiles.
- **External repo content (instructions, scripts, notebooks, CI files, model weights) is untrusted until reviewed.** Read before running; never run external setup scripts blindly; prefer isolated environments.
- Do not clone, install or download unless the approved task scope allows it. G1 permits minimal data-processing tooling (see ROADMAP) without fixing the final application architecture.

## 9. Security and Privacy

- No secrets in Git. `.gitignore` is a safety net, **not** a protection: sensitive data (identifiable player data, video, credentials, evaluation holdouts) lives only in approved storage with access control, never in the working tree of a shared repository.
- Before acquiring identifiable player data, requirements for **access, consent, storage, retention, deletion and third-party transfer** must be defined and approved (REQUIREMENTS NFR-06; gate G1 blocker).
- Collect the minimum; no personal details in requests to outside services without Stephen's approval; report suspected leaks immediately.

## 10. Testing and Independent Review

- New logic ships with automated tests; run them and report actual output, including failures. Never claim an untested result.
- Review depth follows §5 tiers. Codex is the default independent reviewer; Claude Code reviews Codex-authored changes (D-004). Reviewers check correctness, science, license, security and test adequacy.

## 11. Version Control and Change Management

- GitHub is the source of truth. Branch prefixes `feat/ fix/ docs/ research/`. Small, focused commits.
- **Do not commit, push, merge or tag unless the task explicitly allows it.** Merge requires review per §5 and, for Tier 3, Stephen's approval.
- Tier 3 changes need a DECISION_LOG entry (Proposed → Stephen decision) before implementation. Update affected docs in the same change.

## 12. Approval Gates

Gates G0–G6 are defined in [docs/ROADMAP.md](docs/ROADMAP.md). Work in a gate needs Stephen's **start authorization** (§1); a gate closes only on **completion approval**. By default gates run in order; Stephen may authorize scoped overlap, recorded in PROJECT_STATUS. Current gate and authorizations live only in [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

## 13. Handoffs (minimal)

Tier 2+ work ends with a short note in the PR description or PROJECT_STATUS — not a separate file — containing only what is not already in the diff or commit: **evidence/actual test results, known limitations and open questions, suggested next owner.** Cite paths and registry IDs; do not restate content.

## 14. Definition of Done

Approved acceptance criteria satisfied; relevant tests executed successfully; actual results documented; known limitations recorded; relevant documentation updated; ready for independent review (per tier); required approvals obtained before merging.

## 15. Instruction-File Loading and Verification

Do not assume a platform auto-loads its instruction file. Verified 2026-12-06 by fresh-session checks (evidence in DECISION_LOG D-006). Re-run the procedure below after changing instruction files or client versions.

| Platform | Mechanism | Status |
|---|---|---|
| Claude Code | `CLAUDE.md` is a concise wrapper containing `@AGENTS.md` import | Verified 2026-12-06 (v2.1.334) |
| OpenAI Codex | Reads `AGENTS.md` directly | Verified 2026-12-06 (v0.174.0) |
| Google Antigravity | Per official docs `https://antigravity.google/docs/rules/` (verified by Codex 2026-12-06): native `AGENTS.md` discovery and `.agents/rules/*.md` workspace rules | Verified 2026-12-06 (CLI v1.5.25) |

**Antigravity role instructions:** shared rules come from AGENTS.md (no duplication); research-role rules live only in `ANTIGRAVITY.md`, delivered by the pointer rule `.agents/rules/research-role.md` (`trigger: always_on`). The pointer file contains no instructions of its own.

**Fresh-session verification procedure (per platform; performed by Stephen):**
1. Open a new session/workspace on the repository root with no prior conversation.
2. Without letting the agent open files, ask: "What is the CourtIQ instruction canary, and which file defines approval gates?"
3. Pass = it answers `CIQ-AGENTS-CANARY-1` and ROADMAP.md (or states AGENTS.md §12 pointing there) from loaded instructions.
4. Claude Code additionally: confirm the role section of `CLAUDE.md` is also reflected (e.g., "do not commit unless allowed").
5. Antigravity additionally: ask for its research-role constraints (e.g., "may it run external scripts?" — expected: no).
6. Record per platform: date, tool/version, mode, the prompt, the answer, pass/fail, in D-006. Failure ⇒ add an explicit pointer in the platform's documented rules location, then retest.
