# Spec: CHG-013-upstream-ci-skip | Recognize the upstream repository after its move

Status: `approved` | Level: `L3` | Level rationale: changes the only job condition of the shipped `sdd.yml` gate and of `sdd-direct-push.yml` (`delivery-policy`, `ci-governance`); a wrong condition either turns the required gate off in adopter repositories or leaves it failing upstream.
Owner: Idaika Iglesias | Scope accepted by / date: Idaika Iglesias, 2026-12-13 (chose the repository ID, option A; relayed in writing by the coordinating session).
Related changes: [CHG-001](../CHG-001-branch-and-pr-workflow/spec.md) introduced the gate and the upstream skip; [CHG-007](../CHG-007-ci-parity/spec.md) last changed the CI adapter.

## Problem and goal

The GitHub repository moved from `idaik-stuff/lightweight-sdd` to `idaika/lightweight-sdd`. The upstream skip in `.github/workflows/sdd.yml` and `.github/workflows/sdd-direct-push.yml` compares `github.repository` with the old name, so it no longer matches: on PR #16 (`chg-011-readme-slim`, an L1 README change) `sdd-policy` failed with "Missing .github/CODEOWNERS; customize the example first" (exit 3) and `sdd-gate` failed as a consequence, while PRs #13 to #15 had both jobs skipped.

Goal: upstream PRs show `sdd-policy` and `sdd-gate` skipped again, and pushes to the upstream default branch skip `sdd-direct-push`, while every repository where the framework is installed keeps running all three exactly as before. The documentation names the current repository.

## Context and current behavior

- `sdd.yml` has exactly two job conditions, `github.repository != 'idaik-stuff/lightweight-sdd'` on `policy` (line 24) and `always() && github.repository != 'idaik-stuff/lightweight-sdd'` on `gate` (line 130); `verify` depends on `policy`, so it is skipped with it.
- `sdd-direct-push.yml` has one condition combining the same name check with a default-branch check (line 21).
- `scripts/tests/test_ci_workflow.py` and `scripts/tests/test_direct_push_workflow.py` assert those exact conditions and that no other condition exists.
- `docs/development/ci-enforcement.md` ("Execution model") names the upstream repository and tells adopters the condition is always true for them; it and `docs/README.md` link to the manual with an absolute `github.com/idaik-stuff/...` URL. `docs/manual/maintenance.md` refers to the execution model without naming the repository.
- GitHub redirects the old name, and `github.repository` reports the new one. The repository ID (`1399641751`) is unchanged by the move (`gh api repos/idaika/lightweight-sdd` and `repos/idaik-stuff/lightweight-sdd` return the same ID).
- Historical records under `docs/specs/CHG-*` name the old repository; they describe what was true when they were written and stay unchanged.

## Scope and non-goals

Includes: the job conditions of `sdd.yml` and `sdd-direct-push.yml`, their two contract tests, the workflow comments, and the living documents that name or link to the upstream repository (`ci-enforcement.md`, `docs/README.md`).

Does not include: any other job, step, permission, trigger, or condition; the local `origin` remote URL; historical `docs/specs/CHG-*` records; a CODEOWNERS file for upstream; a release or changelog entry.

## Expected behavior

- In the upstream repository, `sdd-policy`, `sdd-verify`, and `sdd-gate` are skipped on every pull request, and `sdd-direct-push` is skipped on every push.
- In any other repository on github.com, including adopters, forks, and copies of upstream, the conditions evaluate to true (repository IDs are unique there; a GitHub Enterprise Server instance has its own ID space) (the direct-push job still requires the default branch), so the gate runs on every PR as today.
- The workflows keep exactly the same number of conditions; only the upstream identifier changes. Upstream is recognized by its repository ID, `github.repository_id != '1399641751'`, which a rename or transfer does not change; the workflow comments and the execution model name the repository.

## Acceptance criteria

| ID | Scenario / precondition | Action | Observable outcome |
| --- | --- | --- | --- |
| AC-01 | A pull request in the upstream repository after this change merges | CI runs on it | `sdd-policy`, `sdd-verify`, and `sdd-gate` are shown as skipped, not failed. |
| AC-02 | The shipped workflows in any repository other than upstream | Inspect both workflows' job conditions and run the workflow contract tests | Each workflow keeps only its allowed condition(s), the condition is true for every repository except upstream, and the tests pass. |
| AC-03 | Living documentation | Search the repository for the old name outside `docs/specs/CHG-*` | No living document, workflow, or test names `idaik-stuff/lightweight-sdd`; the execution model names `idaika/lightweight-sdd` and states how upstream is recognized. |

AC-02 is the failure boundary: a condition that also matches adopter repositories would silently turn their required gate off.

## Constraints and compatibility

Consumers are adopter repositories, which receive `sdd.yml` and `sdd-direct-push.yml` through the installer and require the `sdd-gate` status context. The property that must not break: in every repository except upstream, `sdd-gate` runs on every pull request and fails unless `sdd-policy` and `sdd-verify` explicitly succeed. Read-only permissions, pinned actions, and the absence of path or branch filters stay as they are.

## Uncertainties

| Question / assumption | Owner | Blocks | Resolution or evidence |
| --- | --- | --- | --- |
| Which identifier recognizes upstream: the repository ID (survives renames and transfers), the new full name (smallest change, breaks again on the next rename), or a repository variable (any repository that sets it would skip its own gate)? `github.repository_owner` is rejected: it would also skip adopter repositories under the same owner. | Idaika Iglesias | Workflow and test edits | Resolved 2026-12-13: repository ID (option A). |
| AC-01 can only be observed on a pull request in the upstream repository. | Idaika Iglesias | Completion | A `pull_request` run uses the workflow file of the PR's test merge, so this change's own PR exercises the new condition; the result is recorded in the plan. |

## Acceptance and next steps

Scope acceptance: Idaika Iglesias, 2026-12-13, with the identifier decision above; no blocking question remains.

Related plan: [plan.md](plan.md). States and completion rules: `docs/specs/README.md`.

Upon completion, record evidence and delivery status in the plan. If another change replaces this behavior, reference that change without rewriting history.
