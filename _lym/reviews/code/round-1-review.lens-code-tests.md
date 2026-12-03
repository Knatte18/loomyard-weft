```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests that one broad test could hold.

**Per critical behaviour, the test that pins it**
1. **`CatchUp` skips a run that is owned here, ahead and detached, lists it as `Detached` and `OwnedHere`, and still pushes the others.** Pinned by the `TestCatchUp` row `ARunAheadWithADetachedCodeWorktreeIsReportedUnpushedAndTheOthersArePushed` (`internal/dobbyengine/catchup_test.go:146`).
2. **A real hub catch-up with one pair's code worktree detached by hand returns nil, pushes the other pair and leaves the detached pair's origin tip alone.** This is the fixed bug. Pinned by `TestHubCatchUp/A_pair_whose_code_worktree_is_detached_by_hand_is_left_unpushed_and_fails_nothing` (`internal/battencli/catchup_integration_test.go:69`). It drives `readRunForCatchUp` → `ReadDetachState` through real git. The summary says it fails on the pre-fix code.
3. **After such a catch-up the dobby schedules the run's pass and records no catch-up wait.** Scheduling is held while the catch-up is owed, so this is the critical one. Pinned by `TestRun_CatchUp/a run left unpushed for a detached code worktree is noticed once and scheduling goes on` (`internal/dobbyengine/loop_catchup_test.go:352`), through its `spawnsOf("r1")` and `stateRecord().CatchUp == nil` assertions.
4. **A detach lym made itself (marker present) still reads not-Detached, so the catch-up pushes it and leaves its code side owed to the pusher.** Pinned by: none. A change to `run.Detached = state.Detached && !state.Marker` (`internal/battencli/catchup.go:276`) that dropped `!state.Marker` would pass every test in the range. Such a run's records side would then silently go unpushed on every catch-up, and no pusher would start.
5. **The notice goes out once while later catch-ups keep listing the run.** Pinned by the same `TestRun_CatchUp` case, in its second tick (`loop_catchup_test.go:373-377`).
6. **The notice goes out again after the run stops being listed and is detached later.** Pinned by: none. This is not critical (the effect is notice wording or frequency only), so it is no finding.

**Narrow-test check:** I found none to flag.
- The engine row in `TestCatchUp` and the integration subtest pin different layers: the engine decision, and the real `ReadDetachState` wiring.
- The new `TestRun_CatchUp` case asserts `len(pushes) == 0`, which the `TestCatchUp` row already holds. The case's own subject is the notice and the scheduling, so this overlap is a single shared assertion, not a redundant test.
- Each new test is a row or subtest of an existing broad test.

**Findings**
- **MEDIUM, design.** `internal/battencli/catchup.go:276` (`readRunForCatchUp`). No test pins that a pair with a detach marker (lym's own detach) still reads not-Detached and is pushed by the catch-up. Dropping `!state.Marker` would leave such runs' records unpushed with no pusher started. The only new integration subtest detaches by hand (`internal/battencli/catchup_integration_test.go:77`), and a grep for `WriteDetachMarker` across the battencli and pairteardown tests finds nothing. Fix: add a marker-case row beside the hand-detach subtest in `TestHubCatchUp`, asserting that the marked pair's records reach origin.

Tool calls:
1. Grepped the battencli catch-up tests and the battencli/pairteardown tests for detach markers, to check whether an existing test pins the marker case. My context held only the new subtest.

No throwaway repositories were created.
