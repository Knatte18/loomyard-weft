```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed code (lens `fix-code-correctness`).

**LOW**, `internal/farmserve/runner_integration_linux_test.go`, row `ACPUWatchdogQuit`: the row never checks that the watchdog quit anything.
- `holds` is only `r.ExitCode != 0 && !r.TimedOut`.
- A failing `cp "$(command -v sh)"`, a `busy.test` that cannot start, or any other early death passes the row with no watchdog running.
- The red-check with `Watching: false` failed only through the timeout.
- F10's fix asks to "assert the kill in the result or output".
- The row should also require the watchdog line in `output`, naming `busy.test`. `completedRun` already returns the output, but `holds` takes only the result.

I walked the other changed branches and callers and found nothing else wrong. That includes F1: `redfirst.go:304` sets `args` on a `testRequest` copy, so `e.request.args` does hold the `-overlay` flag.

Tool calls:
- `sed` on `internal/gatecli/redfirst.go` (lines 108-140 and 285-330, plus a grep): my context did not show whether red-first puts `-overlay` into the request's args or a tier run's.
