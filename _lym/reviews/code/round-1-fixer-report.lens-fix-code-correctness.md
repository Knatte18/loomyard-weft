```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed (the `WaitDelay` in `forward.go`, the scan-list entry, the help text in `pair.go` and `status.go`).

no findings

- `internal/farmlisten/forward.go` runForward, `cmd.WaitDelay = forwardWaitDelay`:
  - **Context ends while a ProxyCommand child holds stderr.** `watchCtx` kills ssh, and the 5 s timer starts. `Wait` then waits for the stderr copy goroutine, closes the pipe when the timer fires and returns `ErrWaitDelay` or the kill error. `keepForward` sees `ctx.Err() != nil` and returns "". `Run`'s deferred wait is no longer held without bound.
  - **ssh exits by itself while a child holds stderr.** The timer starts in `Wait` once the process has exited. `Wait` returns after 5 s with the exit error, or with `ErrWaitDelay` when the exit code was 0. `forwardCause` wraps either one into a cause, and the loop goes on as before.
  - **ssh exits and no child holds a pipe.** Nothing changes, because `WaitDelay` only matters while a pipe stays open.
  - **Remaining gap, which the fix did not cause.** `WaitDelay` closes pipes only from inside `Wait`, and the stdout scanner runs before `Wait`. A child that held stdout would still block the scanner. The review's premise is about stderr, though: a ProxyCommand's stdout goes to ssh, and ssh's ControlPersist master daemonizes its stdio. This is not a finding.
- `cmd/lym/daemonwakeups_test.go`, the added entry `internal/farmlisten/forward.go`: the fixer's red-check showed the scan fails on a sub-second literal in that file (`forward.go:38:26`) and passes once it is restored. `forward.go` uses `time.After`, not `NewTicker` or `Tick`, so the new entry trips no other part of the scan.
- `internal/gatecli/pair.go` Long text and `internal/gatecli/status.go` Long text: these change only string content. The gate's `TestCLIForm_EveryCommand` now passes the Long cap, and no caller depends on the wording.

Further tool calls: none. Every check above used the changed files, the gate output and the `os/exec` source excerpts already in my context.

Throwaway repositories created: none.
