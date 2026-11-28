# Board and hand-over push tests stop waiting out the real push backoff

Three integration test rows each waited in real time for the 1 s, 2 s and 4 s backoff a failed push retries over:

- `TestSetOwners/Refusal_TransportFailureAtPush` and `TestBoard_SetStatusPushed/UnreachablePushKeepsTheCommitLocal`.
  Both push the Bolt to an unreachable origin, and `SetOwners` and `Board.SetStatusPushed` gave the push no `BackoffSleep`.
- `TestHandOverOwnedElsewhere/AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark`.
  It pushes into a `pre-receive` hook that declines the push, and `HandOverOwnedElsewhere` built its own `RunPush`,
  so the test had no way to pass a sleep.

The rows now pass their own backoff sleeps, which return at once.
Production callers pass nothing new, so they keep the real sleep and the installed push notifier.

## Changes

- `boardengine.OwnerRequest` and `boardengine.Config` gain `BackoffSleep`; `Board` carries it into `SetStatusPushed`.
  It goes into the Bolt push's `SyncOptions`, and nil sleeps for real.
  `OwnerRequest.Sleep` still covers the separate wait after a held lock defers the push.
- `pairteardown.RunPush` and `fabricengine.HandOverRequest` gain `Notifier`.
  `PushRun` sets it on the push's `SyncOptions`, and `HandOver` puts it on the hand-over request.
  `HandOverTips` posts the hand-over notice through it, or through the installed notifier when it is nil.
- A prime push's takeover pass passes the push's `BackoffSleep` and `Notifier` to each hand-over it runs.
  Only `Notifier` takes effect there: `HandOver` does not read `BackoffSleep`.
- `pairteardown.HandOverOwnedElsewhere` takes a `RunPush` and reads only its `BackoffSleep` and `Notifier`.
  Its callers in `battencli`, `beamcli` and `loomcli` pass `RunPush{}`.
- The board rows assert the recorded backoff delays.
  The declined-push hand-over row asserts that it slept and posted one failed-push notice,
  and a prime-push takeover row asserts the hand-over notice.

## Design decisions

- The hand-over tests used to install the process-wide push notifier, which barred `t.Parallel`.
  They now pass a recording notifier in, because that was a small change:
  `SyncOptions.Notifier` already existed, and only the hand-over notice needed a new field with a nil fallback.
  `TestHandOverOwnedElsewhere`, `TestPushRun_HandsOverOnATakeover` and their rows now run in parallel.
- `TestSetOwners` and `TestBoard_SetStatusPushed` stay non-parallel at the top level, since each has a row that sets the environment.
- `BackoffSleep` on `HandOverOwnedElsewhere` reaches only the pushes of the owed commits.
  The owner archive tag pushes still sleep for real.

## Measurements

Tier 1 package times, one run each on the base and on the change.
The "after" runs predate the later commits that added test assertions and corrected a doc comment.

| Package | Before | After | Slow row before | Slow row after |
|---|---|---|---|---|
| `internal/boardengine` | 18.3 s | 3.9 s | 7.10 s and 7.09 s | 0.10 s and 0.10 s |
| `internal/pairteardown` | 12.6 s | 2.2 s | 7.32 s | 0.34 s |

## To check by hand

- That the `AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark` row of `TestHandOverOwnedElsewhere`
  (`internal/pairteardown/handover_integration_test.go`) covers the failed-push notice sent through `RunPush.Notifier`.
- That `BackoffSleep` serves the pushes of the owed commits, as the doc comment of `HandOverOwnedElsewhere`
  (`internal/pairteardown/handover.go`) says.

## Merge danger

**Door:** two-way
**Blast radius:** pushes
