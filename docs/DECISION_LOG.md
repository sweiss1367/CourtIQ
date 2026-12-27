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
| D-007 | Private repo; defer outbound licensing (interim) | Superseded in visibility (owner confirmed public repository, recorded 2026-12-27); outbound licensing unchanged | Maintain original licensing posture | Yes |
| D-008 | Simplified evidence labelling | Approved (2026-12-06) | Approve | Yes |
| D-009 | Initial product scope (G0 working scope) | Approved (2026-12-06) | — (from Stephen's direction; subject to G0) | New |
| D-010 | Technology-neutral prediction contract | Approved (2026-12-06); condition closed 2026-12-06 | — (from review M3) | New |
| D-011 | Privacy, uncertainty and accessibility requirement structure | Approved (2026-12-06) | — (from review M5) | New |
| D-012 | Validation and evaluation-reservation principles | Approved (2026-12-06) | — (from review M4) | New |
| D-013 | Competitive doubles evidence path and fallback | Approved by Stephen (recorded 2026-12-27) | Review | New |
| D-014 | Predictive validation and identifiable-data safeguards | Approved by Stephen (recorded 2026-12-27) | Review | New |
| D-015 | Minimal G1 profiling tooling | Approved by Stephen (recorded 2026-12-27) | Review | New |
| D-016 | Q12 controls for private GitHub Free | Approved by Stephen for the prior private-repository plan (recorded 2026-12-27); replacement proposed in D-017 | Historical; operational evidence incomplete | Yes |
| D-017 | Public repository and GitHub-enforced change control | Proposed (2026-12-27); public visibility confirmed by Stephen | Targeted review and owner approval | New |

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
- Original decision (approved 2026-12-06): private repository, no outbound license (all rights reserved) until Stephen decides.
- Stephen subsequently confirmed the intentional move to public visibility in order to simplify development (recorded 2026-12-27). The private-visibility element is superseded; no outbound license was authorized. See D-017.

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

**Approved by Stephen (recorded 2026-12-27).** Compare partner access, consented capture and reduced evidence-supported output as three separate routes. Require documented rights and costs, rating provenance and representative 3.5–5.0 doubles coverage for the target scope, synchronized and linked fields where the inference requires them, an annotation feasibility plan and an independent holdout. Evaluate the professional point-ending records (DS-007/008), drill kinematics (DS-009) and controlled-landing lead (DS-010) at the level of the fields they document. For reduced output, make the evidenced limitation, retained use cases and withholding of unsupported personalized predictions explicit. Preserve D-009 unless Stephen approves a specific restriction. See [route comparison](../research/G0_FEASIBILITY.md#evidence-routes-for-d-013) and [gap criteria](../research/DATA_GAPS.md#proposed-measurable-closure-criteria).

### D-014 Predictive validation and identifiable-data safeguards

**Approved by Stephen (recorded 2026-12-27).** Define target outputs, subgroup coverage, label agreement, missingness and withholding in advance. Reserve the untouched assessment cohort before development-facing profiling. Fit any probability calibration and select withholding thresholds on separate development groups, then freeze both before evaluation. Require disjoint cohorts for new-player claims and a separate temporal holdout for known-player claims. Evaluate calibration, proper scores and selective coverage against baselines. Use separate evidence for prediction, tactical plausibility and actual benefit. Treat linkable group keys as pseudonymous. Before identifiable acquisition, obtain Stephen's approval of concrete consent and venue rights, roles, storage, retention, deletion and transfers. Resolve numerical validation targets before G3. See [validation and privacy](../research/G0_FEASIBILITY.md#proposed-validation-plan).

### D-015 Minimal G1 profiling tooling

**Approved by Stephen (recorded 2026-12-27).** Consider a pinned Python standard-library runtime for authorized G1 flat CSV, deterministic checks and provenance manifests. Verify the exact distribution, license, patch version and input schema before use. [Q14 in Project Status](PROJECT_STATUS.md#open-questions-owner-resolve-by) records the earlier Git Bash check that did not find Python and assigns runtime verification to G1 start. BMX_L is SAS transport and DS-007 is listed as SPSS .sav. Both formats are outside the CSV proposal. Prefer published aggregates for the current height reference. Review any parser or conversion route as a separate dependency proposal only if an approved source requires it. D-003 continues to govern architecture. See [RES-007](../research/RESOURCE_REGISTRY.md).

### D-016 Q12 controls for private GitHub Free

**Historical status: Approved by Stephen for the prior private GitHub Free plan (approval recorded 2026-12-27).** Stephen accepted the documented residual risks. The required operational checks and recovery evidence were not independently verified. Stephen later confirmed public visibility and the intentional PR #2 merge. D-017 proposes replacing the private-plan-specific procedure with GitHub-enforced controls; this historical approval is not evidence of Q12 closure. D-004, Tier 3 approval and Stephen’s exclusive merge authority continue to apply. The original reviewed procedure follows for historical traceability.

#### C1. Owner approval and independent review

All changes to `main`, including reverts, go through an authorized topic branch and PR. Use the existing `feat/`, `fix/`, `docs/` and `research/` prefixes. D-004 sets the independent reviewer and review depth. For this Codex-authored Tier 3 change, Claude Code reviews the full PR head and records the full SHA, findings and disposition. Only Stephen can approve Tier 3 changes and personally merge.

Stephen’s GitHub login has also been used to post agent work. Claude Code reported admin, maintain and push permissions in its review session. An agent with write access may be able to alter `main`, edit PR evidence, or post an apparent approval as Stephen. A GitHub author name, tool footer or PR comment alone cannot establish who approved the change.

**Proposed approval record.** Stephen personally writes the approval in a paper ledger he controls, or in a file under an owner-only account or offline device outside every agent’s writable or synced storage. For simplicity, one ledger can hold both approval and merge evidence. Include the repository, PR, target branch, full base and reviewed head SHAs, independent reviewer/tool and review URL, scope of Stephen’s explicit approval, UTC date/time and owner record ID. A PR comment may cite that ID for traceability. Stephen checks the original himself. A copy in GitHub or a shared conversation cannot authorize a merge. Record decision approval, risk acceptance and permission to merge as separate entries or explicitly labeled decisions, even when recorded together. Approval of one does not confer the others.

#### C2 and C3. Pre-merge readiness and recovery

**Verified discovery baseline.** GitHub returned `00a8842c30894a7e9e89e743a89ab2764d17e7f2` for `main` on 2026-12-11. This is the expected starting value for the first walkthrough. Recording the SHA in this proposal establishes neither a recovery copy nor owner approval.

After Stephen decides on D-016, he would complete the pre-merge checks below using PR #2 as a read-only walkthrough. Record each result with UTC time in the owner ledger. A pass makes the PR eligible for a **separate merge decision** while Q12 stays open. The first merge supplies the evidence for post-merge confirmation and closure. Neither the walkthrough nor a post-merge ledger entry requires editing the reviewed branch.

| Pre-merge check | Evidence and pass condition |
|---|---|
| Authority and access | Stephen records his decision on D-016 and explicitly accepts the shared-login, direct-write and detection risks. He inspects owner-visible collaborators, apps, tokens/integrations and agent sessions. Each entry includes login or app name, human/agent/app, repository role and effective permissions, credential type and expiry (or none/unknown), access to owner records/recovery storage and last-reviewed date. Record no secrets. Account for every listed write-capable route and restrict access where feasible. Unresolved write access to the owner ledger or recovery copy fails this check. |
| Recovery | Stephen keeps a full local clone or self-contained Git bundle in storage agents cannot write or delete. Keep the last verified `main` separately from the working checkout. From the recovery copy alone, restore into a fresh local directory and confirm `git rev-parse refs/heads/main` returns the full expected base SHA. Record the copy identifier, restored SHA and test date. Retain that known-good copy through post-merge verification. |
| Review and baseline | Verify target `main`, open PR, D-004 review of the full current head, resolved conversations and disposition of every blocking finding. Compare the PR head and live `main` to the ledger via `gh pr view 2 --json baseRefName,headRefOid,state` and `git ls-remote origin refs/heads/main` from the CourtIQ checkout. Require exact full-SHA matches. On head change, obtain independent confirmation of the revised diff and fresh owner approval. On base change, reconcile it against the owner ledger, refresh the recovery copy and review the impact before recording fresh approval for the new pair. |
| Walkthrough | Record the comparison results, reviewer and review URL, intended method, and which optional safeguards are enabled, tested or deferred. Demonstrate that comparing the live head with a deliberately different SHA yields a failed comparison without attempting a merge. A missing required item, stale SHA or unexplained change keeps readiness pending. |

#### C4 and C5. Merge method and post-merge confirmation

Once separately authorized, Stephen rechecks the base and approved head immediately before merging. Use a **standard two-parent merge commit** for every PR to preserve the approved development history. In the GitHub CLI, use `gh pr merge <PR> --merge --match-head-commit <full-approved-head-SHA>`; in the web UI, select **Create a merge commit** and verify the current head. Squash, rebase and automatic merges are outside the proposed procedure. The CLI guard protects only the head. GitHub Free leaves a race if the base moves between the check and merge.

**Immediately after every merge, before another update to `main`, Stephen verifies the following:**

1. Read `gh pr view <PR> --json state,baseRefName,headRefOid,mergeCommit,url`. Require state `MERGED`, base `main`, the approved head, and a merge commit SHA.
2. Fetch the resulting history into a working checkout, leaving the last known-good recovery copy untouched. Compare `git ls-remote origin refs/heads/main` with the PR’s merge commit. Use `git show -s --format=%P <merge-SHA>` to require exactly two parents in order: the recorded pre-merge base first and the approved head second. Record all full SHAs, the method, result, UTC verification time and PR URL alongside the original approval record ID.
3. On a pass, preserve a recoverable copy of the verified result and carry its SHA forward as the next baseline. On a mismatch, freeze merges, preserve the prior recovery copy and both sets of evidence, and have Stephen investigate before recovery or further merges. A reviewed revert is the normal recovery path. Rewriting history requires separate owner authorization.

**Q12 closure test.** After the first authorized merge, Stephen may record Q12 closed only when all pre-merge checks and all post-merge comparisons have passed, the recovery copy for the verified result is demonstrably restorable, and the ledger records his explicit closure decision. Until then, record Q12 as open, including when pre-merge readiness has passed. Recheck the live baseline against the ledger before every merge, when write access changes, before G1 start and before any identifiable-data acquisition. At those latter milestones, recheck the access inventory, restore test and owner-only storage boundaries. Record the date and pass/fail result; investigate drift before relying on the controls.

**Free safeguards and limits.** Prefer read-only or repository-scoped, expiring credentials where available. A repository write credential can bypass this procedure. A local pre-push hook is optional and covers only the checkout where it is installed. Web/API writes and `--no-verify` bypass it. Future, separately authorized advisory CI would use a read-only token and no secrets. PR changes can alter a workflow and a failed or skipped job cannot enforce the merge policy. Detection between comparisons may lag. The owner ledger, recovery copy and independent review are the core controls. Historical first-push protection remains Unknown.

[GitHub branch protection availability](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [GitHub CLI merge options](https://cli.github.com/manual/gh_pr_merge)

### D-017 Public repository and GitHub-enforced change control

**Owner decision recorded 2026-12-27:** Stephen intentionally made CourtIQ public to simplify development, confirmed he intends to keep public visibility and use GitHub Free branch protection, and confirmed the intentional PR #2 merge. Public visibility does not authorize a new outbound license. D-007's license posture is unchanged. Keep credentials, private approval records, identifiable player information, raw research data, restricted assets and held-out evaluation records outside the public repository (AGENTS.md §9). Do not publish third-party materials without clearance.

**Verified facts (2026-12-27):** GitHub reports public visibility and `main` as `protected: true` with `protection.enabled: true`. Required status checks are off. [PR #2](https://github.com/sweiss1367/CourtIQ/pull/2) merged on 2026-12-16; the live `main` SHA is `e87a324593a5b0765f4a271023077071a17ea362`. Its ordered parents are the original base `00a8842c30894a7e9e89e743a89ab2764d17e7f2` and [reviewed head `cef18447cd083b21c6001424f40aace0ccb07f35`](https://github.com/sweiss1367/CourtIQ/pull/2#issuecomment-7630206691). The detailed branch-protection endpoint returned HTTP 403, so the individual rules and administrator enforcement are Unknown. Historical first-push protection and completion of D-016's private-repo recovery walkthrough are also Unknown; no retroactive readiness pass is claimed.

**Proposed decision (Tier 3, targeted independent review and Stephen approval required):** replace D-016's private-repository-specific readiness procedure with enforced branch protection plus the existing D-004/AGENTS.md process. Preserve PR-only changes to `main`, independent review of the exact head, owner approval for Tier 3 changes and owner-only merge authority. Retain standard merge commits, inspect live base/head before merge and check the resulting two-parent commit afterwards. Keep owner approval evidence private. Prefer least-privilege credentials; write-capable agents or administrators may retain bypass or settings-change capability, so review and owner authority still matter. Keep a recoverable known-good copy as routine owner practice, without a separate private-plan walkthrough for every PR.

**Q12 closure:** Stephen or an authorized reviewer verifies the effective `main` rule requires PRs, requires resolved review conversations, disallows force pushes and deletion, and prevents routine administrative bypass. Mandatory GitHub review counts remain deferred while reviewer identities are shared; D-004 remains mandatory independent of GitHub's approval counter. Required CI checks remain deferred until trusted checks exist. Record the actual settings, verification date and Stephen's closure decision; recheck if settings, visibility or write access change. Do not close Q12 based on the protected flag alone. The new procedure supersedes D-016 once Stephen approves D-017; no paid plan, new credential, dependency, external data acquisition or gate advancement is proposed.
