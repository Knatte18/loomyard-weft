```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points and added entries that ask for it (lens code-scope).

**Decisions**

Goal points of the board entry:
- **G1**: trim the C2 tables (push, pull, replay, Bolt, failed-push record, origin judge and targets, ended runs, records reads).
- **G2**: trim the C3 tables (merge, landing, removal, teardown, takeover, anchor).
- **G3**: `TestPlanBoltSquash`, `TestCheckSquashedChain`, `TestBoltSquashRule` and `TestRealignVerdict` keep their names.
- **G4**: one row per outcome that guards a risk, and the package's cut is whole.
- **G5**: no production symbol is added.

`Added after Discussion` entries:
- **A1**: approval, and the wait for the fault study.
- **A2**: ten parts, with C2 and C3 as one.
- **A3**: the two additions to D2, which also stand in the board entry, and up to 3 measurement calls.

**Changes, and the decision each traces to**

| Change | Traces to |
|---|---|
| pull, boltpull, replay, pushside, pushowed, pushlock, seedpush, resetremote and rewrite tests | G1, G4 |
| boltsquash, boltsquashday, boltstage and boltrealign tests, `TestSquashTrailer` gone | G1, G4 |
| failedpush tests | G1, G4; `TestMergeFailedPush` kept under A3 |
| originjudge, origintargets, originmoves, originended, endedrun and recordsreads tests | G1, G4 |
| merge, mergeflow, integrate, landingreads, handover, parenttips and commitguard tests, `TestMergeRecord` and `TestMergeReasons` gone | G2, G4 |
| removal, teardownchild, teardownjob, teardownlock, cleanup, prune, remotewarp, remoteleftover, droplocal, detachrestore, taskbranchdiscard, taskpatch and ownerarchive tests | G2, G4 |
| takeover, anchor, anchorchange and anchormove tests | G2, G4 |
| Flow and verdict tables merged into one | G4 |
| `mergereasons.go` comment | Forced: it named the deleted `TestMergeReasons` |

No change is untraced, and every changed file is in `internal/fabriccore`.

**Decisions, and what builds each**
- **G1, G2:** built by the rows above.
- **G3:** met. No removed top-level test is one of the four.
- **G4:** built.
  - All 15 rules on D7's one-table list still have a test here, and `ReadOriginForVerdict`, `CodeTipReadKept` and `TakeoverSlugs` have none, as D7 asks.
  - The kept tests that neither the record nor the change description names all sit in files this diff does not touch.
- **G5:** met. The only production edit is the comment.
- **A1, A2:** process decisions. The diff holds C2 and C3 together, as A2 asks.
- **A3:** built in part, see finding 1. The added risk is applied to `TestMergeFailedPush` and `TestTeardownResult`.

The entry estimates about 650 changed lines and the diff has 425 insertions and 2,159 deletions. I file nothing on that, since the extra lines are deletions inside the named tables.

**Findings**

1. **LOW, class `scope`**, `internal/fabriccore/parenttips_test.go:13`
   - **Summary:** the whole ParentTips table is gone, and the change description neither says so nor names what covers the rule.
   - **Evidence:** the base file held `ParentTipsRule` rows and five `ParentTipsVerdict` rows (no upstream, equal, behind, ahead, diverged), at base lines 56 to 91. The kept file tests only the fast-forward flow. No test file in the repository names either function.
   - **Decision:** D7 keeps only the rows that reset code, so the cut itself is asked for. A3 wins over D7 and wants the kept cover named, or a row added to an existing flow.
   - **Why not higher:** `MergeRule` still refuses a diverged target and fast-forwards a behind one, and both rows are kept (`mergeflow_test.go`, `ADivergedSideIsRefused` and `ABehindSideIsFastForwarded`). Tests over real git do call `ReadParentTips`, such as `internal/landingshed/finalize_integration_test.go:92`. I did not check which relations they reach.
   - **Fix:** name the removed table and its cover in the description. If nothing kept reaches the ahead and diverged answers, add an assertion to an existing flow.

2. **LOW, class `consistency`**, `_lym/landing/summary.md:45`
   - **Summary:** the list of functions that "no longer have a unit test in this package" is incomplete.
   - **Evidence:** a comparison of the base and current test files shows these also lost their last direct mention, and the description names none of them:
     - `ParentTipsRule`, `ParentTipsVerdict`, `MergeEndedEntries`, `WithoutRemovedPairs`, `OwedBy`, `BranchStopReads`
     - `OriginOnlyTags`, `ClaimedAsideSlug`, `FailedPushNotice`, `NotConflictedText`, `BoltFetchFailedDetail`, `BoltDirtyDetail`
     - `EmptyMarkerMessage`, `MoveRecordWayForward`, `StartingMoveStop`, `UpstreamAnchorStopWords`, `DropLocalAnchorChangeMessage`, `UnaccountedMoveChangesMessage`
   - **Limit:** the search was by name, so a kept test may still reach one through another function. I left out the ones I know are reached that way, such as `PushStep` and `IsOwedClass`.
   - **Fix:** complete the list, or word it as examples. `MergeEndedEntries` and `WithoutRemovedPairs` can name their cover: `internal/boardengine/originreconcileflow_test.go` checks the ended entries and that a removed pair's branches are not reported.

Outside my lens: `summary.md:39` says no row covers only one side being up to date. The `Committed` row of `TestMergeFlows` has a staged code side beside an up-to-date records side, and it expects `AlreadyUpToDate` false.

**Tool calls (6)**
1. Decision record: my context held only a summary of its goal and added entries.
2. Diff stat, the `mergereasons.go` hunk, removed test functions and D7's listed rules: the exact lists were not in context.
3. Kept tests that neither the record nor the description names: not checked before.
4. Commit messages and board entry: only summarised in context.
5. Rules whose last test mention was removed, with the base bodies of the originended and parenttips tests: base files not in context.
6. Real-git tests that reach parent tips and ended entries: these are outside the package and had not been read.

I created no throwaway repository and changed no files.
