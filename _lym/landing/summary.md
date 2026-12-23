# fabriccli: gather the hub tests in one add, push and sync flow

The hub tests of `internal/fabriccli` ran many scenarios, most of them over output, loud failures
or behaviour that the `internal/fabricengine` and `internal/fabriccore` tests hold.
They now keep what guards a costly break: lost work, a push to the wrong place, a landing without its checks,
a removed pair in use, or a wrong record.
No production code changes.

| `internal/fabriccli` | Before | After |
|---|---|---|
| Production lines | 5154 | 5154 |
| Test lines | 5701 | 3326 |
| Top-level tests | 23 | 18 |
| tier1 git calls | 2737 | 1367 |

`TestCommand_PushAndSyncFlow` now runs add, push and sync over one hub,
including `add --parent`, the adoption of a live pair from origin,
and a `checkout` and a `reconcile` that each refuse while the records origin is unreachable.
The scenarios it replaces are deleted, and the other kept flows lose the steps that guard none of those breaks.
`TestInstallRequiredSeams` needs no hub and runs at tier0.

## Design decisions

- The flow also holds pushes to the right place and under a held teardown lock,
  `add` refusing a branch that holds other work, the unset-seam refusals of the push, takeover and origin reads,
  an origin reconcile under the prime's run lock, `shortname` keeping a recorded name and committing a new one alone,
  and `merge-stage` refusing when there is no conflict.
  A refusal is tested through each verb that must make it, since a test of the rule does not show that a verb asks it.
- `TestCommand_PullHub` keeps the wait for the parent lock, and also checks that a dirty prime is left as it is,
  which guards uncommitted work.
- The `OriginRunStatus` row and the `ReadUpstreamTakeover` run-records row of the unset-seam step
  pass while either of two checks in the code stands.

Some deleted checks have nothing in their place:
the pollution report of `pairs`, and `commit` and `merge` run in a child pair after its parent's anchor moved.
A `reconcile` that adopts origin's records branch is held only by the rules in `internal/fabriccore`.

`WorktreeSeamRecorder.OnMadeDo` is removed with the step that used it, and unused helpers in `export_test.go` go too.
The studies under `docs/research` record the cut.

## To check by hand

- `internal/fabriccli/anchor_integration_test.go`, `TestCommand_Anchor`:
  that moving a pair's anchor leaves a child's anchor record as it was is tested.
- `internal/fabriccli/addpushsync_integration_test.go`, `ReconcileOriginLeavesThePrimeUnderItsRunLock`:
  that an origin reconcile leaves the prime's records alone while the prime's run lock is held is tested.
- `internal/fabriccli/addpushsync_integration_test.go`, `ShortnameKeepsTheRecordedNameAndCommitsANewRecordAlone`:
  that `shortname` commits its record by itself and leaves a pending board write uncommitted is tested.
- `internal/fabriccli/addpushsync_integration_test.go`, `PushTakeoverAndOriginReadsRefuseAnUnsetSeam`:
  that the push, takeover and origin-read functions refuse an unset seam is tested.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccli
