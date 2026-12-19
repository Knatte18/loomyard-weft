```yaml
lens: code-scope
outcome: reported
```

The code-scope lens found no findings: every goal point and the one added decision has a change that builds it, and every change traces to one.

**Decisions**
- G1: fold `TestFabricVerbsRegenerateHubWorkspace`, `TestRegenerateHubWorkspace_WritesTheBuiltFiles`, `TestCloneReset_CountsTheEditorFilesAsLyms` and `TestMenuScenario` into flows that build each hub once.
- G2: fold the per-step pairs of `TestSpawnScenario` and `TestSpawnAnchoredScenario` the same way.
- G3: keep every rule the deleted tests checked, as a row or a step.
- G4: lower the package's cost baseline to what the folded tests start.
- G5 (Measure): state processes, git calls and top-level tests before and after in the change description, from the gate's cost figures.
- A1 (Added after Discussion): one more tier2 run after b519421ae on the same host as the before figures, with the after figures read from the gate report.

**Changes, each with the decision it traces to**
- C1, `workspacefile_integration_test.go:137-362`: the three workspace tests become the ordered steps of `TestFabricVerbsRegenerateTheWorkspaceFiles` over one `CopyHub`. Traces to G1 and G3. The new `writePrimeSettings` helper at `:126` is forced by the fold.
- C2, removal of `anchorChangeTemplate` (diff 002 lines 19-26): the anchor step now commits `sub/.keep` on the `b-task` pair (`:286`). Traces to G1, since a template copy is a hub build per check.
- C3, `checkCloneResetCountsTheEditorFiles` becomes the flow's last subtest (`:361`, `:367`). Traces to G1.
- C4, `spawn_scenario_integration_test.go`: every task and beam step runs on the one pair `shared-pair`. The edits to the check functions follow from this: the `AddPair` calls are dropped and each resets the state it asserts on. Those edits are `spawn_clean_integration_test.go:90-172` and `spawn_hub_integration_test.go:296`, `:390`, `:484`. Traces to G2, and the per-check resets to G3. The step reorder is forced by the shared pair.
- C5, `TestSpawnAnchoredScenario` becomes the `SubdirectoryAnchor` group of `TestSpawnScenario` (`spawn_scenario_integration_test.go:490-521`). Traces to G2, which names that test. That test had only one pair of its own, so the merge cuts a top-level test rather than pairs. That counts towards G5's top-level count, so it is in scope.
- C6, `spawn_hub_integration_test.go:454`: the cleanup of the child forked from the beam uses `RemoveLocal` instead of `Remove`. Traces to G5's aim of a clear drop in processes and git calls. It is a cost cut, not a fold, but the Measure section asks for exactly that drop, so it is not unrequested scope.
- C7, `menu_test.go:62-68` and `:99-206`: `addChildWorktree` loses its `withLym` flag and its cleanup, and the steps reuse the `child` and `anchored` worktrees. The `CodeLauncher` swap moves to the test level. Traces to G1.
- C8, `menu_test.go:158`, `:200-205`: an exact-output check in "excludes main", plus launched-path and board-title checks in "numeric selection". Forced by C7 and G3: once "excludes main" reads `q`, the launch rule is held only by "numeric selection", which now asserts it more tightly.
- C9, the file headers and doc comments updated in all five files. Forced by C1, C4, C5 and C7.

**Decisions, each with the changes that build it**
- G1: C1, C2, C3, C7.
- G2: C4, C5.
- G3: C1, C4 and C8 by intent. Whether each rule is actually kept, assertion by assertion, is for the correctness lens and the handler.
- G4: no change in the diff, and correctly so. The rule in `pattern/PATTERN-test-speed.md` says a landing lowers a baseline the package now beats, so nothing in the diff can lower it. A search of the tracked yaml and json files found no baseline for `internal/ideengine`, only research data. The change description says the baseline follows the package down when the change lands. Whether that wording satisfies the Goal's item is for the handler's focus check.
- G5: no diff hunk; it is built in `_lym/landing/summary.md` with its table of 1073/1073/11 before and 597/597/8 after. The before row matches the tier2 baseline counts in `lym gate report` and the after row matches its latest figures. The top-level counts of 11 and 8 match my count of `func Test` lines without `TestMain`, at the merge base and now.
- A1: the passing tier2 run (call `1797711417015425040-1978613`) started at 21:16:59 on septim, after b519421ae was committed at 21:15:51. Its counts are the 597 figures quoted. Whether it ran with `--host farm` on the same host as the before figures is left to the handler: the report does not show which host the baseline counts came from. That is a measurement question, not a scope gap, so I raise nothing.

Neither commit in the range carries a `Pattern-Departure:` trailer, and none was needed.

Tool calls:
1. `git grep` of the tracked yaml and json files for `internal/ideengine`, plus the trailers of the range's commits. My context lacked whether a tracked baseline file exists for G4 and whether any departure trailer is present.

No throwaway repository was created.
