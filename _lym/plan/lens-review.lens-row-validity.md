```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. I reviewed whether each planned test row can reach the branch it claims and fail when the code is wrong, and whether the test-economy rule admits it.

**Findings**

1. **MEDIUM, card 6 (D6: a deleted test's rule must sit in a row or kept flow first).** Card 6 deletes `TestSetOwners`, but `TestConcurrentWriterFlow`'s row list leaves out three of its behaviours that only `SetOwners` holds and no table carries.
   - `CompetingWriteLosesToOrigins` (`internal/boardengine/ownerset_integration_test.go:362`, `got.Lost == {"beamer":"box"}` at `:381`) is the owner write's `Lost` outcome. The adopt row is `WriteAdopt`, a different writer.
   - `ReplaceSetSelectsAfterThePull` (`:389-408`) is the `Replace` selection made after the pull.
   - The four `DeferredPush_*` rows (`:432-435`) run a held lock, the backoff waits and the claim kept for the board pusher, and they check origin and local state (`:501-502`). `TestBoardWrite_PullAndPushOutcomes` holds only `afterOwnerPush`'s verdict, not the wait and pusher wiring.
   - Fix: name these as rows of `TestConcurrentWriterFlow`.
2. **LOW, card 4 (test economy: no row repeats an existing one).** The `afterOwnerPush` rows the card says to add already exist at `internal/boardengine/ownerplan_test.go:496-501`:
   - `AFirstPushLeftAheadIsRetried` is the rejected push that is retried.
   - `AnOwnerWriteStillAheadAfterItsLastAttemptIsRefused` is the last attempt that is refused.
   - `AClaimStillAheadAfterItsRetryIsLeftToTheBoardPusher` is the claim that starts the pusher.
   - `APushThatLandedEndsTheWrite` is the plain landing.

   The `TestRegistryCheck` rows exist too: `FirstRegistrationCopiesTheFilesFormerNames` (`internal/boardengine/registrysetter_test.go:78`) and `RegistrationEqualToTheEntryChangesNothing` (`:111`). Fix: drop these two bullets, or say they add nothing.
3. **LOW, card 22.** The `PruneThreads` rows "a cursor older than 24 hours dropped, a newer one kept, the floor raised to the cutoff" repeat `TestChannelMap/PruneDropsOldThreadsAndRaisesTheFloor` (`internal/slackengine/channelmap_test.go:138-152`). Only the "floor never lowered" case is new. Fix: plan only that row.
4. **MEDIUM, cards 23 and 26 contradict each other on D6.** Card 23 adds `pastMachineRetention` rows "just inside and just past retention". These pin creel's own `creelengine.MachineInboundRetention` boundary, which is the creel re-check card 26 deletes from `TestBridgeReceive` under D6. Separately, `deliverDrops` is `creelengine.IsDaemonRefusal(err)` (`internal/creelengine/client.go:93`) and holds no decision. D1's bound says such a helper is tested through the surface that uses it. Its rows "a daemon refusal, a transport error and none" also need three outcomes from one `bool`. Fix: drop both tables and keep the behaviour in the bridge-in flow.
5. **LOW, card 9 (its premise that the facade tests repeat the store tests).** `TestSetRunStatus` (`internal/boardengine/board_test.go:568`) tests `Board.SetRunStatus`. `TestSetStatus` (`internal/boardengine/store_test.go:794`, which calls `s.SetStatus` at `:815`) tests another verb. `TestFilterLabelValidation` (`board_test.go:512-534`) tests the facade refusing a label the hub has not configured. `TestListAndFindLabelFilter` (`store_test.go:1270`) tests the store's filter results. Grouping them as `TestStatusVerbs` and `TestLabelFilterVerbs` cuts no duplicate behaviour, so "the facade tests repeat the store tests" is false for these two families. Fix: leave them out of card 9, or state that they are merged without any cut.
6. **LOW, card 15.** `ErrTentedSlackBudgetRepeat` wraps `ErrTentedSlackBudget`, and `codedRefusal` unwraps to its sentinel (`internal/creelengine/identity.go:37`). A first-refusal row that asserts only `errors.Is(err, ErrTentedSlackBudget)` passes even when the code wrongly returns the repeat sentinel. Fix: the first-refusal row also asserts `!errors.Is(err, ErrTentedSlackBudgetRepeat)`.
7. **LOW, card 17 (rubric: "a card that carries a research step").** `checkHoldRequest`'s placement is left to the implementer: "its duration check moves after the target read only if that changes no outcome, and otherwise stays first". The two refusal texts are cited as "the text `Store.Hold` returns today" and are not quoted. So `TestMailRules`' literal for each refusal, and the order the rows assume, are not fixed in the plan. Fix: read `Store.Hold` (`internal/creelengine/verbs.go` 1241-1277) and state the order and both texts.

**Tool calls I made**, each because my context lacked it:
- A grep of the boardengine integration tests for `pushLockWait` and the before-push hooks, to check whether the external flows can reach the seams they need.
- `ownerplan_test.go`'s `APushThatReturned` rows, `afterOwnerPush`, and `registrysetter_test.go`'s row names, to check whether card 4's new rows already exist.
- `channelmap.go`'s `PruneThreads` and `channelmap_test.go:120-187`, to check whether card 22's prune rows repeat existing ones.
- `creelengine.IsDaemonRefusal`, `codedRefusal`'s methods and `bridgeReader.deliver`, to check card 23's `deliverDrops` and card 15's sentinel rows.
- The heads of `TestSetStatus`, `TestSetRunStatus`, `TestFilterLabelValidation` and `TestListAndFindLabelFilter`, to check card 9's duplicate claim.
- The row and subtest names of `TestSetOwners`, to check that card 6's flow covers each deleted case.
