```yaml
lens: row-validity
outcome: reported
```

Row-validity findings for the teardown plan's planned test rows:

1. **BLOCKING — Card 7, the archive-parent rows (D12).** The card moves the two parent-branch rows of `TestHandOverTips` into `TestHandOverOwnedElsewhere`, but that test never sets a parent, so the moved rows never reach `archiveParentMerge`.
   - `HandOverOwnedElsewhere` calls `HandOver(prime, slug, shedengine.Takeover{Machine: owner}, RunPush{})` with no `Parent` (`internal/pairteardown/handover.go:312`).
   - `HandOverTips` gets `Parent: push.Parent` from that call (`handover.go:258`), so it is nil on this path.
   - The card's claim that the hand-over passes "the run's parent pair as `Parent`" is false for this entry point. The only caller that sets `Parent` is `internal/loomcli/landingdeps.go:885`.
   - `TestPushRun_HandsOverOnATakeover` does not set it either (`handover_integration_test.go:433`).
   - So the "tagged and reset level" row would fail, and the "left alone" row would pass however the code behaves.
   - Fix: drive `pairteardown.HandOver` with `RunPush{Parent: <prime>}` in a row of its own, and list that test on the card.

2. **MEDIUM — Card 7, the kept `TestArchiveOwnerTips` diverged row.** The card says that row asserts "the exact `Mutations` entries (D5)", but `ArchiveOwnerTips` cannot show them.
   - It returns only `([]string, error)` (`internal/fabricengine/ownerarchive.go:45`).
   - Its recorder `rec := NewMutations(hubPath)` is never returned (`ownerarchive.go:46`).
   - Fix: drop the Mutations assertion, or name the read the row would use.

3. **MEDIUM — Cards 4 and 5, the busy-lock rows.** `TestCleanupSweep` and `TestRemoteWarpSweep` each claim a busy-lock row over a made-up snapshot, but no snapshot fact carries a lock result.
   - The cards have `CleanupOrphan` and `RemoteWarpDelete` decide the skip on a busy try-lock, with `teardownLockHeldReason`.
   - `runRule` hands a lock error back as the verb's error with nothing read (`internal/fabricengine/executor.go:117-121`; `TestRunRule` row `LockErrorReadsNothing`). It never puts the error in the snapshot.
   - Neither `CleanupFacts` nor `RemoteWarpFacts` lists a lock-outcome field.
   - So the row has no input that reaches the branch through the stated wiring. Fix: add a lock-outcome fact the engine fills, or leave the skip in the engine and drop the row.

4. **MEDIUM — Card 1, the wording rows built from `ArchiveTagPush`.** `TestFailedTeardownSteps` builds the hand-push destinations itself, so nothing tests the engine's fill of `ArchiveTagPush`.
   - That fill is the directory, `ns.Tag(tag)` and the nil fallbacks.
   - It replaces `TestFailedRemoteSteps_DiscardTagPushNamesTheHubsArchiveNamespace` and `TestFailedRemoteSteps_RecordsTagPushNamesTheStoresDestination`, which read the destination from real one- and two-repository stores.
   - The tests the card names as successors check the push itself, not the destination written into the way forward. A wrong destination in the fill would fail no test.
   - Fix: keep one engine row that asserts the filled way forward on a one-repository hub.

5. **MEDIUM — Card 9, the deleted `DiscardWhoseWaitRunsOutNamesTheGivenRerun`.** Its claimed successors do not hold what it pins.
   - It pins that `DiscardTaskBranch` passes its caller's rerun into the lock refusal.
   - `TestTeardownLockRules` checks only the text built from a rerun string.
   - `RemoveWhoseWaitRunsOutNamesTheGivenRerun` drives `Remove`'s own wiring of its rerun (`removePair`'s `lockRerun`), not the discard's.
   - So the discard's wiring is left untested. Keep the row.

6. **LOW — Card 2, the deleted `TestDeleteTaskBranchAtTip_MovedTipFailsLease`.** Its successors miss the task-branch gate.
   - It drives the task-branch delete with `ownedPairWarpBranch` and `dirtyUnlandedRemoteTip`.
   - Its stated successor, `TestDeleteArchivedWeftBranch_StaleLeaseFailsAndKeepsTip`, drives a different gate request.
   - The core lease row only maps an outcome class to fields.
   - So a moved tip with this gate request is held only if `deleteRemoteBranch`'s lease is shared, which the card does not state.

7. **LOW — Card 3, the deleted `TestRemove_WarpStatusProbeFailurePushesNoTag`.** One claimed successor does not hold it.
   - The card says `TestRunRule`'s read-error row holds it. That row (`executor_test.go:186`, `ReadErrorMixingATransportAndAnotherFailureIsReturned`) proves only that a mixed read error is returned.
   - It holds "pushes no tag" only if the dirtiness read is a phase read before any tag action, which is Card 3's own placement (FieldRemoveDirtiness, pre-lock).
   - The kept `TestRemove_StatusFailureNamesPathAndCommandOnce` drives the same failure, so the remaining gap is the no-tag assertion. Fold it into that kept test.

Tool calls:
- Grepped `export_test.go` for the `ForTest` hooks the cards use, `TestRunRule`'s row names, and the package clauses of the named test files: those files were not in context.
- Grepped `internal/pairteardown/handover.go` and the start of `TestHandOverOwnedElsewhere`: the moved rows' target test had not been read.
- Grepped for where that test and `HandOver` set `Parent`: needed to confirm whether the parent reaches `HandOverTips`.
- Read `handover.go:295-335`, the `pairteardown.HandOver` callers and the test list: needed to confirm `HandOverOwnedElsewhere` passes `RunPush{}`.
- Read `TestPushRun_HandsOverOnATakeover` and the signatures of `ArchiveOwnerTips` and `HandOverTips`: needed for another target test and for whether a Mutations record is returned.
