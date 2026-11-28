# webster: keep a changed friction note instead of restoring it

A pending `parent-write` finding on a records-side path that changed since Master spawned named this way forward:
restore the path to the records-side commit, with `rm` for a path that commit does not hold.
`lym webster accept-audit` refused while the path differed.
For a friction note under `_lym/loom/friction`, that way forward deletes the note to clear the finding.

A changed records-side path under the friction directory now clears as written:

- the findings clause notes it as `a friction note changed since Master spawned, kept as written`;
- the way forward names no restore for it;
- `accept-audit` accepts it.

Every other changed records-side path is still restored to the records-side commit as before.

## Design decisions

- The audit already allows every friction note path listed in `masterNotePaths` (`State.MasterNotePaths`), at both `record-batch` and the run-exit cross-check, so that part of the reported finding needs no change.
  The reported finding came from a long-running `lym webster run` process built before that admission.
  Meanwhile newer binaries had moved the single `masterNotePath` key into `masterNotePaths`.
  This change covers only the way forward.
- `Geometry.FrictionDir` carries the friction directory.
  The hub geometry sets it to loom's friction directory whether or not friction notes are on, since a note written earlier still needs keeping.
  Standalone mode leaves it empty, so no path counts as a friction note there.
- The keep applies only to a records-side path the records-side commit can judge and finds changed.
  A friction path with no recorded base still takes the reset route, which never deletes records.

## Tests

`TestAcceptPendingAudit_RecordsSidePath` gains three rows:
an edited committed note and a new note under the friction directory are accepted, and each one's way forward notes it as kept;
a new record outside the friction directory still refuses toward the restore.

## Merge danger

**Door:** two-way
**Blast radius:** webster

If the change is wrong, accept-audit could clear a finding on a changed friction note that should have blocked.
A friction note holds no code or run state, so the cost is a missed audit signal, not a wrong delta.
