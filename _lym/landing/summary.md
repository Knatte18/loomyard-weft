# Drift judge guard: blame only the judge's own edits, and let one be kept

The judge guard at Drift-Verify and Drift-Recheck compares both checkouts and the scratch directory with the snapshot taken before the judge session.
It halted runs over config changes the judge never made, and its only way forward was a revert.
Two cases showed it:
a session idle for hours on an ask to the parent had every edit in that span blamed on it,
and the hub's config reconcile rewrote and committed a records-side `_lym/config/beam.yaml` while a judge session was open.
In both, a goto or a resume re-checked against the old snapshot and halted again.

Closes #419
Closes #418

## What changes

- **Attribution by modification time.**
  `judgeChange` in `internal/driftengine/verifywindow.go` now leaves out a change the judge could not have made,
  where before it named every change and only worded the time.
  A file modified before the window opened, after it ended, or inside a span where the judge waited on an ask to the parent is left out.
  The ask spans come from the parent-ask record (`burlerengine.ReadParentAsks`), filtered to the judge spawn's asks.
  A change with no file to date, a moved HEAD or a deleted path, is still always named.
  A resume's halt also lists what still differs but is now left out as another process's.
- **Config reconcile commits are exempt.**
  `JudgeSnapshot.Changes` treats a records path as unchanged when only config reconcile commits changed it since the snapshot's records head,
  and it holds no uncommitted change.
  `loomcli.recordsCommitsSince` marks a records commit as the reconcile's when its subject opens with `hubreconcile.WorktreeCommitSubjectPrefix`
  and every path it changed sits in the worktree's config directory.
  A hand-made commit with that subject that touches anything else is weighed like any other.
- **Content against the snapshot's head.**
  A records path the snapshot did not record is now hashed against its content at the snapshot's records head,
  so a committed change whose content was written back is no change.
  New seams `RecordsCommitsSince` and `RecordsFileAt` in `driftengine.Deps`, backed by `fabricengine.RecordsCommitsSince` and `fabricengine.RecordsFileAt`, supply both readings.
- **A goto opens a fresh window.**
  `lym loom goto --to Drift-Verify` or `--to Drift-Recheck` calls `driftengine.ReopenJudgeWindow`,
  which marks the snapshot lost so the row's next pass takes a new one.
  Over drift records that differ from their commit it sets nothing aside and fails the goto (the move stays written),
  naming resume, `lym drift amend <slug> --restore` at the halt, then the goto again.
  The park-mark clear and the reopen both run, and their errors are joined.
- **`lym drift amend <slug> --accept <checkout>:<path>`.**
  It takes the current state of a path into the open judge session's snapshot, so a legitimate change needs no revert.
  The path is written as the halt names it (`code:`, `records:` or `scratch:`), and the flag may repeat.
  It is admitted only at a blocked Drift-Verify or Drift-Recheck.
  Each path must be one the last guard halt named, so a moved HEAD cannot be accepted.
  It is refused over records that differ from their commit.
  It records an `accept` amendment, with the paths in the new `Amendment.Accepted` field, then rewrites the snapshot and refreshes the snapshot's copy of an accepted untracked file.
  The guard's halt text now names `--accept` as the first way forward.

`changedSince` moved from `verify.go` to `verifywindow.go`, and the length cap for `verify.go` in `cmd/lym/filelength_test.go` drops to match.

## Design decisions

- For the reconcile, the guard ignores the reconcile's commits rather than the reconcile skipping a worktree with an open judge session.
  The reconcile still rewrites config in such a worktree.
- A modification time is what the file system holds:
  a process that sets one back is not caught, and a later write by another process takes the change off the judge.
  `internal/driftengine/doc.go` states this bound.
- The accept amendment is committed before the snapshot file is written, so a failure between the two leaves an amendment recorded with the snapshot unchanged.
  Running the same `--accept` again recovers.

## Not addressed

The issue asks that the reconcile and the dobby agree on the retired `beam.autonomy: true`.
The diff does not touch either side of that; the tests use `autonomy: true` and `halts` only as fixture content.

## Check by hand

- On a run halted at Drift-Recheck over a records config file, run `lym drift amend <slug> --accept records:<path>`, then `lym loom resume`, and confirm the guard passes.
- Run `lym loom goto --to Drift-Recheck` on a run with an open judge session and confirm the next pass takes a new snapshot rather than re-halting on the old one.

## Merge danger

**Door:** one-way
**Blast radius:** drift

A revert leaves `accept` amendments and their `accepted` field in drift records already written, which the reverted binary does not know.
