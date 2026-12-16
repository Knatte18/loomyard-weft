# Tear down a halted review's pair once its branch is gone

A review run that halts at any row kept its pair after origin's branch and the pull request were gone.
The pair stayed until the operator resumed or cancelled the run.
The dobby now treats a halted review's pair as a leftover and removes it locally once neither the reviewed branch nor its pull request stands.
A pair whose subject still stands is kept and logged with a `dobbyengine.PairKeptError`.

## What changes

- `dobbyengine.RunView` gains `Review`, set in `dobbyRunViews` from the board entry's `OriginBranch`.
- `leftoverKind` returns the new `LeftoverHaltedReview` for a halted run with `Review` set, whether or not its board entry ended.
  The usual exclusions still apply: a pass in flight, a held driver lock, a cancel under way, and a covering pause.
- `tearDownLeftover` asks the new `leftoverPairStays` first.
  For a halted review it reads `reviewtask.TaskStands` and returns `haltedReviewPairStands` while the branch or pull request stands.
  The leftover backoff governs the read, as it does for a landed review.
- Once nothing stands, the teardown runs with `Landed` set, so the board entry is marked done, as for a landed review's pair.
- The operator can resume a halted review after the view was read.
  The request therefore carries no ended verdict and sets `RefuseWhenBusy`, so the driver checks run and a busy driver refuses the teardown.
- `pairteardown.Request` gains `DropRunRecord`.
  It deletes the run's batten record after the removal whatever its state, where before only a cancelled record went.
  A halted review's record reads running, and nothing settles it once the pair is gone.
  `removeCancelledRunRecord` becomes `removeRunRecord(slug, anyState)`.
- When that deletion fails, the warning names a manual way forward: delete the run's record directory and commit that deletion.
  `tearDownLeftover` logs the warning.
- `PATTERN-pair-remote.md` and the `dobbyengine` and `pairteardown` package docs state the new route.
  The `internal/beamcli/dobbydeps.go` ratchet in `cmd/lym/filelength_test.go` rises with the added lines.

## Design decisions

- The subject-gone check lives in the teardown, not in the run view.
  The view carries only the static `Review` fact, and `reviewtask.TaskStands` runs at the teardown, at the leftover backoff.
  This keeps a network read out of the view and matches how a landed review's pair is judged.
- A halted review's pair is torn down even when its entry is open.
  That is why the request refuses a busy driver instead of skipping the driver checks.
- A resumed run ends through the same subject-gone check, and a cancelled run keeps its existing route.

## To check by hand

- The run view carries no subject-gone fact.
  `leftoverKind` gates on the halted review, and the teardown reads `reviewtask.TaskStands`.
  Check that this placement is acceptable (`internal/dobbyengine/leftover.go`, `internal/beamcli/landedpair.go`).
- A halted review's batten record outlives a teardown whose record deletion fails.
  The pair is already gone then, and only the warning names the manual step (`internal/pairteardown/teardown.go`, `Run`).
  Check that a warning is enough for this case.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
