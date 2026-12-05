```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1/F2 change in `awaitParentBeforeLaunch` and the F3 change in `Disarm`, `stillLoadedAfterGrace` and `Flow.disarm`.

**Findings**

1. LOW — `internal/kwinplace/flow.go`, the `ErrScriptMissedWindow` warning text says "so the placement after the launch moves it".
   - `Flow.disarm` also runs at the end of `Place` when the window never showed. The `AWindowThatNeverShowsUnloadsTheScriptOnceAtTheEnd` row in `TestFlow_PlaceDisarmsTheArmedScript` pins that path.
   - On that path `awaitWindow` has already failed, so there is no later placement and the claim is false.
   - The fix is to drop the clause, or word it to hold in both cases.

2. LOW — `internal/kwinplace/arm.go`, the deadline clamp `limit.Add(-armScriptLockWait)`.
   - The clamp reserves only one `armScriptLockWait` (5s). The follow-up `Query` and `f.Arm` each wait up to `armScriptLockWait` for the script lock.
   - With 7s of budget and an instant first query, the wait runs up to 2s. A slow re-query can then use the whole reserve and leave `Arm` with a spent ctx.
   - That `Arm` error is returned and logged, not silent, so it is no wrong result. It follows the reviewer's proposed numbers.
   - The two new branches, the clamp and the skip when no time is left, have no test row. By the rubric that is not a finding.

**Checked and holding**

- `awaitParentBeforeLaunch`:
  - **Wait gives up** (no ctx error): it logs, re-queries with `after=f.now()` (a fresh query, not a cached report), and returns the fresh snapshot and places.
  - **ctx expires during the wait:** it returns the wrapped error, and `%w` keeps `context.DeadlineExceeded` matchable.
  - **Re-query fails:** it returns the wrapped error.
  - **Skip path** (deadline not after now): it returns `snap` and the places, as designed. `ArmDesktop` still reads the returned snapshot and places.
  - **Caller:** `ArmDesktop` is unchanged in signature and use.
- `Disarm` and `stillLoadedAfterGrace`:
  - **Gone script:** the first read answers false and it returns false with no sleep.
  - **Read error:** it returns false, so the case is not flagged and `unloadPlugin` still runs.
  - **Cancelled ctx:** `WithoutCancel` keeps both the grace reads and the unload running.
  - **Joined error:** `errors.Join(ErrScriptMissedWindow, nil)` is non-nil and matches `errors.Is`. `Flow.disarm`'s `errors.Is` switch routes it correctly, and the other error case keeps the old warning.
  - **Callers:** `Flow.disarm` is the only caller of `Disarm`, and `run.disarmed` limits it to one call.
  - **Cost:** the grace costs one real `time.Sleep(250ms)` only on the missed path.
- Tests, from the fixer's own red-checks:
  - The `AParentThatNeverSettlesCountsFromAStandInReadAfterTheWait` row failed with d2 instead of d3 when the give-up path returned `snap`.
  - The `StillUnloadingOnTheFirstRead` row failed when the grace read was cut to one.
  - `TestFlow_PlaceLogsAnArmedScriptThatNeverSawItsWindow` failed when the `errors.Is` case was broken.
  - The `AlreadyGone` row passes with either grace length, so it does not pin the grace. The lingering row does, so there is no gap.

No tool calls were made, and I created no throwaway repositories.
