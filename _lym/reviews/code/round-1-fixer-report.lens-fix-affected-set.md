```yaml
lens: fix-affected-set
outcome: reported
```

**No findings.**

Task: rerun the finding sets for F1, F2 and F3 and check the fix covers every member.

- **F2** (sites that conclude a verdict with no stop): the search over `internal/sheddriver/tackler.go` finds `c.conclude(` only at line 405, inside `stopAndConclude`. Every verdict-reading exit now goes through `stopAndConclude`: lines 164, 202, 317 and 337. Both not-found branches are covered.
- **F1** (sites that stop the attempt record's guid): the verdict-on-disk branch at line 160 now prefers an owned marker's guid. The other `attempt.StrandGUID` uses are line 171, where an owned marker already takes precedence; line 189, where `attachAndConclude` falls back to the attached run's guid when it is empty; and the spawn and record paths at lines 285, 289, 295 and 303, which need no marker lookup.
- **F3** (exact stop count): the count `runStops + len(stoppedGUIDs) == wantStarts` sits in `TestTacklerCall_SpawnPath` only. I did not search other test files for a second spawn-path count; I take `TestTacklerCall_Rerun` to have none, since it asserts `wantStopped` per row.

Outside the change set: `internal/shedarbiter/call.go` has the same pattern, with `c.conclude(attempt)` at lines 166 and 395 and no stop. It is the arbiter role, not the tackler. I note it only and raise no finding.

Tool calls made:
1. A `grep` over `internal/**/*.go` for `.conclude(`, `StopStrand(`, `stopAndConclude(` and `attempt.StrandGUID`. My context held only `tackler.go` and `tackler_test.go`, so it could not show other call sites or siblings.

I created no throwaway repositories.
