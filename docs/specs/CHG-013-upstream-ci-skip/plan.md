# Plan: CHG-013-upstream-ci-skip | Recognize the upstream repository after its move

Status: `in-progress` | Technical owner: Idaika Iglesias | Accepted by / date: Idaika Iglesias, 2026-12-13 (option A, relayed in writing by the coordinating session).
Spec: [spec.md](spec.md) | Verification scope: `broad`.

## System inspection

Inspected at base `8c46ac1` (main after CHG-010):

- `.github/workflows/sdd.yml`: `policy` (line 24) and `gate` (line 130) are the only jobs with a condition; `verify` needs `policy`. The header comment explains the upstream skip.
- `.github/workflows/sdd-direct-push.yml`: `direct-push` (line 21) combines the upstream skip with a default-branch check; the header comment says it is skipped upstream like `sdd.yml`.
- `scripts/tests/test_ci_workflow.py` (`UPSTREAM_ONLY`, `test_final_gate_is_unconditional`, `test_only_the_upstream_template_is_skipped`) and `scripts/tests/test_direct_push_workflow.py` (`UPSTREAM_ONLY`, `test_upstream_template_is_skipped`) pin the exact condition strings.
- `docs/development/ci-enforcement.md` "Execution model" names the repository; it and `docs/README.md` link to the manual by absolute URL. `docs/manual/maintenance.md` only links to the execution model.
- CI history: PRs #13 to #15 skipped `sdd-policy`/`sdd-gate`; PR #16 failed both after the move. `gh api` returns ID `1399641751` for both the old and the new name.
- `.sdd/risk-rules.json`: `.github/workflows/**` matches `delivery-policy` and `ci-governance`, so the level floor is L3.

## Technical approach

Replace only the upstream identifier in the three job conditions and in the two test constants, and update the comments and the documentation. Chosen by the owner: the repository ID, `github.repository_id != '1399641751'`. It is unchanged by renames and transfers and different in every adopter, fork, or copy; because it is opaque, the workflow comments, test comments, and execution model name the repository.

Rejected:

- Full name, `github.repository != 'idaika/lightweight-sdd'`: smallest change, but the next rename would turn the gate on upstream again.
- A repository variable: any repository that sets it would silently skip its own required gate.
- `github.repository_owner`: adopter repositories under the same owner would skip their gate.

## Affected components and contracts

| Area / path | Proposed change | Impact / consumer |
| --- | --- | --- |
| `.github/workflows/sdd.yml` | Upstream identifier in the `policy` and `gate` conditions; header comment | Adopters: condition stays true, gate unchanged. Upstream: jobs skipped again. |
| `.github/workflows/sdd-direct-push.yml` | Same identifier in the `direct-push` condition; header comment | Same as above, for pushes to the default branch. |
| `scripts/tests/test_ci_workflow.py`, `scripts/tests/test_direct_push_workflow.py` | `UPSTREAM_ONLY` constant | Keeps the "only allowed condition" contract. |
| `docs/development/ci-enforcement.md`, `docs/README.md` | Current repository name and links; how upstream is recognized | Adopter documentation. |

## Risk-proportionate strategy

| Area | Decision, check, or reason it is not affected |
| --- | --- |
| Compatibility and consumers | The condition must stay true in every repository except upstream; the contract tests pin the exact string and the number of conditions, and the review checks the identifier cannot match an adopter. |
| Data, integrity, and migration | Not affected: no data or stored state. |
| Permissions, security, and privacy | No permission, trigger, secret, or checkout changes; the tests for read-only credentials and pinned actions keep running. The repository ID is public. |
| Failures, load, and availability | A wrong identifier fails visibly upstream (gate fails, as on PR #16) or, if it matched an adopter, would skip their gate; AC-02 and the review cover the second case. |
| Change observability | The skipped or run status of `sdd-policy`/`sdd-gate` is visible on every PR; this change's own PR shows the result (AC-01). |
| Rollout and feasible recovery | Takes effect for upstream PRs from this PR onward; adopters receive it on their next upgrade, where the condition stays true. Recovery: revert the PR. |

## Implementation steps

1. Update the doc links to the new repository (done before the decision; independent of it).
2. Change the three conditions, the two workflow comments, the two test constants and their comments, and the execution-model text.
3. Run the checks below, then the independent review; fix findings; open the PR and record AC-01 from its checks.

## Verification plan and traceability

| AC / risk | Test, check, or manual procedure | Command / location / environment | Expected result |
| --- | --- | --- | --- |
| AC-01 | Checks on this change's PR | GitHub Actions, upstream repository | `sdd-policy`, `sdd-verify`, `sdd-gate` skipped. |
| AC-02 | Workflow contract tests and diff inspection; the full suite runs inside framework verification | `python -m unittest discover -s scripts/tests -p 'test_*workflow*.py'` | Pass; only the identifier changed in each condition. |
| AC-03 | Search for the old name outside change records | `git grep -n idaik-stuff -- ':!docs/specs/CHG-0*'` | No match (this record names it to describe the move). |
| Level and records | Documentation and change-level checks | `python scripts/check-docs`; `python scripts/check-change-level --base main --level L3 --change CHG-013-upstream-ci-skip` | Pass. |
| Framework verification | Broad framework verification (for the framework target it equals standard) | `python scripts/verify broad --target framework` | Pass. |
| L3 review | Independent review in a fresh session | `sdd-independent-review` agent with `.agents/review/independent-review.md` | Findings recorded and resolved. |

## Affected documentation

`docs/development/ci-enforcement.md` (execution model and recipe link) and `docs/README.md` (manual link): they name the upstream repository. Historical `docs/specs/CHG-*` records stay unchanged.

## Deviations and decisions during execution

- 2026-12-13: the owner chose the repository ID (option A) over the new name or a repository variable.
- Independent review round 1 (2026-12-13), no blocking findings; resolutions:
  - N1 (broad scope not evidenced): broad framework verification ran on `bd67ea1`, and on `bd67ea1` with the CHG-012 commit applied; results below. A passing run on this change alone needs CHG-012 or symlink privilege.
  - N2 (evidence command and target): the AC-02 row names the command that ran, and the evidence is pinned to `bd67ea1`.
  - N3 (ID uniqueness holds only on github.com): the workflow comment, the execution model, and the spec say so; the execution model tells GitHub Enterprise Server adopters to check their ID or delete the condition. No condition change.
  - N4 (no executed evidence that the gate still runs outside upstream): not done; the condition is true for any other ID, and a missing property evaluates to true as well. Optional check: open a PR in a fork and see `sdd-policy` start.
  - N5 (direct-push test only checks containment): pre-existing and out of scope; proposed as a separate change.
  - N6 (shipped files name the upstream repository, against the maintenance rule on real infrastructure): the old name was already shipped; left for the owner to confirm.
  - Comment and documentation wording changed after the review; conditions and tests did not, so no re-review was required.

## Completion evidence

Verified version: `bd67ea1` (conditions, tests, and records); the later commit changes only comments, documentation, and this record, and `check-docs` and `check-change-level` were rerun on it. Relevant environment: Windows 11, Python 3.13, Git Bash, no symlink privilege.

| AC / check | Result | Evidence summary / reference |
| --- | --- | --- |
| AC-01 | Passed | PR #18, head `888c4e1`, workflow run 49132659925 (`pull_request`): check runs `sdd-policy`, `sdd-verify`, and `sdd-gate` all completed as `skipped`; PR #16 on the old condition shows `sdd-policy` and `sdd-gate` as `failure`. |
| AC-02 | Passed | Workflow contract tests: 17 OK, 2 skipped (bash shell tests do not run on Windows). The diff changes only the identifier in each of the three conditions. |
| AC-03 | Passed | `git grep -n idaik-stuff -- ':!docs/specs/CHG-0*'`: no match. |
| `check-docs` | Passed | 78 Markdown files, 315 local links, 8 change records. |
| `check-change-level --base main --level L3 --change CHG-013-upstream-ci-skip` | Passed | Declared L3, detected floor L3 (`delivery-policy`, `ci-governance`), 8 changed paths. |
| Broad framework verification on `bd67ea1` | Failed (environment) | docs, adapters, adapter tests passed; automation tests 286 run, 12 skipped, 2 errors: `test_docs.test_symlink_link_outside_fails` and `test_verify.test_results_symlink_blocks_before_execution`, both `WinError 1314` (no symlink privilege). This change touches neither test nor the code they exercise. |
| Broad framework verification on `bd67ea1` + CHG-012 (`4185904`, scratch worktree) | Passed | 286 run, 14 skipped, 0 errors; all checks passed. |

Independent review: automated reviewer (`sdd-independent-review`, Claude sub-agent), fresh context without the implementation conversation, read-only tools (Read, Grep, Glob); it ran no code, and the diff, the repository ID, the CI history, and every result it cites are requester-supplied. Target `bd67ea1`, full diff from `8c46ac1`. Result: no blocking findings; N1 to N6 above. Not a human review or approval.

Outstanding items / exceptions: broad verification passes on this change only together with CHG-012 (or with symlink privilege), so the L3 verification gate depends on CHG-012 landing or an exception the owner authorizes; no Linux run of the suite, because upstream CI skips verification by design; N6 owner confirmation; the owner's human review.

Delivery: not deployed. Upstream PRs pick up the condition once this PR merges; adopters on their next upgrade.
