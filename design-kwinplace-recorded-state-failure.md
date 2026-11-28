# kwinplace runner test answers isScriptLoaded failure by a real timeout, not a hand-written error

`kwinplace-recorded-state-failure` · Note · enhancement, testkit, termwindow

Depends on: [`kde-window-placement-build`](design-kde-window-placement-build.md)

## Seen

In the run of `kde-window-placement-build`, Code-Review round 2 finding F29:
`recordedExec` in `internal/kwinplace/runner_test.go` answers isScriptLoaded with a hand-written `errors.New("KWin does not answer")`, where `PATTERN-test-stand-ins` asks that a failure it answers be a recorded one.

## Idea

Replace the `stateErr` field with a bool such as `hangState` that makes the isScriptLoaded case wait on `ctx.Done()` and return `ctx.Err()`, so the failure is the runner own per-call timeout.
In `ScriptThatStaysLoadedStopsTheNextRun` set it with a short `callTimeout` before the last Apply, and assert `errors.Is(err, context.DeadlineExceeded)` beside the existing substring checks.