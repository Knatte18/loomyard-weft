```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens for twins the fix left unchanged.

**MEDIUM — twin left: setup-screen starts still flatten to `Result.NotStarted` and relaunch**
- Changed text: `shedtransient.Class` (`return ""` for `ErrSetupScreen`), `landingshed.startFailure`, and the burler `fix.go`/`review.go` guards.
- Several paths turn a start error into `Result.NotStarted` plus the string `StartError`, which drops the `ErrSetupScreen` identity. `Runner.RunGated` does it at `internal/shuttleengine/run.go:1258-1261`, with `result.NotStarted = true; result.StartError = err.Error()`.
- Downstream sites then re-wrap that `NotStarted` as a bare `ErrNotStarted`, and `shedtransient.Class` maps it to `TransientAgentStart`:
  - `shedadapters/multillm.go:216-219`
  - `shedadapters/bouncer.go:1057-1060` (`judgeDiedError`)
  - `landingshed/fixerrun.go:339-340` (`startFailure`'s `runErr == nil && result.Chair.NotStarted` case)
- A setup-screen start that reaches these through `RunGated` or the seats' result path is therefore still relaunched.
- The fix covers only the paths that keep the error value. It does so for the burler seat path (`concludeFix`/`concludeReview`, from the burler `fix.go`/`review.go` guards) and for `landingshed`'s `runErr` branch.
- The `fix.go` and `review.go` guards, `landingshed.startFailure`, and the `shedtransient.Class` case all rest on the sentinel surviving. Where a result flattens it, the setup-screen exclusion is lost, so the commit message's claim that the start is "no driver-bounded transient" holds only for some paths.
- `Result.NotStarted`'s doc (`run.go:270`) is also unchanged, though it now hides a distinction the rest of the change relies on.
- I read only `run.go` and a `seatengine` grep. I did not trace whether `seatengine.Run` returns an error or a result for a setup screen, so the `landingshed` and burler paths may already return the error value.

**LOW — `markOnboardingDone` doc comment omits the new failure and permission**
- Changed text: the doc comment at `accountenv.go` above `markOnboardingDone`.
- It still says only "It creates dir and the file when absent, and keeps every other key". The function now also refuses a malformed state file with a way forward, and creates the directory at 0o700.
- The refusal is a failure mode a caller needs to know.

**LOW — `shuttleengine/doc.go` and `engine.go` comments do not name `ErrSetupScreen`**
- Changed text: `doc.go:289` ("torn down at once and never launched again") and `engine.go`'s `StartupSetup` comment.
- They are accurate but never name the new exported sentinel callers must test. The sentinel's own doc is the only place it is described.

Tool calls (2 of 6):
1. `sed run.go 1245-1265` and a `grep NotStarted` over `seatengine`. My context lacked how `RunGated` turns a start error into `Result.NotStarted` and whether `seatengine` carries the sentinel.

No throwaway repositories created.
