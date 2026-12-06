---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- F1 and F2 share `internal/fabriccli/cli_test.go`, so they form one group and one commit (`153adc33c`).
  - Added `ReconcileFailsWhenTheBoardPushIsRejected` to `TestCommand_CloneAndReconcileOverAClonedHub`.
    It restores the `writeFailingHook` helper and installs a `pre-receive` hook in the board origin.
    It asserts a non-zero exit, the error text, the `pairs` key and a matching `hub_config_detail`.
  - Added `ReconcileReportsTheSkippedHealWhenTheConfigLoadFails` as the last step.
    It deletes the fabric and board configs, repoints origin at a missing repository, and asserts a non-zero exit,
    a `hub_config_detail` naming `fetching origin`, and both configs left absent.
  - Updated the test's doc comment to name its steps.
- F3 in `internal/fabriccli/mergescenario_integration_test.go` (`9c863492a`): `MergeInConflictIsStagedAndConcluded` writes and commits
  the webster `state.json` on the prime weft before the weft feature branch is cut, then asserts `warnings` holds exactly one entry
  containing `Webster is mid-run in this worktree`.
- Self-check follow-up (`a742e8fdc`): the clone test's `testtiming:keep` directive names the two new steps' assertions.
- Red-checks, each against `internal/fabriccli/fabric.go` or `merge_verbs.go`, restored afterwards with an empty `git diff`:
  - `ReconcileFailsWhenTheBoardPushIsRejected` failed with `Execute(reconcile) = 0` once the failure branch returned `okWithRecord`.
  - `ReconcileReportsTheSkippedHealWhenTheConfigLoadFails` failed with an empty `hub_config_detail` once the config-load error dropped `healFields`.
  - `TestCommand_MergeScenario/MergeInConflictIsStagedAndConcluded` failed with `envelope["warnings"] = <nil>` once `websterInFlightWarnings(loc())` was replaced with `nil`.
- Green runs: `lym gate test --tier 1 ./internal/fabriccli` for both tests, all subtests passing.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the `testtiming:keep` directive did not name the new steps; fixed as proposed in `a742e8fdc`.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
