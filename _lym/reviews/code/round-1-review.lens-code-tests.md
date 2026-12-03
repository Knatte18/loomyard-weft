```yaml
lens: code-tests
outcome: reported
```

**code-tests lens.** I checked each critical behaviour the diff adds or reroutes against the test that would fail if it broke, then looked for test-economy problems.

**Critical behaviours and the test that pins each**

- **Add rollback** deletes the code branch and worktree the add created, presenting the tokens kept in `createdTokens`, and leaves origin alone. Pinned by `TestAdd_WiresAPairAndRollsBackAFailedOne/RollsBackAFailedAddOfAPairOriginHolds` (`internal/fabricengine/broadflows_test.go:58`). The rollback's order and fields are rows in `TestAddRollback` (`internal/fabriccore/add_test.go`).
- **Checkout rollback** drops a records branch it adopted from origin and records `KindBranchDeleted`. Pinned by `TestCheckoutAndDetach_SwitchAndRestoreTheCodeSide` (`broadflows_test.go:286`, assertions at relative lines 55–63).
- **Prune** removes the records worktree through the gate and keeps a dirty one unless forced. The code-side registration prune records `KindWorktreeRemoved` at the pair path. Pinned by `TestPruneAndCleanup_RemoveAStalePairThenArchiveItsOrphanBranch` (`broadflows_test.go:411`; mutations asserted for `slug-weft` and `slug`).
- **Cleanup** tags, deletes locally and deletes on origin. Pinned by the same test (cleanup asserts on `KindBranchDeleted` and `KindRemoteBranchDeleted`).
- **Remove** archives, tears down both worktrees and hands over to the child. **Discard** deletes a task branch on both sides under its archive tags. Both pinned by `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` (`broadflows_test.go:171`, discard subtest at relative line 71).
- **Which failures end a removal** (`RemovalFailure`): pinned by the `wantEnded` column of `TestRemoval` (`internal/fabriccore/removal_test.go`).
- **A teardown delete on origin that reached its repository does not stop the job**, and a lost lease keeps the branch. Pinned by `TestTeardownResult` rows `ALostLeaseKeepsEitherBranchWithNoFailure` and `ARefusalOfEitherDeleteIsReportedAndTheTasksByteForByte` (`teardownchild_test.go`).
- **Takeover landing** runs through the registry with its push lock. Pinned by `TestTeardownLock_TakeOverMovesOntoTheTipPushedWhileItWaited` (`broadlocks_test.go:27`).
- **Reconcile** recreates a missing records worktree. Pinned by `TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin/RepairsLocalDriftAndConverges` (`broadreconcile_test.go:81`). The failed-prune and failed-add rule branches are rows in `TestReconcileSweepFlow`.
- **The destruction gate** refuses at containment, ownership, dirtiness and force through exported verbs (the D3 acceptance criterion). Pinned by `TestDestructionGate_RefusesOrActsPerCheck` (`broadguards_test.go:38`), unchanged. Its rows cover Unwire, Reset and Remove over a worktree path, but no branch delete.
- **A branch delete's `Owner` and `Dirt` mapped to gate declarations** (`branchOwnershipOf` and `branchDirtinessOf` in `destroy.go`), refusing a branch that holds unlanded or unarchived work: **no test**. See finding 1.
- **The clone's half-built hub teardown** presents the creation token kept in the run's store. No engine test drives it. Not raised as a finding: a mis-keyed token presents the zero proof, which the gate refuses, so a break leaves a residual hub and names it, and loses nothing.

**Findings**

1. **MEDIUM, design.** Location: `internal/fabricengine/destroy.go`, `branchDirtinessOf` and `branchOwnershipOf`.
   - **Summary:** the declarations a branch delete runs under now come from action fields the core sets: `DirtyUnlandedWork` with `LandedOn` for Remove's task branch, `DirtyUnlandedRemoteTip` for the teardown child and the remote-code sweep, `DirtyArchived` with `Tag` for discard and add. No test drives one of these deletes to a refusal through an exported verb.
   - **Why it matters:** a wrong mapping, such as a dropped `LandedOn` or a `Dirt` that falls back to `DirtyCheckedOut`, still passes every success-path flow test and would delete a branch holding unlanded work.
   - **Evidence:** `broadguards_test.go:38`, whose rows are Unwire, Reset and Remove over a worktree path only. `grep` finds no `CodeBranchKeptReason` or unlanded-kept assertion in any `internal/fabricengine/*_test.go`; the only "unlanded" hits are the discard success subtest at `broadflows_test.go:243–247`.
   - **Fix:** add a row to `TestDestructionGate_RefusesOrActsPerCheck`: Remove over a task branch holding a commit its parent lacks, asserting the branch is kept and `CodeBranchKeptReason` names the refusal.
2. **LOW, consistency.** Location: `internal/fabriccore/prune_test.go`, `TestPrune_AFailedPairDoesNotStopTheNext`.
   - **Summary:** this new top-level test pins one more case of the `Prune` rule's listing, which the table in `TestPruneEntries` in the same file already drives.
   - **Fix:** fold it into `TestPruneEntries` as a row with two candidates, the first one's failed outcome, and a `wantNext` column for the steps listed after it.

No loosened checks: the rewritten assertions in `TestPruneEntries`, `TestCleanupSweep`, `TestTeardownResult`, `TestRemoval` and `TestRemoteWarpSweep` are equal or tighter, and each replaced row still checks the behaviour its name states.

**Tool calls**
1. `grep` of `broadflows_test.go`, `broadguards_test.go` and `broadlocks_test.go` for test names and rollback tests: the manifest did not list the engine's broad tests.
2. Assertions inside the add, checkout and prune flow tests: needed to see what each one pins.
3. Teardown and reconcile assertions in `broadreconcile_test.go`, `broadlocks_test.go` and the Remove test: needed to confirm coverage of clone, reconcile, takeover and remove.
4. Clone and reconcile subtests in `broadreconcile_test.go`: needed to confirm reconcile recreation coverage and whether any clone teardown test exists.
5. `grep` across `internal` tests for kept-branch, remote-warp, settle and ended-teardown tests: needed to find any test of a branch-delete refusal.

No throwaway repositories were created.
