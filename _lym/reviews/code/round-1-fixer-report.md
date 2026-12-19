---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "A tier0 test may not spawn git or build a hub, and the ancestry read needs a real repository, so the hand-seeded row is removed from TestBudgetJudgment and its behaviour moved to a tier1 table test over a hubforge pair, TestCostFinding_NamesALandingTheParentHoldsAndTheBranchLacks."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The per-measure keys are as proposed, but a figure set where there was none names no commit, where the proposal named one on a tier's first set. A first set replaces no costlier figure, and it is also what follows a lapsed or unmeasured stated rise, which F7's proposed condition missed."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed condition lowered && ended == nil names the raising landing when the rise lapsed or was consumed by a landing that did not measure the package. Naming a commit only on a lowering covers those paths and the ended rise."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## What changed

- F1: the `lacked` seed is gone from `TestBudgetJudgment`. The new tier1 test in `internal/gatecli/budget_integration_test.go` drives the ratchet over real branches.
- F3: a landing counts as lacked only when HEAD lacks it and the parent branch holds it, read through the new `fabricengine.BranchContainsAt`.
- F4, F7 (F4 and F7 fixed differently): `lowered_by` is replaced by `counts_lowered_by` and the per-machine `cpu_lowered_by`, and the ratchet reads the commit of each measure that rose.
- F6: the `CommitExistsAt` call is dropped. `HeadContains` was read: an unknown SHA reports false with no error. Under F3 such a commit is on no parent branch, so it counts as held.
- F8: `pattern/PATTERN-test-speed.md` states the merge way forward.
- F9: the report verb doc names the new keys.
- F10: the `verdict` comment, and the two twins the self-check found (`headFailureReason` and the `internal/webstercli/verify.go` header).
- F5, F11: `_lym/landing/summary.md` says the gate does not merge and marks the door one-way; `lym loom validate-description` passes.
- F12: the proposal's fallback. fabricengine has no exported merge-head read, so the doc comment says an uncommitted merge counts as lacking, and the way forward says to commit the merge.

Red checks, each run with the code broken and then restored to a clean tree:

- `TestCostFinding_NamesALandingTheParentHoldsAndTheBranchLacks` (tier1): with the parent check removed and every rise read from the counts commit, the other-branch, unknown-commit and CPU rows failed.
- `TestPackageBaselines` landing subtest (tier0): with a first set naming its commit, it failed on the first-set rows and the after-rise row. An earlier run with only the ended-rise blanking removed also failed on the after-rise row.

Gates: `lym gate test --guards` over the changed packages passed. `--tier 1` over `gatecli`, `landingshed` and `webstercli` passed before the last comment-only edit; the new test was re-run after it and passed. `--tier 1` over `fabricengine` passed. `TestNextestJUnitContract` was skipped there because `cargo` is not on PATH.

## Self-check

- fix-code-correctness, LOW, a lapsed or unmeasured rise still named a commit: fixed differently than the text-only reading, by naming a commit only on a lowering.
- fix-proposal, MEDIUM, F7's condition misses a lapsed rise: fixed, same change.
- fix-code-consistency, LOW, `headFailureReason` doc omits the merge: fixed.
- fix-code-consistency, LOW, `internal/webstercli/verify.go` header omits the merge: fixed.
- fix-code-consistency, LOW, `commitsLacked` comment stale: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
