```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **A spawned tackler's strand ends once its verdict is read** (the bug the board entry names, where a finished tackler's strand stays live): pinned. `TestTacklerCall_SpawnPath` has verdict rows, among them "fresh stop records the attempt before the start and concludes the verdict". The new assertion that no started strand is still live fails on those rows without the fix: `Start` marks `guid-1` live and nothing else deletes it. Evidence: `internal/sheddriver/tackler_test.go:74-78`, `:112-115`, `:429-431`.
2. **A tackler re-attached after a timeout extension has its strand ended once its verdict is read** (the `StopStrand` swap inside the `concludeWait` loop): pinned twice.
   - The `TestTacklerCall_SpawnPath` re-attach rows ("timeout over a paused window…", "…usage-limit wait…", "a codex model choice re-attaches…") end with `guid-1` still live unless the stop runs. Evidence: `tackler_test.go:90-94`, `:316-362`, `:429`.
   - The `TestTacklerCall_Rerun` attach rows expect `wantStopped` to be `old-guid` or `marker-guid`. Evidence: `tackler_test.go:560`, `:606-607`, `:619-620`, `:637-638`, `:650-651`, `:740-742`.
3. **A re-run that finds the verdict already on disk ends the attempt's strand** (the `settleExisting` branch): pinned by the `TestTacklerCall_Rerun` row "verdict on disk is returned with no start and its strand ended", which expects `old-guid` to be stopped. Evidence: `tackler_test.go:546-550`, `:740-742`, and `internal/sheddriver/tackler.go:158-159`.
4. **The failure paths still stop the strand** (timeout, API error, unreadable usage-limit wait): pinned. The `live` assertion on the `TestTacklerCall_SpawnPath` failure rows fails if a started strand is left open. Evidence: `tackler_test.go:332-344`, `:364-371`, `:429`.
5. **A failed stop after a verdict is logged and the verdict stands** (`stopAndConclude`'s error branch): no test, since the fake's `StopStrand` and `Stop` never fail. Evidence: `tackler_test.go:90-94`, `:112-115`, and `tackler.go:396-401`. This raises no finding: the branch keeps a valid verdict rather than turning it into a hand-back. That loses no data and corrupts no record or run state, so it is a single branch, and a missing test for one is no finding.

**Narrow tests the diff adds:** none. The diff adds no test function. It changes rows of the two existing tables and adds one assertion to `TestTacklerCall_SpawnPath`.

**Findings:** none under this lens.

Outside this lens: removing the `runStops`/`wantStops` exact count drops the "exactly once" check (`tackler_test.go:426-431`, previously `:152-153` of the diff), and no commit carries a `Loosened-Check:` trailer. That falls under the rubric's loosened-check rule, which the handler covers.

No tool calls were made. No throwaway repositories were created.
