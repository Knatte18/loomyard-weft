```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fixer changed (fix-code-correctness lens).

**MEDIUM**: the new `FailedHoldCountsAsNotHeld` comment in `internal/gatefixer/await_test.go`, and the rewritten bullet in `_lym/landing/summary.md`, give a cause the code does not have.
- The comment says "The turn end is a Stop whose transcript reads limited, so a hold is attempted". The summary says "The Stop's transcript reads as limited, so a hold is attempted".
- `holdAtUsageLimit` (`internal/gatefixer/await.go`) calls `HoldAtUsageLimit` for any newest turn end, limited or not.
- `Runner.HoldAtUsageLimit` (`internal/shuttleengine/usagelimitwait.go:247-257`) runs `FindRun` and fails on the missing `run.json` before it ever calls `TurnEndUsageLimited`.
- So the attempt and the failure would be the same with `recording.turnEnd`. The limited transcript only makes this a turn end that an intact run record would hold. The comment and bullet should say that instead.

Otherwise no findings:
- `lineNaming` and the loader give `turnEnd` the cut transcript, and `limitedStop`, `limited` and `turnStart` the whole one. A marshal failure is fatal. The existing empty-line guard covers `limitedStop`, because it is set in the same branch as `turnEnd`.
- With the failed-hold branch broken to return `true`, the new row failed (running instead of asking), per the red-check output above.
- Deleting the held row leaves `wait`, `time` and `limitedPastTimeout` still in use.

No further tool calls, and no throwaway repositories created.
