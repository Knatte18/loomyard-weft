---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, committed as `landingshed: fix F1 — a seam for the batch gate's verify and a test of how gateChainCommit acts on a probe`.
  Choice A of the review's `fix`:
  - `Finalize` has a new in-package field `batchVerify` (`internal/landingshed/finalize.go`), and `gateChainCommit` copies it onto the batch gate's `verify` when set (`internal/landingshed/finalize_batch.go`).
    A nil field leaves the real verify, so production is unchanged.
  - `TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns` in `internal/landingshed/finalize_batch_test.go` drives `gateChainCommit` with a fake verify keyed on the command.
    Its rows pin that a probe failing on a probed test again runs no whole gate and stands as the commit's failure,
    that a passing probe, a probe failing on another test and no probe each run the whole gate whose result stands,
    and that every row checks the commit out once and restores once.
  - The test drives `gateChainCommit`, where the probe branch lives, rather than `bisectBatch`:
    `bisectBatch` reaches `landPrefix` or `failAsCulprit`, which need the queue, the parent lock and the fixer seams, and neither is the branch the finding names.
  - Red-check: `internal/landingshed/finalize_batch.go` was broken to `if repeated || probed.Status == verifytree.StatusPassed {`.
    `lym gate test --tier 0 ./internal/landingshed -- -run TestGateChainCommit` ran and failed on `ProbePasses` and `ProbePassesWholeFails`,
    each seeing only the probe call where the whole call was expected.
    The break was restored and `git diff` and `git status` came back empty.
    A break that ignores `repeated` was not run; `ProbeFailsAgain` asserts only the probe call and a failure reason, which that break would change.

- Gate repair, committed as `landingshed: fix gate findings — break the new test's doc comment at sentence boundaries`.
  The doc comment of `TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns` wrapped one sentence over two lines.
  It is now two sentences, one per line.
  No code changed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
