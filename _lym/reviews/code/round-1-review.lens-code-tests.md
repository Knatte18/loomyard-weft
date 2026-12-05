```yaml
lens: code-tests
outcome: reported
```

I reviewed the tests of the diff (code-tests lens) and found four test findings: one MEDIUM and three LOW. Every other critical behaviour already has a test that pins it.

**Critical behaviours and the test that pins each**

1. **Old arras entries in a hub's `profiles.yaml` are dropped so the file loads again** (the new `profiles-arras-dropped` reinterpretation).
   - `TestReinterpretArrasDropped` (`internal/runprofile/reinterpret_test.go:295`) pins the rewritten bytes and the flagged lines.
   - `TestLookup_ProfilesCarriesTheJacquardBlocksReinterpretationLast` (`internal/configreg/configreg_test.go:117`) pins its position in the order.
   - No test drives the full path: a hub file and template base still holding arras blocks, through `ReconcileHubWideAt`, to a file that loads. See finding 1.
2. **A seed naming `arras` is refused as an unknown recipe:** `TestValidateRecipe`, row "retired arras name" (`internal/shedrun/seed_test.go:182`).
3. **A batten start under a grouping project is always refused, now that the filing mark is gone:** `TestStartGuard_Refuse`, row `RunOfAGroupingProjectIsRefused`, plus `TestBeamLanding_ReachesWorktreeCreateSkip`, subtest `GroupingProjectWhoseRunIsOnRecordIsRefused`.
4. **Raddle-File ends the run's entry for every shape, the project shape included:** `TestRaddleFile`, subtest `EachShapeFilesOnceWithItsStepsInOrder` (`internal/loomshed/raddlefile_test.go:263`).
5. **Raddle-File claims its run status only when the entry holds another producer's status** (this was pinned only by the deleted family-filing subtest): `TheRowClaimsItsStatusOnlyUnderAnotherProducersStatus`, row `UnderAnotherProducersStatus` (`raddlefile_test.go:599`).
6. **A refused move of the dependencies on the run's entry leaves no filed entry and no decision record:** `TestFileRaddle`, subtest `ARepointTheBoardRefusesFilesNothing` (`internal/boardengine/raddlefile_test.go:361`).
7. **Open dependents move onto the filed sink parts** (the deleted family test also pinned this): `TestFileRaddle`, row `TasksShapeMovesOpenDependentsOntoTheSinkPartAndLeavesDoneOnes` (`raddlefile_test.go:119`).
8. **A null status on a project releases no members:** `TestSetStatusReleasingProject_OtherWritesReleaseNoMember` (`internal/boardengine/projectrelease_test.go:162`). The deleted null-write loop in `TestFileRaddle` held nothing beyond it.
9. **A stored record cannot be replaced while the entry's worktree stands, now with no project exemption:** `TestUpsertTaskWithRecord_Refusals`, rows `UnfiledProjectWorktreeStands` and `UnfiledProjectWeftLive`.
10. **The run lock allows only the Sketch change** (the family allowance is removed): the existing run-lock tests. The diff makes the lock stricter, so no new test is needed.
11. **The decision verbs refuse a call on a filed raddle run:** `TestDecisionCalls_RefusedOnAFiledRaddleRun` and `TestDecisionVerb_Refusals`, row "raddle run at Raddle-File after the filing".
12. **The raddle mode comes from `loom.raddle.auto_approve` alone:** `TestRaddleWrite`, subtest `RecordsTheModeAtTheFirstCallOnlyAndRaisesTheSessionAtEveryCall`.

**Findings**

1. **MEDIUM, class `design`, `internal/configsync/configsync_test.go:1168` and `internal/configsync/testdata/profiles-flat.yaml`**
   - **Summary:** no test now covers the full upgrade of a hub's profiles file that still holds arras entries.
   - **Evidence:** the diff removed the arras rows from `TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop` (lines 1189–1206 of the diff piece). It also stripped the arras blocks and `defaults.arras` from `profiles-flat.yaml`, a fixture that stands for the template as it was before the key move (`configsync_test.go:884`).
   - **Effect:** neither test now feeds an arras block through the follow and the new reinterpretation. The unit test checks only the rewritten bytes, never that the result loads under the profiles check. A break would leave `profiles.yaml` unloadable, and every run start on the hub would fail with it.
   - **Fix:** add a row to `TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop` with a tuned arras block that holds `loom.split` keys plus `defaults.arras`, and assert that the file loads with both dropped. Keep the fixture's arras content, or restore it.
2. **LOW, class `consistency`, `internal/boardengine/raddlefile_test.go:403`**
   - **Summary:** the new `TestClearProjectRunStatus` tests a function that no production code calls any more.
   - **Evidence:** a search for `ClearProjectRunStatus` finds only the definition at `raddlefile.go:350`, the doc line at `doc.go:455` and this test. Its one production caller, the Raddle-File `ClearStatus` seam, was removed.
   - **Fix:** drop the test along with the function.
3. **LOW, class `consistency`, `internal/loomshed/raddlefile_test.go:598`**
   - **Summary:** the `UnderTheRowsOwnStatus` row duplicates the tasks-shape row of `EachShapeFilesOnceWithItsStepsInOrder`.
   - **Evidence:** both rows use the same fixture: status producer `Raddle-File` (`raddlefile_test.go:91`), auto mode, tasks shape. Both expect the steps `commit, file, notify, end_entry` (lines 265 and 598).
   - **Fix:** keep only the `UnderAnotherProducersStatus` row, which can go into the shapes test.
4. **LOW, class `consistency`, `internal/battencli/childrecipe_test.go:31`**
   - **Summary:** the new `{"arras", false}` row checks the same unknown-name refusal as the existing `{"no-such-recipe", false}` row in the same table.
   - **Evidence:** `childRecipeSupported` lists only the admitted names (`wire.go:451`), so the two rows cover one behaviour.
   - **Fix:** drop the row. The seed-level row in `internal/shedrun/seed_test.go:182` already pins the goal's refusal of `arras`.

**Tool calls (2)**
1. `grep` of the Raddle-File subtests and their step lists in `internal/loomshed/raddlefile_test.go`: I needed the tests that already pin the step order and the status claim, and my context held only the diff hunks.
2. Read of `raddlefile_test.go` lines 263–290 and the fixture's default status producer: I needed to confirm that the shapes test and the new row duplicate each other.

I created no throwaway repositories.
