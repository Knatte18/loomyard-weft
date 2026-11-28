# Board and hand-over push tests stop waiting out the real push backoff

Three integration test rows took about 7 s each.
Each waited out the 1 s, 2 s and 4 s backoff a failed push retries over:

- `TestSetOwners/Refusal_TransportFailureAtPush` and `TestBoard_SetStatusPushed/UnreachablePushKeepsTheCommitLocal` push the Bolt to an unreachable origin.
  `SetOwners` and `Board.SetStatusPushed` built their `SyncOptions` with no `BackoffSleep`, so the transport retry slept for real.
- `TestHandOverOwnedElsewhere/AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark` pushes into a `pre-receive` hook that declines every push.
  `HandOverOwnedElsewhere` built its own `RunPush`, so the caller had no way to pass a sleep for the rejection retry.

The rows took 7.10 s, 7.09 s and 7.32 s, which matches the backoff's 7 s sum.

## Changes

- `boardengine.OwnerRequest` gains `BackoffSleep`, and `boardengine.Config` gains `BackoffSleep`, carried by `Board` into `SetStatusPushed`.
  Each one goes into the Bolt push's `SyncOptions`, and nil keeps the real sleep.
  `OwnerRequest.Sleep` still covers the separate wait after a held lock defers the push.
- `pairteardown.RunPush` gains `Notifier`.
  `PushRun` sets it on the push's `SyncOptions`, and `HandOver` puts it on `fabricengine.HandOverRequest`.
  A prime push's takeover pass carries the push's `BackoffSleep` and `Notifier` into each hand-over it runs.
- `fabricengine.HandOverRequest` gains `Notifier`.
  `HandOverTips` posts the hand-over notice through it, and through the installed push notifier when it is nil.
- `pairteardown.HandOverOwnedElsewhere` takes a `RunPush`.
  It reads only that value's `BackoffSleep` and `Notifier` and passes them to its pushes and its hand-over.
  Its production callers in `battencli`, `beamcli` and `loomcli` pass `RunPush{}`, so they behave as before.
- The tests pass a no-op backoff sleep.
  The hand-over tests used to install the process-wide push notifier.
  Now they pass a recording notifier through `RunPush.Notifier`.
  `TestHandOverOwnedElsewhere`, `TestPushRun_HandsOverOnATakeover` and all their rows now run in parallel.

## Design decisions

- The process-wide notifier is passed in rather than kept, because the change is small:
  the notifier type already existed, and `SyncOptions.Notifier` already took one for a failed push's record.
  Only the hand-over notice still read the installed notifier, so it got one field and a nil fallback.
- `TestSetOwners` and `TestBoard_SetStatusPushed` stay non-parallel at the top level, since each has a row that sets the environment.
  Their rows were already parallel, so removing the sleeps alone takes the package time down.

## Measurements

Tier 1 package times, one run each on the base and on the change:

| Package | Before | After | Slow row before | Slow row after |
|---|---|---|---|---|
| `internal/boardengine` | 18.3 s | 3.9 s | 7.10 s and 7.09 s | 0.10 s and 0.10 s |
| `internal/pairteardown` | 12.6 s | 2.2 s | 7.32 s | 0.34 s |

## Merge danger

**Door:** two-way
**Blast radius:** pairteardown
