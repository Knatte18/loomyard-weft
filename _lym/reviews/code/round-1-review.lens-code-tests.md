```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, find the test that pins it, and find narrow tests or duplicate coverage the diff adds.

**Per critical behaviour: the test that pins it**

- **A failed pair or a failed board commit or push makes reconcile exit non-zero with the envelope kept:**
  - The decision is pinned by `TestReconcileReport` (rows `ARejectedBoardCommitFailsTheVerb`, `ARejectedBoardPushFailsTheVerb`, `AFailedPairTakesPrecedenceOverAFailedHeal`).
  - No test now drives `runReconcile` down its failure path: the `if failure != nil { return errWithRecordFields(...) }` branch at `internal/fabriccli/fabric.go` after `reconcileReport`.
  - So nothing would catch the verb printing `ok:true` with exit 0 for a failed repair or a failed board push. The removed rows said "The exit-code assertion is the point of these rows".
- **Merge envelope: conflict versus hard failure ("conflicts" against "unresolved") and its exit codes:** pinned by `TestWriteMergeEnvelope` and by `TestCommand_MergeScenario` step `MergeInConflictIsStagedAndConcluded` (via `requireContinueRefused`).
- **merge-stage stages nothing when one path in the call is not conflicted, so a merge is never left half-resolved:** pinned by `MergeInConflictIsStagedAndConcluded` (the `git diff --diff-filter=U` check leaves `flow-b.txt` alone).
- **merge --abort restores HEAD:** pinned by `MergeAbortRestoresTheParkedMerge`.
- **A merge that would conflict aborts itself and leaves both sides of the target pair unchanged:** pinned by `MergeIntoATargetPairSquashesOrSelfAborts`.
- **The hub pull releases the parent lock afterwards (a leak would block later runs):** pinned by `TestCommand_PullHub`'s `store.List()` check on the released and dirty-prime steps. The cancelled step is not checked, and the base did not check it either.
- **A checkout with origin unreachable refuses and creates no fork or local weft branch:** pinned by `TestCommand_AdoptRemoteWeftScenario` step `CheckoutRefusesUnreachableOrigin`.
- **A failing seam never fails a clone or a pull:** pinned by `TestWorktreeSeam_CloneAndPullVerbs`, in the clone-verb subtest and the pull subtest.
- **Reconcile's hub-wide heal is committed (data reaches the board):** pinned by `TestCommand_CloneAndReconcileOverAClonedHub` step `ReconcileLeavesAMissingWarpBindingUnrecorded` (template base tracked again, key kept). The prime seed is pinned by `addreconcile_integration_test.go` `ReconcileFromAPairAtAnotherAnchor`.

**Findings**

1. **MEDIUM, design.** Location: `internal/fabriccli/fabric.go`, `runReconcile`'s `failure != nil` branch.
   - Summary: the verb's non-zero exit for a failed pair or a failed board commit or push is pinned by no test. Only `reconcileReport`'s return value is tested; the old tier1 rows (`ReconcileReportsAFailedPairAsAFailure`, `RejectedCommitFailsTheHealedConfig`, `RejectedPushFailsTheHealedConfig`) pinned the exit code and are gone.
   - Evidence: the deleted rows in `cli_test.go` and `hubmutation_integration_test.go` (diff piece 003, lines 303–357; piece 004, lines 235–298). In the new `fabric.go`, `runReconcile` ends `envelope, failure := reconcileReport(...); if failure != nil {...}`.
   - Fix: drive `runReconcile` once on a failure path, for example a tier0 or tier1 row whose pair or heal fails, asserting exit 1 with "pairs" kept. Alternatively, make the verb's exit decision part of a function the tier0 table already drives.
2. **LOW, consistency.** Location: `internal/fabriccli/verbdecisions_test.go`, `TestWebsterInFlightWarnings` row `AFinishedWebsterRunIsNotInFlight`.
   - Summary: the row re-tests Webster's finished-outcome rule, which `websterengine`'s `TestRunInFlight` already covers. The only fabriccli logic it reaches is the `!inFlight` return, and the in-flight rows already reach the same branch.
   - Evidence: `internal/websterengine/inflight_test.go:16`, `TestRunInFlight`; `verbdecisions_test.go` lines 270 and 309.
   - Fix: drop the row, since `TestRunInFlight` holds it.
3. **NIT, consistency.** Location: `internal/fabriccli/verbdecisions_test.go`, `TestReconcileReport` row `ABoardStartedFromTheTemplateWarnsNamingItsFile`.
   - Summary: the expected warning builds its path through `configengine.ConfigFile(boltDir, "board")`, the same helper the code under test uses, instead of the literal `/hub/records/...` path.
   - Evidence: diff piece 006, line 72; `fabric.go` `reconcileReport` (`configengine.ConfigFile(boltDir, result.Module)`).
   - Fix: write the expected path as a literal.

I found no narrow tests the diff adds that one existing broad test could hold. The four new tier0 functions each cover a distinct function, and `mergeInChecksInFlight` is already a column in `TestWriteMergeEnvelope`.

Tool calls:
- One grep of the `weaverengine` and `websterengine` tests for `ActiveOrSetting` and `RunInFlight` coverage. My context did not show those packages' tests, and I needed them to judge whether the new rows duplicate them.

I created no throwaway repositories.
