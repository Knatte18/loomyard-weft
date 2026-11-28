```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. `SetOwners` passes `OwnerRequest.BackoffSleep` into the Bolt push's `SyncOptions` (`internal/boardengine/ownerset.go:142`). **None.** `TestSetOwners/Refusal_TransportFailureAtPush` passes a no-op sleep (`ownerset_integration_test.go:387`). If the field is dropped, the row still passes; it only takes about 7 s again. The seam itself is pinned one level down, in fabricengine (`boltpullfirst_integration_test.go:775`).
2. `Board.SetStatusPushed` passes `Config.BackoffSleep` (`board.go:29`, `New`). **None.** `TestBoard_SetStatusPushed/UnreachablePushKeepsTheCommitLocal` passes a no-op (`statuspushed_integration_test.go:35`), so a broken wiring only shows as time.
3. `HandOverOwnedElsewhere` hands `push.BackoffSleep` to `pushOwedRunCommits` and then `PushRun` (`pairteardown/handover.go:304-327`). **None.** `AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark` passes `skipBackoff` and asserts only the error, the missing tags and the missing mark.
4. `HandOverOwnedElsewhere` hands `push.Notifier` to `HandOver`, then `HandOverRequest.Notifier`, for the hand-over notice. **Pinned** by `TestHandOverOwnedElsewhere/OwedCommitsAndArchiveTagsReachOriginTheProcessEndsAndThePairIsGone`, which asserts exactly one recorded line naming the machine and the pause intent (`handover_integration_test.go:221,236`).
5. `PushRun` with a takeover hands `push.Notifier` to `HandOver` for the hand-over notice. **Pinned** by `TestPushRun_HandsOverOnATakeover/ALocalPauseIntentOriginLacksIsNamedInTheNotice` and `/AStalePrimeTrackingRefNamesNoIntentOriginAlreadyHolds`, both asserting `len(*lines) == 1`.
6. `PushRun` sets `options.Notifier = push.Notifier` for a failed push's notice (`handover.go:117`). **None.** No pairteardown row sends a failed push through a recording notifier and asserts the notice. The fabricengine `SyncOptions.Notifier` seam is tested separately (`pushnotifier_helper_test.go:35`).
7. The prime push's takeover pass carries `BackoffSleep` and `Notifier` into each `HandOver` (`handover.go:142`, diff line 27). **None.** `runPrime` discards the recorded lines (`notify, _ := recordNotices()`, `handover_integration_test.go:554`), and no row counts sleeps. Changing that line back to `RunPush{PrimeRecords: true}` breaks no row.
8. `HandOverTips` posts through a set `req.Notifier`. **Pinned** through pairteardown, by the rows in items 4 and 5.
9. `HandOverTips` falls back to the installed notifier when `req.Notifier` is nil. **Pinned** by `fabricengine` `TestHandOverTips…/ADroppedPauseIntentPostsOneNoticeNamingTheMachineAndTheIntent`. It installs the fake and leaves `Notifier` nil (`fabricengine/handover_integration_test.go:277-289`).
10. The production callers in `battencli`, `beamcli` and `loomcli` pass `RunPush{}`. This is unchanged behaviour by construction (nil gives a real sleep and the installed notifier), so no new row is needed.

**Findings**

- **MEDIUM, design.** `internal/boardengine/ownerset.go:142` and `internal/boardengine/board.go:29`: no row pins that `OwnerRequest.BackoffSleep` and `Config.BackoffSleep` reach the push's retry loop. Both slow rows pass `func(time.Duration) {}`, so dropping the wiring breaks nothing and only brings back the 7 s waits. The fix is for those rows to pass a sleep that records its delays and to assert the backoff schedule ran through it, or at least that it was called. Evidence: `ownerset_integration_test.go:387`, `statuspushed_integration_test.go:35`.
- **MEDIUM, design.** `internal/pairteardown/handover.go:304-311`: no row pins that `HandOverOwnedElsewhere`'s `BackoffSleep` reaches its owed-commit pushes. `AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark` passes `skipBackoff` and asserts nothing about it. Evidence: `handover_integration_test.go:113-116, 285-289`.
- **MEDIUM, design.** `internal/pairteardown/handover.go:117`: `RunPush.Notifier` carrying a failed push's notice into `SyncOptions` has no test. No row fails a push with a recording notifier and asserts the failed-push notice. Evidence: the `grep` of the test files shows no such row.
- **LOW, design.** `internal/pairteardown/handover.go:142`: no row pins that the prime takeover pass forwards `BackoffSleep` and `Notifier` into each hand-over. `runPrime` discards the recorder, so dropping either field breaks nothing. Evidence: `handover_integration_test.go:554-556`.

Tool calls:
- One `grep` for `BackoffSleep` and `Notifier:` across the fabricengine, pairteardown and boardengine test files. My context did not show which existing tests observe these seams at the fabricengine level, as opposed to only passing them.
