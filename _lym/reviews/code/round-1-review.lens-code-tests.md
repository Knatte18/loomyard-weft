```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that would fail if that behaviour broke.

**Per behaviour, the test that pins it**
- `childSpawnError` marks a `paused`-kind envelope as `RefusalPause`, and the other kinds carry no mark. Pinned by `TestChildSpawnError` row `paused_refusal_is_marked_as_a_pause_refusal`, plus the `RefusalOf` assertion on every row (`internal/battencli/wire_test.go`).
- `refuseRestart` writes kind `paused` for a covering pause:
  - start: `TestStartCmd_RefusesWhileAPauseCoversTheRun` (`internal/loomcli/pausehold_test.go`)
  - resume: `TestResumeVerb` row "a parked driver under a pause is refused and not woken" (`resume_test.go`)
  - park wait: `TestResumeVerb_WaitsForThePark` and `TestSpawnOrAwaitPark` "a pause set during the wait…" rows (`parkwait_test.go`)
- `MarkRefusal` and `RefusalOf` keep the error text, are found through wraps, leave an empty kind or a nil error unchanged, and return empty for an unmarked error. Pinned by `TestMarkRefusal_KeepsTheTextAndIsFoundThroughWraps` (`internal/shedengine/refusal_test.go`).
- A step whose producer returns a marked error persists `Refusal`, and an unmarked error persists none. Pinned by `TestStep_PersistsTheRefusalKindUntilTheNextWrite`, first step.
- `persistMarked` clears `Refusal` on the next write. Pinned by the second step of the same test.
- `Goto` and `Relaunch` clear `Refusal` (`goto.go:138`, `goto.go:280`): none.
- `WriteFailedStop` clears `Refusal` (`failedstop.go:90`): none.
- `DobbyRuns` maps `Status.Refusal == "pause"` to `RunView.PauseRefusal` (`dobbyreads.go:248`): none.
- The mark survives InnerRun's `%w` re-wrap, on both the start spawn (`innerrun.go:488` onward) and the resume spawn (`resumeAwaitingChild`, `hardEnd`), into batten's failed status. No end-to-end test. Each piece is pinned separately: wire_test for the mark, refusal_test for persisting through wraps.
- `handedBackByPause` on a paused stop: pinned by `ShedPausedWhileCovered` and `StoppedAfterThePauseBeganBeforeTheDobbySawIt` in `TestDrivePasses_PauseLiftResumesTheHandBack`.
- A marked failed or blocked stop is a hand-back: pinned by `FailedWhileCovered` and `BlockedOnAPauseRefusalWhileCovered` in the same test.
- An unmarked failed or blocked stop, and an awaiting stop, are not a hand-back:
  - the `!sameStop` branch: `AFailureThePauseDidNotCause`, `ABlockThePauseDidNotCause` and `AnAwaitingHandOffWhileCovered` in `TestDrivePasses_PauseLiftLeavesAlone`
  - the first-tick default branch: `AFailureThePauseDidNotCauseBeforeTheDobbySawThePause`
- The `!sameStop` branch resets an earlier hand-back to nil when the new stop is not handed back (`pauselift.go:122`): none. It is not observable at the lift, since the run has moved off the old hand-back and the lifted episode is dropped anyway. No finding.

**Findings**

1. **MEDIUM, design** — `internal/battencli/dobbyreads.go:248`
   - **Summary:** no test pins the mapping from `Status.Refusal` to `RunView.PauseRefusal`. A broken comparison, such as the wrong field or a negated test, would leave every pause-refused run unresumed, and no test would fail.
   - **Evidence:** no `PauseRefusal` or status `Refusal` appears in `internal/battencli/*_test.go`. The dobbyengine tests set `PauseRefusal` directly on the fake (`internal/dobbyengine/pauselift_test.go:104`, `:127`).
   - **Fix:** add a row or assertion to the existing `DobbyRuns` view test (`dobbyreading_test.go`): a failed status with `refusal: "pause"` reads `PauseRefusal: true`, and one without it reads `false`.

2. **LOW, design** — `internal/shedengine/goto.go:138`, `:280` and `internal/shedengine/failedstop.go:90`
   - **Summary:** the clears of `Refusal` in `Goto`, `Relaunch` and `WriteFailedStop` are new behaviour with no test. The shedengine package doc and the summary claim "every other write clears it", but nothing would fail if any of the three were dropped.
   - **Evidence:** no `Refusal` assertion in `internal/shedengine/*_test.go` outside `refusal_test.go`. The `goto_test.go:150` match is an unrelated test name.
   - **Fix:** extend the existing table in `refusal_test.go` or the goto test: seed a failed status with `refusal: "pause"`, run the goto or relaunch, and assert `Refusal == ""`.

Tool calls:
1. Grepped the shedengine tests for `Refusal` assertions and listed the pauselift test rows; my context held the diff's test hunks but not whether the existing goto and failed-stop tests covered the new clears, nor the full list of test rows.
