```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I name the test row that would fail if it broke, or report none.

**Behaviours and the tests that pin them**

- **DependencyAwait is Done at once** (no record, `ahead` before the plan, a settled record in either phase, mark cleared only after the plan): `TestDependencyAwait_Call_IsDoneAtOnce`. Tier1: `TestAheadAwait_OverRealHub` "no record, then an ahead verdict…" and "a later Dependency-Await on the settled record…".
- **Park mark written and committed once; re-committed when another row holds it**: `TestDependencyAwait_Call_ParksOnAPendingDependency`. Tier1 "a wait verdict parks with its mark committed once" reads the committed HEAD.
- **Order on the merge path** (clear committed alone before the merge, then the merged-tip commit, align, ahead_of clear, settle): `TestDependencyAwait_Call_MergesOnceNothingIsPending` checks seam counts at each commit.
- **Re-entry with a merged tip skips the merge, even while a dependency is pending**: `TestDependencyAwait_Call_ResumesAfterTheMerge`.
- **A merge reason ends Stuck; a merge error is returned**: `TestDependencyAwait_Call_MergeThatDoesNotRun`.
- **`ParsePlanAhead`**: `TestParsePlanAhead`.
- **`LastYield` rewritten on each Ahead-Check yield**: `TestAheadCheck_Call`, the yield rows.
- **Run-Shed treats a progress-record write as progress**: the subtest `ARewriteOfTheProgressRecordBetweenPassesKeepsTheChildRespawned` and `TestInnerRun_RespawnCapPassedUntilAheadCheckGivesItsWaitVerdict`.
- **battencli's `ChildProgress` closure** (absent worktree or record reads zero; reads `PlanAheadRecordPath`): no test. The seams test checks only that it is non-nil.
- **`MergeParent` success** (upstream tip, fast-forward, local parent left behind origin, merge record's merged tip): `TestAheadAwait_OverRealHub` "once the dependency lands…".
- **`MergeParent` keeps the earlier record's aligned tip and writes TaskBase, TaskHead, MergeCommit and UpToDate**: none.
- **`headAheadReason`, the three kinds**: `TestAheadAwait_RefusesAMergeOfTheTasksOwnWork`, one row per kind. Mixed kinds, merge commits and the owed record's own way-forward text: none.
- **`MergeParent`'s pre-merge clear, paused lock and resolver Stuck paths**: no test at this caller; the code is shared with Parent-Align.
- **`SetAlignedTip`**: `TestSetAlignedTip`.
- **`BranchPoint`**: `TestBranchPoint`, for the merged tip, no record, a record with no tip and a merge-base error. The unreadable-record row its doc comment claims is missing.
- **`pairMergeBase` reads `BranchPoint`**: tier1 "the branch point is the merged tip, which the capture check admits".
- **`gitFacts` reads `BranchPoint`** (the detached `lym drift capture-child` and a hand `lym drift capture`): none.
- **`aheadCheckGotoGuard` with `codeBranchHoldsOwnCommit`**: `TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit`. Three cases have none: an unreadable branch point, a head that holds merged upstream commits (should be admitted), and the arm's wiring into `settledGuard`.
- **The refusal of an unknown `phase` in `dependencyAwaitEntry`**: none.
- **`parentFailedPushWayForward` with its owed flag**: reached by the tier1 owed row. Only the prefix wording is asserted.
- **Recipe rows, numbers, `on_done`/`on_reroute`, shape, progress and past-approval**: `TestTapestryBlocks`, `TestEntryNumbers`, `TestRouting_ProgressAt`, the `wantProducerTable` shape test, `TestPastPlanApproval` and `TestNames`. The conformance minimal entry covers the registry entry.
- **Interrupt policies and report phases**: the existing meta tests (`interruptpolicy_test.go`, `interruptpolicy_meta_test.go`) over every row.

**Findings**

1. **BLOCKING · scope** · `internal/driftcli/wiring.go:133-134`
   The D3 acceptance criterion says Drift-Baseline's capture after the merge passes "through the detached child as well as in this process". No test drives `gitFacts` or `lym drift capture-child`.
   Evidence: `decision-record.md:161`; `_lym/landing/summary.md:79-81` admits the gap. The tier1 test calls only `pairMergeBase` and `CheckMainCapture` in process (`aheadawait_integration_test.go:288-297`).

2. **MEDIUM · design** · `internal/shedrecipe/entries_dependencyawait.go:65-68`
   The new refusal of an unknown `phase` names a way forward, but no test reaches it or asserts its message. PATTERN-refusal-way-forward requires a reaching test for a new refusal in a bound `internal/shed*` module.
   Evidence: the only use of `phase` in the package's tests is `conformance_test.go:35`, with a valid value.

3. **MEDIUM · design** · `internal/loomcli/settledguard.go:651`
   The Ahead-Check arm's wiring into the run's whole goto guard has no test. Removing `aheadCheckGotoGuard` from `composeGotoGuards` passes every test. The D2 criterion is "a goto to it after B's code branch holds a commit of its own is refused".
   Evidence: `finalizeguard_test.go:123-124` has whole-guard rows for Finalize and a settled review row only. The tier1 test builds the guard directly (`aheadawait_integration_test.go:407`).

4. **LOW · design** · `internal/loomcli/aheadwiring.go:517-548`
   Two guard cases are untested:
   - a branch point that cannot be read, which returns an error and so refuses the move;
   - the case the summary's design decision rests on: after the merge the head holds upstream commits the local parent lacks, and the guard admits because the branch point is the merged tip.

   Evidence: `aheadawait_integration_test.go:402-420` covers no merge and no read error.

5. **LOW · consistency** · `internal/landingshed/parentmerge_test.go:252`
   `TestBranchPoint`'s doc comment says "An unreadable record is an error", but no row writes an unreadable record. That error path, which differs from `taskMergeBase`'s fallback, is unpinned.
   Evidence: the rows at `parentmerge_test.go:266-269`.

6. **LOW · design** · `internal/landingshed/parentmerge.go:112-120`
   Nothing asserts the merge record `MergeParent` writes beyond `MergedTip`. Untested: carrying the earlier record's `AlignedTip`, and `TaskBase`, `TaskHead`, `MergeCommit` and `UpToDate`.
   Evidence: `aheadawait_integration_test.go:267-269` checks only `MergedTip` and `AlignedTip`, after `SetAlignedTip` has rewritten the aligned tip.

7. **LOW · design** · `internal/landingshed/parentmerge.go:133-178`
   The refusal tests use one kind of commit per row. None covers a mixed set (own plus parent-held), a merge commit, or the owed row's way-forward text taken from the failed-push record.
   Evidence: `aheadawait_integration_test.go:329-358`, where the owed row asserts only "forked from the owed landing" and "lym loom resume".

8. **LOW · design** · `internal/battencli/wire.go:1380-1396`
   The `ChildProgress` wiring has no test: an absent worktree, an absent record, or the path it reads. A wrong path would leave Run-Shed's respawn cap stopping a yielding Ahead-Check.
   Evidence: `wire_seams_test.go` lists the seam only for its nil check.

**Tool calls**

1. Read the respawn harness in `innerrun_respawncap_test.go` (lines 20-70) and grepped the shedrecipe tests for a `phase` row, the loomcli tests for guard composition, and the meta tests for interrupt policies. My context held only the diff's hunks of these tests.
2. Grepped `finalizeguard_test.go` for `settledGuard` rows and the shedrecipe tests for a DependencyAwait phase-refusal test, to confirm the gaps in findings 2 and 3.
