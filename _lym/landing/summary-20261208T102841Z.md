# Drift judge guard: blame only the judge's own edits, accept a change

The judge guard at Drift-Verify and Drift-Recheck compares both checkouts with a snapshot taken when the judge session opens.
It halted runs over changes the judge never made, and offered no way forward but a revert.
Two cases showed it:

- A config file changed during a judge session that sat idle for hours on a parent ask was blamed on the judge.
  Resumes kept halting with the same text, even once the file's modification time predated the session.
- The config reconcile of a new build rewrote a worktree's `_lym/config/beam.yaml` (`beam.autonomy: true` to `halts`) and committed it.
  The guard then halted the run.
  Writing the old content back did not help.
  A goto onto Drift-Recheck re-checked against the same old snapshot.

## What changes

**Content against the snapshot head** (`internal/driftengine/judgesnapshot.go`).
A records path the snapshot did not record used to count as changed once any commit touched it, whatever it held.
It is now compared with its content at the snapshot's records head, read through the new `Deps.RecordsFileAt` seam.
A committed change whose content was written back is no change.

**The config reconcile's commits are exempt.**
`hubreconcile.WorktreeCommitSubjectPrefix` names the subject of the commit a reconcile walk makes of a worktree's config files.
The loom drift wiring marks records commits with that subject through the new `Deps.RecordsCommitsSince` seam.
A records path that only such commits changed since the snapshot is exempt while it holds no uncommitted change.
`fabricengine` gains `RecordsCommitsSince` and `RecordsFileAt` for these reads.

**Only changes the judge could have made** (`internal/driftengine/verifywindow.go`).
The guard used to word each changed file's modification time against the session's window, but halted on every change either way.
`judgeChanges` now drops a change whose file was modified in any of these spans:

- before the window opened, or before the latest guard check that found nothing;
- after the guard halted a stopped session, or after a judge ended without rulings;
- while the judge sat waiting on its ask to the parent, from the ask to its answer, its deadline or now.

A change with no file to date, a moved HEAD or a deleted path, is still named.

**A goto onto Drift-Verify or Drift-Recheck takes a fresh snapshot.**
`driftengine.ReopenJudgeWindow` marks an open session's snapshot as set aside.
The loom goto hook calls it on a goto onto either row.
The row's next pass then takes a new snapshot and opens a new window, as it already did for a lost snapshot.

**`lym drift amend <slug> --accept <checkout>:<path>`.**
The flag takes the current state of a path the guard named into the open session's snapshot.
The path is written as the halt names it: `code:`, `records:` or `scratch:`.
The amendment is recorded in `scope.json` with kind `accept` and the paths in the new `accepted` field.
It is admitted only at a blocked Drift-Verify or Drift-Recheck, and the flag may repeat.
The guard's halt now names it as a way forward, and a resume's check lists a path as "restored or accepted since the last check".
The snapshot directory is named by `driftengine.JudgeSnapshotDir`, which both the loom and the drift wiring call.

## Design decisions

- The guard stays content-based, and modification time only takes changes off the judge.
  A process that sets a file's time back is not caught by it, which the package doc states as a bound.
- The reconcile exemption lives in the guard, not in a reconcile that skips worktrees with an open judge session.
  A skipped worktree leaves the build stamp stale, so every verb would retry the walk for as long as a session stays open.
- The goto step covers Drift-Verify as well as Drift-Recheck.
  Both rows run the same guard over the same session.
- The reconcile and the dobby already agree on the retired `beam.autonomy: true`.
  Both read it as `halts`: the dobby refuses the value naming `halts`, and the reconcile rewrites it to `halts`.
  What remained was the guard halting on the reconcile's rewrite, which the exemption above settles.
- Four flow tests in `verify_test.go` used to assert a halt over a change outside the judge's window.
  They now assert that the run passes, or that the halt leaves that file out.
  The window rules have their own table test over the pure check.

## Merge danger

**Door:** one-way
**Blast radius:** drift

`scope.json` can now hold `accept` amendments with an `accepted` field.
A binary without this change reads them tolerantly and ignores them, but a revert does not remove them from records already written.
