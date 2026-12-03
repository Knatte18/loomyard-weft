```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it.

**Per critical behaviour, the test that pins it:**
1. A pair on a colleague's branch has its own records tip archived and its own local branches deleted. Pinned by the `TestRemoval` row `APairOnAColleaguesBranchAlsoArchivesAndDeletesItsOwnBranches` (internal/fabriccore/removal_test.go:314) and by `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown/AfterACheckoutOfAColleaguesBranch` (internal/fabricengine/broadflows_test.go:219).
2. A tip the removal's own archive already took is not tagged twice. Pinned by `TestRemoval/AnOwnRecordsTipTheArchiveTookIsNotTaggedTwice` (removal_test.go:316).
3. The colleague's branch is never deleted on origin. Pinned by `AfterACheckoutOfAColleaguesBranch` (broadflows_test.go:262), and in the rule by the row's `DeleteTaskOnOrigin=false` (removal_test.go:288).
4. The slug's own branches are deleted on origin through the follow-up job. Pinned by `AfterACheckoutOfAColleaguesBranch` (broadflows_test.go:252-260) and by the `Then` job asserted in removal_test.go:289-292.
5. A failed archive of the own records tip ends the removal before any own-branch delete (loss safety). **None.** The only failed-tag row, `AFailedTagEndsBeforeAnyRemoval` (removal_test.go:357), covers the main archive tag. The new branch at removal.go:345 (`!done && last.Action.Kind == ActionTag`) has no row.
6. The own local code branch with unlanded work is kept by the destructive gate, and `OwnBranchKeptReason` names why. **None.** No row fails `ref_delete code pair`. `ARefusedTaskBranchIsKeptAndTheSeamStillCalled` (removal_test.go:339) covers only the main task branch.
7. The hand-over leaves the parent alone when another run's landing sits beyond the upstream. The rule is pinned by `TestHandOverFlows/AnotherRunsLandingThePairMergedInIsLeftAlone` (handover_test.go:140), which injects `OtherLandings` directly. The engine read that fills it is **not pinned**: `readParentAhead`'s first-parent log over `Upstream..Tip` and its filter by `h.req.Slug` (internal/fabricengine/handover.go:297-303). `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver` (broadmerge_test.go:67, hand-over at :268-338) has no case with another run's unpushed landing.
8. `OtherRunLandings` trailer filtering. Pinned by `TestOtherRunLandings` (landingreads_test.go:73). It is a tier0 test of an exported fabriccore function. The public-surface test injects the facts and does not cover it, so it is not redundant.
9. The follow-up job runs only after the main job succeeds, and its failures are reported and kept in the pending record. Not pinned, but not critical: when the follow-up does not run, origin branches are left in place and no data is lost. No finding.
10. `RepoHandles` sharing within a listing. Not pinned, but not critical: it is a performance change and refs are still read afresh. No finding.

**Findings:**

- **MEDIUM**, class `design`
  - Location: internal/fabriccore/removal.go:345 (test: internal/fabriccore/removal_test.go:357)
  - Summary: No test catches a break of "a failed archive of the slug's own records tip ends the removal before its own records and code branches are deleted". That guards loss of the records tip. A cheap `TestRemoval` row is missing: `checkedOut(ownTip)` with `fails: ["tag records archive/pair/"+ownTip+" "+ownTip]`, wanting the trace to end at that tag with `wantEnded` set.
  - Evidence: removal.go:343-348; removal_test.go:357 is the only failed-tag row, for the main archive.
- **MEDIUM**, class `design`
  - Location: internal/fabriccore/removal.go:404-409 (test: internal/fabriccore/removal_test.go:339)
  - Summary: No test catches a break of "the slug's own local code branch goes through the unlanded-work gate and is kept, with `OwnBranchKeptReason` set". That guards loss of unlanded commits. A `TestRemoval` row is missing: `checkedOut(ownTip)` with `fails: ["ref_delete code pair"]`, wanting the seam still called and `OwnBranchKeptReason` filled, beside `ARefusedTaskBranchIsKeptAndTheSeamStillCalled`.
  - Evidence: removal.go:404-409 (`Dirt: DirtyUnlandedWork`); removal.go:493-503 (`OwnBranchKeptReason`).
- **MEDIUM**, class `design`
  - Location: internal/fabricengine/handover.go:297-303 (test: internal/fabricengine/broadmerge_test.go:268)
  - Summary: No test catches a break of the engine read behind the landing-loss fix. If the first-parent log range or the slug filter in `readParentAhead` were wrong, the parent would again be reset off another run's unpushed landing. `TestHandOverFlows` injects `OtherLandings`, so only the rule is pinned. The broad test is the place to add it: a row in `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver`'s hand-over part, where the parent holds another run's landing commit (broadmerge_test.go:28 already builds the trailer) and the pair has merged the parent in. It should assert the parent tip is kept after `HandOverTips`.
  - Evidence: handover.go:297-303; handover_test.go:140-142; broadmerge_test.go:268-283.

No narrow-test redundancy found. The two new `TestRemoval` rows and the new `TestHandOverFlows` row are rows in existing table tests, and `AfterACheckoutOfAColleaguesBranch` is a subtest of the existing broad remove flow. The switch to `reflect.DeepEqual` in removal_test.go:385 keeps the exact comparison, since it compares the pointed-to job, so it loosens nothing.

No throwaway repositories created.

Tool calls:
1. grep of the test files for `RepoHandles`, `Then`, `OwnBranch`, `OtherLandings` and the `TestRemoval` failure rows: my context lacked the full `TestRemoval` row list and which tests reference the new symbols.
