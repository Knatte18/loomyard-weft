```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F1, F3 and F4.

**F1 (status help text).** No findings. The new text names no cause, so it can't be wrong about one. It is shorter than the old text, so `Long` stays within `maxLongBytes`.

**F4 (`c.sleep` in `watch.go`).** No findings. `cli.go:354` sets `c.sleep` in the same block that sets `c.reapInherited`, which the watch verb already calls. Every production path that reaches the verb therefore has `c.sleep` set. Both `watchCmd()` callers in tests (`watch_test.go:107` and `:150`) set it. The tests that build a bare `&orchCLI{}` never call `watchCmd()`.

**F3 (overview draws recorded thresholds).**

- **LOW, `internal/battencli/overvieworch.go`, doc comment of `overviewLabeledOrchLine`.**
  - The comment says "While orch's watcher runs and has recorded its thresholds, the line draws those". The code tests `WatcherExit == ""` and `WatcherThresholdTokens > 0`.
  - A watcher that was killed (SIGKILL, a crash) records no exit. Its last thresholds then stay drawn although no watcher runs. The review's own `fix` text names this case.
  - The comment claims more than the code does. It should say the line draws the thresholds recorded in the state while the state records no watcher exit.
  - The wording "otherwise it draws thresholds" is also vague. It could say "the thresholds passed in".
  - Evidence: the edited comment lines and the `switch` condition.
- No other case breaks the proposal. `recordExit("")` zeroes the recorded thresholds at watcher start, so the `> 0` guard makes the fallback to the told thresholds reachable. The recorded soft value comes from `cfg.SoftThreshold()`, so it cannot be zero when the hard value is positive. The added test row's state matches what a running watcher writes.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep` for `watchCmd()`, `.sleep =` and `&orchCLI{` in `internal/orchcli` and `cmd`, plus `sed -n 346,358p internal/orchcli/cli.go`. My context lacked the other `orchCLI` constructors and which callers of `watchCmd()` set `c.sleep`.
