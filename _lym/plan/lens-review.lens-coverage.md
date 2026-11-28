```yaml
lens: coverage
outcome: reported
```

Coverage-lens review of the part-3 plan (overview plus cards 1–9) against the decision record.

**Findings**

1. **MEDIUM. Card 2, task-branch delete on origin: the fetch before the delete may be dropped, and no row reaches that branch.**
   - Today `internal/fabricengine#deleteTaskBranchOnOrigin` (remove.go:594-604) reads the tip with `remoteHeadTip`, fetches it with `FetchWithArgs`, then deletes. The fetch puts the tip's objects locally so the `dirtyUnlandedRemoteTip` landed check can read them.
   - Card 2's FieldTeardownOrigin names "its fetch by SHA" for the records side only. For the task branch it says "after a read of origin's task tip" and names no fetch.
   - No planned row covers a task delete whose origin tip is not local. Card 2 deletes `TestDeleteTaskBranchAtTip_MovedTipFailsLease`. `TestRemove_RemoteDeletesSquashLandedTaskBranchOnOrigin` and `TestRemove_RemoteKeepsUnlandedTaskBranchOnOrigin` are not named as kept.
   - Card 2 also names no rows for the code store with no origin, or origin lacking the task branch (remove.go:591-600).

2. **MEDIUM. D2, holdTeardown's in-process path: no row checks that it reads the child's snapshot under the lock.**
   - The record says the in-process path "reads its own snapshot under the teardown lock at the point the child would".
   - Card 2 states this, but its seam test (`TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock`) runs `RunTeardownChild` directly. `RemoteTeardownSnapshotForTest` reads outside any hold.
   - Card 3's `TestRemove_Snapshot` checks Remove's own phases, not the child phase reached through `inProcessHold.finish`. Nothing would fail if the in-process path read the facts before taking the lock.

3. **MEDIUM. Acceptance criterion "A test per moved verb shows its printed `mutations` array unchanged": several verbs get no planned row.**
   - Card 3 changes `RemoveLocal`'s path (set-aside tag action, no seam call), but no row pins its `Mutations`. `TestRemoveLocal` is not listed under Edit or Uses.
   - `SettleGonePairTeardown` (cards 1 and 2 change it to run `OwedTagPushes` through `runRule`) gets no `Mutations` row.
   - `DetachedPush` (card 9) gets none either.
   - Every row the plan does have asserts the engine's `Mutations`, not the printed CLI array that the criterion names.

4. **MEDIUM. Card 4: two branches of `CleanupOrphan` have no planned row.**
   - Missing: "another lock error fills `Error`" and the failed re-read of the live branches (cleanup.go:243-257).
   - Also missing: an in-process remote half that fails, which fills `entry.Error` (cleanup.go:279-283). `TestCleanup_ArchiveFailureKeepsTheLocalTagAndContinuesSweep` (pairbranch_archive_integration_test.go) holds that today. Card 4 neither names it as kept nor folds it into `TestCleanupSweep`.

5. **MEDIUM. Card 7: the moved archive-parent rows cannot reach their branch with the fixture as planned.**
   - `internal/pairteardown/handover.go:258` passes `Parent: push.Parent` from the `RunPush` the caller supplies.
   - `newHandOverFixtureWith(t, slug, plantTakeover bool)` (handover_integration_test.go:59) builds no parent pair and no parent merge. `TestHandOverOwnedElsewhere` calls `HandOverOwnedElsewhere(f.h.Location, slug, machine)` with no parent.
   - So as planned, the moved rows never reach `archiveParentMerge`. The card lists no fixture change or entry point that sets `Parent`.

6. **LOW. Card 7 and the record's Scope: the plan changes no shed code, though the record's Scope lists it.**
   - The record lists `internal/shedengine` (about 100 changed lines) for "the D12 move of archiveparent's shed test".
   - Card 7 moves the rows to `internal/pairteardown` instead, and no card touches `internal/shedengine`. The plan does not say why it departs from the scope.

7. **LOW. Card 3: the prime refusal's silent branch has no row.**
   - `refusePrimeSlug` returns nil when `PrimeName` fails (remove.go:878-880).
   - Once the prime name becomes a fact in `RemoveFacts`, no `TestRefuseRemoval` row covers an unreadable prime name.

8. **LOW. Card 2, records-root lookup failure after the archive: only the wording is tested.**
   - This is the `weftRootErr` path (remoteteardown.go:131-136).
   - In the new flow it becomes an engine read failure. `TestFailedTeardownSteps` covers its text, but no `TestTeardownChild` or engine row reaches it.

9. **LOW. Card 4: the stated successor for one deleted test holds only part of it.**
   - `TestCleanup_NoOriginDeletesAndReportsArchiveSkip` is deleted as held by `TestCleanup_NoOriginUnderApplyAndRemoteSkipsOnceReportsOnce`.
   - That test runs with remote set. The archive-skip reason under apply without remote is then held only by `TestCleanupSweep`'s skip-reasons row, if that row covers remote off. The card does not say it does.

10. **LOW. Shared Decisions: the live-after-snapshot origin-move criterion rests on part 2's test.**
    - The record's acceptance criterion pairs it with this part's tier1 dirty-after-snapshot test. The plan cites part 2's `TestReconcileOrigin_Moves` live-pair row and plans no row in this part.
    - That rests on an existing test, but no card lists it under Uses, so no card's gate runs it.

**Tool calls**
- grep of `RemoveOrphanPair`, `TestHandOverOwnedElsewhere`, `HandOverRequest.Parent` and the export hooks: to confirm the cited pairteardown test and the test hooks exist; my context lacked their bodies.
- grep of `newHandOverFixtureWith` and where `HandOverRequest` takes `Parent`: to check whether the moved rows can reach the parent merge; my context lacked the fixture.
- grep of `push.Parent`'s source and the parent mentions in `handover_integration_test.go`: to confirm no fixture there sets a parent pair; my context lacked them.
