```yaml
lens: fix-consistency
outcome: reported
```

Task: check the `TestMoveAccountVerb` change set for consistency with its surroundings.

no findings

- The old test name `TestMoveAccountVerb_LeavesTheOrchAloneWhileTheStartingProcessStillRuns` survives nowhere in the repository outside `_lym` and `.lym`, so no comment, doc or filter refers to a name that no longer exists.
- The integration test `TestMoveAccountVerb_RelaunchesOnlyOnceTheStartingProcessHasExited` still reads as a sibling of `TestMoveAccountVerb`.
- It covers the real-process wait without `--on-failed-check`, so the new row 2 doesn't duplicate it.
- The flag constants and the `still runs` message in `moveaccount.go` match the new test's use of them.
- `checkResumedOntoRenewedRun` is passed the literal `"new-guid"` for the strand, the value the harness's starter returns. `TestMoveAccount` takes it from `report.Strand`. This is not a finding because the helper also checks state, removals and spawns.

Tool calls:
1. grep for the old test name across the worktree, excluding `.git`, `_lym` and `.lym`. My context didn't cover the rest of the repository.

No throwaway repositories created.
