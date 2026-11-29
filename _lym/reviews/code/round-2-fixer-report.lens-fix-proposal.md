```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (F1 cut steps, F11 comment).

1. **MEDIUM**. Changed text: the comment above `TestTakeOverRun` in `internal/fabricengine/takeoverrun_integration_test.go` (F11, fixed as proposed).
   - The proposed list is incomplete. The row `APauseHoldsTheTakeover...` calls `fabricengine.PassingPauseGateForTest`, which installs a third process-global seam through `pauserecord.InstallGate`.
   - Evidence: `internal/fabricengine/export_test.go:1159`, and `internal/pauserecord/hold.go:334-337` ("InstallGate stores g as the process's network gate").
   - F11 requires the comment to name all the process-global state, so it should name the pause gate too.

2. **MEDIUM**. Changed text: the deletion of `TestMergeVerbs_ForeignMergeState_EverySideAndShapeRefuses`, its commit-message holder line, and F1 step 4.
   - Some rules it guarded now have no test, against F1's condition that no rule guarded by no other test is dropped.
   - `internal/fabricengine/mergelifecycle.go:49-50` maps `MergeStopForeign` to `*ErrForeignMergeState` for continue, abort and the stage verbs. No remaining test reaches it.
   - The remaining `ErrForeignMergeState` assertions are `mergelock_integration_test.go:250` (`Merge`, which maps in `merge.go:146`), `mergesiblings_integration_test.go:232` (`Commit`) and the pinned error string. A grep of the test files found no `fabriccli` scenario for it.
   - `MergeInProgress()` returning `(false, nil)` over foreign git state is also asserted nowhere now. The other `MergeInProgress()` calls in tests have no foreign state.
   - The named holders (core flow rows and `TestMidMerge_ForeignState_EverySideAndShape`) cover neither point.
   - A cheap restore is two assertions in the `TestMidMerge_ForeignState_EverySideAndShape` rows: `MergeAbort` returns `*ErrForeignMergeState`, and `MergeInProgress` is false. The net line count has room (the range is at -53).

I built no case against the other proposals I checked. `WriteHandOverMark` is a sound replacement for the hand-written mark. The `RemoveWithForce` rule is held by the `removal_test.go:57` row `ABlockedPairIsRefusedUnderForce`. The `ErrMergeInRequired` holder in `fabriccli` does assert the unchanged heads.

Tool calls (5):
- grep of `export_test.go` and `newPairFixture`: the takeover test's seam helpers were not in context.
- grep of `MergeInProgress()` and `MergeStopForeign`: the remaining holders and the engine mapping were not in context.
- grep of `removal_test.go` and the `fabriccli` scenario: I had not seen the two named holders.
- grep of `ErrForeignMergeState` and `InstallGate`: test holders across packages and the gate's scope were not in context.
- grep of the force and merge rows in `removal_test.go`: the force-over-merge row needed reading.
