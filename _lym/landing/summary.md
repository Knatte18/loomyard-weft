# webster: keep a changed friction note instead of restoring it

A `parent-write` finding on a friction note could cost the run that note.
The way forward named a restore to the records-side commit, with `rm` for a path that commit does not hold,
and `webster accept-audit` refused while the path still differed.

A friction note that exists and has changed since Master spawned is now kept as written:

- the findings clause notes it as kept, and the way forward names no restore or `rm` for it;
- `webster accept-audit` accepts it;
- when `accept-audit` refuses over other paths, the refusal names each such note as kept,
  and its restore step lists only the other paths.

The audit already lets Master write the notes named in its prompts (20d3c9ee1), and that is not changed here.
This change covers the way forward when a finding on a friction note is raised anyway.

Root-Cause: `pendingPathsWayForward` and `AcceptPendingAudit` judged a changed path under the friction directory
like any other records-side path, so the way forward restored it to `MasterRecordsBase`,
deleting a note that commit lacks, and `accept-audit` refused until it did.

## Design decisions

- The rule covers every file under the friction directory, not only the paths in `masterNotePaths`.
  An overwrite of another session's note there is therefore also accepted as written.
- A deleted note is not kept.
  It takes the ordinary restore step, which brings it back.
- Without a recorded `MasterRecordsBase`, a friction note takes the same `reset --to start` route as other
  records-side paths.
- `websterengine.Geometry` gains `FrictionDir`.
  Hub geometry sets it to loom's friction directory, whether or not friction notes are on.
  An empty value, as in standalone mode, leaves the old behaviour.
- The `accept-audit` help text states the new rule.
  To stay under the length cap, it drops the explanation that `reset --to last-batch-head` moves HEAD
  and the remark that a repeated call is harmless.

## To check by hand

- No live webster run has replayed a `parent-write` finding on a friction note.
- Confirm that a deleted friction note is not accepted as kept,
  in `isKeptFrictionNote` (`internal/websterengine/findingtext.go`) and the `DeletedFrictionNote` row.
- Confirm that the mixed case (a friction note plus another records-side path) and the no-base case are tested,
  in the `MixedFrictionAndRecord` and `NoBaseFrictionNote` rows of `TestAcceptPendingAudit_RecordsSidePath`
  (`internal/websterengine/suspect_test.go`).
- Confirm that the root cause of the bug is recorded: the `Root-Cause:` paragraph above states it
  for `pendingPathsWayForward` (`internal/websterengine/runlevel.go`) and `AcceptPendingAudit`.

## Merge danger

**Door:** two-way
**Blast radius:** webster
