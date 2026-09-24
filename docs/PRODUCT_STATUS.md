# Product Status

This document tracks how the current codebase aligns with the claims in [PRD_V2.md](/Users/cf1/Github/pipeline/docs/PRD_V2.md).

It is the audit layer for the product.

Use it to answer:

- what is already true in the codebase
- what is partially true
- what is still missing
- where the product is drifting from the PRD

This file should be updated whenever major product capabilities change.

---

## Status Labels

- `Implemented`: present in the product in a meaningful way
- `Partial`: present, but incomplete, inconsistent, or not yet product-grade
- `Missing`: not meaningfully implemented
- `Deferred`: intentionally excluded from current scope

---

## Capability Status

| Capability | Status | Notes |
| --- | --- | --- |
| Project creation and publishing | Implemented | Projects can be created, edited, and publicly viewed |
| Public project detail page | Implemented | Project pages exist and already combine overview, GitHub, and DPG status |
| DPG status visible on projects | Implemented | DPG status is already surfaced in the product |
| Evaluator v3.1 report presentation | Missing | Required before publishing the new assessments; see the reporting follow-up below |
| GitHub as project source of truth | Partial | GitHub is important in the product, but not yet consistently treated as the dominant progress signal everywhere |
| Manual evaluation trigger from UI | Missing | Core requirement not yet productized |
| Evaluation trigger on merged PR | Partial | Webhook flow exists, but current evaluator/report workflow is not yet fully aligned with the desired product path |
| Full markdown report storage | Missing | Target behavior is agreed, but not yet implemented as a first-class product capability |
| Parsed evaluation data storage | Partial | Structured DPG data exists, but it is not yet clearly modeled around the external evaluator report flow |
| Latest report visible on project page | Missing | Readiness state exists, but full evaluator report visibility is not yet in product |
| Product Hunt-style explore experience | Partial | Explore exists, but still feels closer to a project catalog than a launch/feed experience |
| Comment counts visible in explore | Missing | Desired behavior for redesigned explore |
| Project-page comments and feedback loop | Partial | Some update/comment primitives exist, but not yet the canonical product feedback loop |
| GitHub-centered contribution flow | Partial | Issues and contribution pathways exist, but should be tightened around readiness work |
| Funding signal without payments | Partial | Funding fields still exist in the model, but the product direction needs clearer non-payment semantics |
| Sponsor/institution workflows | Deferred | Explicitly moved out of current scope |
| Gamification systems | Deferred | Explicitly moved out of current scope |

---

## Required follow-up: evaluator v3.1 reporting

Recorded 2026-09-24. The evaluator changes are on [codex/reliable-evaluation-workflow](https://github.com/christex-foundation/dpg-evaluator/tree/codex/reliable-evaluation-workflow), through commit `1b04238`. Eight published projects have fresh local assessments. Supabase still holds the previous v2 reports: the current binary presentation cannot represent the new evidence states accurately. TRUSTSPAN also requires repository access before reassessment.

- [ ] Display `pass` as **Meets requirements**, `fail` as **Needs attention**, `needs_evidence` as **Needs evidence**, `not_applicable` as **Not applicable**, and `not_assessed` as **Not yet assessed**. Never turn a null score into a failed criterion.
- [ ] Keep official DPG outcomes (`dpgDecision`, `dpgSummary`) separate from the additional accelerator SDG requirement (`1.a`, `acceleratorSummary`). Update cards, totals, progress bars and discovery/ranking calculations consistently; a count of passing criteria is not official recognition.
- [ ] Display each criterion's actual `recommendation` rather than generic next steps. Lead with readable findings; make requirement-level decisions and supporting evidence expandable.
- [ ] Render Criterion 1's `sdgEvidenceRequest`: matched or candidate goal, target, indicator and official definition link; specific missing evidence; sufficient submission examples; proposed measurement approach and limitations. Distinguish portal-selected tags from supported or suggested matches, and flag mismatches without silently changing tags.
- [ ] Preserve source commit, rubric/evaluator version, assessment date and separate editorial revision date. Continue displaying legacy v2 reports while supporting v3.1.
- [ ] Verify mixed pass/fail/evidence/N/A outcomes, incomplete assessments, legacy reports and SDG requests before deploying the portal changes. Check that suggested measures are not presented as project-supplied evidence.
- [ ] Once the deployed portal supports this format, coordinate the evaluator's publication validation and skill guidance update, then publish the eight retained assessments to Supabase and verify both database readback and rendered pages. Keep incomplete work distinct from completed reviews that need project evidence; retain previous reports for rollback.

This is an implementation follow-up, not a record of completed portal changes or publication. The detailed local batch is retained in the sibling evaluator repository under `evaluations/rerun-v3.1-2026-09-24/`; those artifacts are intentionally not in Git.

---

## Update Rules

When updating this file:

1. Update status labels when implementation meaningfully changes.
2. Prefer changing notes over adding prose unless the product direction changed.
3. Keep this file aligned with the PRD, not with legacy feature ideas.
4. If a feature is intentionally removed from scope, mark it `Deferred` rather than leaving it ambiguous.
