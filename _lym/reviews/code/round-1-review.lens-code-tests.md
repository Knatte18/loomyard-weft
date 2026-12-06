```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff touches, I name the test that pins it, and I look for narrow tests one broad test could hold.

**Critical behaviours and the tests that pin them**

1. The adopt writes its hold, owners and registry entry in one commit, and the commit is on origin before the call returns. Pinned by `TestHoldWrites/AnAdoptItsFixItsClearAndAPlainHoldEachLandOnOriginBeforeTheyReturn` (one commit since the seed), and by `TestAdoptPlan/NoHoldWritesTheHoldTheOwnersAndTheRegistry`.
2. The adopt hold plan:
   - It keeps this machine's same-set hold.
   - A take-hold rewrites another machine's hold, keeping its kind, task, tries and prior owners.
   - It refuses another machine's hold, a take-hold over another set, and this machine's hold over another set.

   Pinned by the `TestAdoptPlan` rows, which check the holds left unchanged after a refusal.
3. **None at tier1:** a refused adopt, fix or clear writes no commit. That would corrupt the hold record. The tier0 rows (`TestAdoptPlan`, `TestHoldSetterPlans/FixHold`, `TestHoldSetterPlans/ClearHold`) show only that the in-memory store is unchanged. Before this diff, several `TestWriteAdopt` rows checked that origin's head stayed put after a refusal. Those rows covered other-set, another-machine, refused-registration, `FixHoldWithNoHoldRefuses` and `ClearHoldOverAnotherMachinesHold`. No test now catches a shell that saves or commits after `planAdopt`, `planFixHold` or `planClearHold` refuse.
4. A replay that lost the write, and a take-hold that won, are refused after the push. Pinned by `TestHoldSettles` rows, `TestHoldWrites/FixHoldRejectedOverATakeHoldRefusesNamingTheOtherMachine` and `TestHoldWrites/ClearHoldWhoseReplayLostItsRemovalRefuses`.
5. When two clones adopt one beam, one owner remains and the loser refuses. Pinned by `TestHoldWrites/TwoClonesAdoptingTheSameBeamEndWithOneOwnerAndTheLoserRefusesNamingTheWinner`.
6. A repeated plain hold write writes nothing, and another machine's standing hold is returned. Pinned by `TestHoldWrites/AnAdoptItsFix…` (a repeat leaves origin's head unchanged) and `TestHoldSetterPlans/WriteHold`.
7. Owner-write outcomes are pinned by `TestOwnerWritePlan`:
   - owned elsewhere is lost without takeover;
   - takeover;
   - a claim writes only the status;
   - the replace set;
   - the beam flag and its colour.

   A competing write that wins at origin is pinned by `TestSetOwners/CompetingWriteLosesToOrigins`.
8. A refused registration writes nothing. Pinned by `TestOwnerWritePlan/AnIdentityARegisteredMachinesNameIsRefused` and `TestRegisterMachine` (origin's head unchanged after the clash).
9. A failed pull and a failed push each map to their error. Pinned by `TestBoardWrite_PullAndPushOutcomes`, `TestSetOwners` `UnreachableOriginAtPull`, `TransportFailureAtPush` and `DirtyPull`.
10. **Partly covered:** a deferred push after its retry.
    - A claim still ahead stays committed locally and is handed to the board pusher.
    - An owner write still ahead is refused.

    `afterOwnerPush` decides this at tier0 (`TestBoardWrite_PullAndPushOutcomes/APushThatReturned`). Nothing now drives the shell's `startPusher` branch or its `!retry` return of the refusal in `pushOwnerCommit`. Before this diff, `DeferredPush_ClaimPushStillAheadIsKeptForTheBoardPusher` checked the claim was on the local board and absent from origin. `DeferredPush_PushStillAheadIsRefused` checked one wait and then the `lym board sync` refusal. Both rows were deleted, so a shell that dropped or misreported a deferred claim would pass every test.
11. Bad requests are refused before the board is read. Pinned by `TestOwnerAndHoldWrites_RefuseABadRequestBeforeTheBoard`. It runs at tier0 and spawns nothing: the checks in `SetOwners` and `WriteHold` return before `NewBolt`.
12. The skip variables commit no push. Pinned by `TestBoardWrites_UnderTheSkipVariables`.

**Narrow tests one broad test could hold:** none found. `TestAdoptPlan`, `TestHoldSetterPlans` and `TestHoldSettles` each table a different function family. `TestOwnerAndHoldWrites_RefuseABadRequestBeforeTheBoard` merges the old refusal rows into one table.

**Findings**

- MEDIUM | class: design | `internal/boardengine/holdwrite_integration_test.go` (`TestHoldWrites`) | A refused adopt, fix-hold or clear is no longer shown to leave origin untouched. The tier0 rows check only the in-memory holds (`ownerplan_test.go` `TestAdoptPlan` refusal branch, around line 595). The deleted `TestWriteAdopt` rows checked origin's head stayed put after a refusal (diff piece 004, around lines 197, 222, 292 and 337). Fix: add one refusal to `TestHoldWrites`, such as an adopt over another machine's hold, that checks origin's head stays put.
- MEDIUM | class: design | `internal/boardengine/ownerset.go` `pushOwnerCommit` (the `startPusher` and `!retry` branches) | A deferred claim left to the board pusher, and a deferred owner write refused after its retry, are pinned only at the decision. The shell is not driven. Evidence: diff piece 009, lines 257–267 (shell) and lines 545–678 (the deleted `DeferredPush_*` rows). Fix: add a row to `TestSetOwners`'s `DeferredPush` case: a claim with the lock never released, checking the claim is on the local board, absent from origin, and returns no error.

Outside this lens, for the handler: some shared-hub assertions were narrowed with no `Loosened-Check:` trailer on any commit. Examples are the `pruned` row (EntryActive became only "not ended") and the `removed` row's `outcome.Removed` check.

Tool calls: none. Throwaway repositories created: none.
