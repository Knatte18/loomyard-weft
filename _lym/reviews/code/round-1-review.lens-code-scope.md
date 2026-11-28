```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the goal points of the decision record.

**Decisions.** The record has a board entry under `## Goal` and no `Added after Discussion` entries.
- **G1:** confirm each slow row waits out the push backoff.
- **G2:** let the tests pass a stub sleep, or zero delays, down to the push through the existing seams, so no row waits in real time.
- **G3:** where the process-wide push notifier bars `t.Parallel`, pass it in instead if that is a small change.
- **G4:** report the package tier1 test time before and after, once each.

**Per change:**
- **C1** traces to G2. It adds `boardengine.Config.BackoffSleep` and the `Board.backoffSleep` field, and `SetStatusPushed` passes the sleep into `SyncOptions` (`internal/boardengine/config.go:46`, `board.go:29-30,55`, `board.go:248`).
- **C2** traces to G2. It adds `OwnerRequest.BackoffSleep`, and `SetOwners` passes it into `SyncOptions` (`internal/boardengine/ownerset.go:97-98,142`).
- **C3** traces to G2. `TestSetOwners` and `TestBoard_SetStatusPushed` now pass a no-op `BackoffSleep` (`ownerset_integration_test.go:387`, `statuspushed_integration_test.go:35`).
- **C4** traces to G2. `HandOverOwnedElsewhere` gains a `RunPush` parameter, and `pushOwedRunCommits` takes that push and sets its lock wait (`internal/pairteardown/handover.go:303-330`).
  - The function had no sleep seam, so this is the smallest path to the existing `RunPush.BackoffSleep` seam that `PushRun` already reads.
- **C5** is forced by C4. The production callers now pass `RunPush{}`, which keeps their behaviour unchanged (`battencli/catchup.go:149`, `beamcli/dobbydeps.go:250`, `loomcli/pusher.go:177,196`).
- **C6** traces to G3. The notifier is now passed in instead of installed process-wide:
  - `RunPush.Notifier` is set into `PushRun`'s `SyncOptions` and passed from `HandOver` onto `HandOverRequest.Notifier`.
  - `fabricengine.HandOverRequest.Notifier` falls back to the installed notifier when nil.
  - Evidence: `pairteardown/handover.go:48,117,264`, `fabricengine/handover.go:47-48,128-131`.
  - The summary's reason for calling it small: `SyncOptions.Notifier` already existed, and only the hand-over notice read the installed notifier.
- **C7** traces to G3, and the `BackoffSleep` half to G2. The prime takeover pass now carries the push's `BackoffSleep` and `Notifier` into each `HandOver` it runs (`pairteardown/handover.go:142`).
- **C8** traces to G2 and G3. In the tests:
  - `captureNotices` becomes `recordNotices`, and `skipBackoff` is added.
  - `TestHandOverOwnedElsewhere`, `TestPushRun_HandsOverOnATakeover` and their rows gain `t.Parallel`.
  - The "rows install the notifier" doc lines are removed because the change made them stale.
  - Evidence: `pairteardown/handover_integration_test.go:88-102,106-116,194-205`, plus the `t.Parallel` lines.
- **C9** traces to G1 and G4, but it lives in the change description, not the diff. `_lym/landing/summary.md` gives:
  - the slow rows' times of 7.10 s, 7.09 s and 7.32 s against the backoff's 7 s sum;
  - the drop to 0.10 s and 0.34 s once the sleep is stubbed;
  - the package tier1 times before and after, one run each: 18.3 s to 3.9 s and 12.6 s to 2.2 s.

**Per decision:**
- **G1** is built by C9. The before and after row times confirm the backoff wait: stubbing the sleep alone removes the 7 s.
- **G2** is built by C1, C2, C3, C4, C7 and C8, with C5 forced by C4.
- **G3** is built by C6, C7 and C8. Nothing is left un-passed, so no "leave it and say why" is owed.
- **G4** is built by C9.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built. No `Pattern-Departure:` trailer is needed.

Outside my lens, for the handler: in C7, `HandOver` never reads `RunPush.BackoffSleep`. It passes only `Notifier` on to `HandOverTips`, so carrying the sleep into the takeover pass has no effect. The `HandOverOwnedElsewhere` doc says `BackoffSleep` "serves every push … of the hand-over", but the archive-tag pushes still pass a nil sleep (`fabricengine/ownerarchive.go`, the `pushArchiveTag(rec, dir, tag, nil)` call). That is a correctness and doc question for other lenses.

Tool calls: none. My inherited context already held everything this lens needed.
