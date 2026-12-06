```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F2, F3, F4, F6, F7) and report cases where they are wrong or break something.

**Findings**

1. **MEDIUM — F1: a setup-screen start is still classed as a transient on the paths that flatten the error into a `Result`.**
   - Changed text: `shedtransient.Class`'s `ErrSetupScreen` case, plus the `!errors.Is(..., ErrSetupScreen)` guards in `burlerengine/fix.go`, `burlerengine/review.go` and `landingshed.startFailure`.
   - The sentinel survives only where a Go error is passed along unchanged. Several consumers rebuild the error from the `Result`'s `NotStarted` bool and `StartError` text:
     - `shedadapters/multillm.go:216` wraps `shuttleengine.ErrNotStarted` plus the text.
     - `shedadapters/bouncer.go:1057-1059` (`judgeDiedError`) does the same.
     - `shedadapters/burlerfix.go:343` and `burlerreview.go:487-493` do the same.
   - The `Result` carries no setup-screen flag, so `Class` returns `agent-start` for all of these, and the shed relaunches onto the same first-run screen.
   - The `startFailure` branch `runErr == nil && result.Chair.NotStarted` returns `errors.New(StartError)` and is also still marked `TransientAgentStart` at three call sites.
   - The guards only cover a `runErr` that reaches those functions intact. The reviewer's premise ("never launched again") is only partly met.
   - A real fix needs a `Result` field such as `SetupScreen`, set where `NotStarted` is set at `shuttleengine/run.go:1259`. Each of those rewrap sites would then wrap `ErrSetupScreen` as well.

2. **LOW — F1: no test covers the three new guards.** Nothing exercises the `fix.go`, `review.go` or `startFailure` guards. Removing one still passes the gate, and the effect is a relaunch loop, which the rubric treats as run-state-critical. The only red-checked tests are the `Class` row and the `StartGated` assertion.

3. **LOW — F5 docs: "bash reads no startup file for `-c`" ignores `BASH_ENV`.**
   - Changed text: `reedengine/windowsize.go:30`, `reedengine/doc.go`, `docs/area-contract.md`.
   - A non-interactive `bash -c` sources the file named by `$BASH_ENV`. The docs' own concern is a startup file that exports a token the area keeps out.
   - The new claim that "only bash starts with none at all" is stated without a run behind it. Qualify it with "unless `BASH_ENV` is set", or soften the wording.

No finding against F2, F3, F4, F6 or F7. I traced a wrapped heading, a heading with no caret, a missing directory, and `loginStep` called outside an area. Each behaves correctly.

**Tool calls:** none. My context already held every file and line cited.
**Throwaway repositories created:** none.
