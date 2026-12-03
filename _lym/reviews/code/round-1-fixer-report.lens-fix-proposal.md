```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F2, F3, F4).

**1. MEDIUM: F3's deletion, taken with F2's new row, leaves no test that a held fixer's counted turn end is not read as asking** (`internal/gatefixer/await_test.go`, the deleted row `UsageLimitedTurnEndTheRunnerHoldsIsRunning`)
- If the `if !held` guard in `internal/gatefixer/await.go` is removed, so that `TurnEndedAfter` always runs, no row should fail. I worked this out from the code and did not run it.
  - `UnendedUsageLimitWait…` appends the StopFailure, which `TurnEndedAfter` never counts.
  - `TurnStartAfter…` and `TurnEndNoUsageLimit…` hold nothing.
  - `FailedHoldCountsAsNotHeld` has `held == false`.
  - No other gatefixer test uses `newLimitFixture`.
- The break would kill a fixer that is waiting at a limit. A Stop can read as limited in real use, through `forkStoppedOnUsageLimit` (`claudeengine/activity.go:267`).
- The gap predates this fix: it opened when the stand-in's plain-Stop row moved to the StopFailure. The review's proposal to delete the row misses the alternative that closes it.
- The alternative is to keep a held row that appends `recording.limitedStop` with `run.json` present and wants `StatusRunning`. A working hold holds it; without the guard it reads asking, provided the recorded Stop has no hook time or a settled one. `FailedHoldCountsAsNotHeld` already reads asking from that line.

**2. MEDIUM: the new text for F2 gives a false cause** (the `FailedHoldCountsAsNotHeld` comment in `await_test.go`, and the matching bullet in `_lym/landing/summary.md`)
- The comment says "The turn end is a Stop whose transcript reads limited, so a hold is attempted". The summary says "The Stop's transcript reads as limited, so a hold is attempted".
- `holdAtUsageLimit` calls the holder for any newest turn end. `Runner.HoldAtUsageLimit` fails at `FindRun` (`usagelimitwait.go:247`) before it reaches `TurnEndUsageLimited` (line 256).
- With `run.json` removed, the plain `recording.turnEnd` would therefore behave the same way, both unbroken and broken.
- What the limited transcript does add is that this is a turn end a working hold would have held. The comment and the bullet should say that instead.

F4: no findings.

Tool calls:
1. One Bash grep over the gatefixer tests, the corpus and `forkStoppedOnUsageLimit`, to find other rows that pin a held fixer and to see whether a Stop can read as limited. The context did not show a package-wide search for `newLimitFixture` or that function's body.

I created no throwaway repositories and committed nothing.
