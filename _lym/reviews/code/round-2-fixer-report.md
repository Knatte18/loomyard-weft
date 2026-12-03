---
dispositions:
  - id: F10
    disposition: fixed
---

## Changes

Commit `e688ff29a`.

- **F10.** `internal/fabricengine/broadguards_test.go` loses the row `RemoveKeepsATaskBranchHoldingUnlandedWork` and its doc-comment sentence.
  The subtest `DiscardsAnUnlandedTaskBranchUnderAnArchiveTag` in `internal/fabricengine/broadflows_test.go` now asserts that `CodeBranchKeptReason` is set, and its test's doc comment says so.
  The premise holds: `removalTaskBranch` in `internal/fabriccore/removal.go` sets no `Force` on the task-branch delete, so the forced subtest and the unforced row reach the same delete.
  The commit carries a `Loosened-Check` trailer for the removed row.
- **Gate.** `lym gate test --tier 1 ./internal/fabricengine`: 64 passed, 0 failed.
- **Red check.** This settles the fact the finding left unverified.
  With `res.CodeBranchKeptReason` assigned an empty string in `internal/fabriccore/removal.go`,
  `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/DiscardsAnUnlandedTaskBranchUnderAnArchiveTag` ran and failed at `broadflows_test.go:257` with "CodeBranchKeptReason is empty; want why the branch was kept".
  The line was restored, and `git diff` was empty afterwards.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
