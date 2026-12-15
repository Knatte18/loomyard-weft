```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- F1: the change from `os.WriteFile` to `configengine.Set(fabricengine.ConfigDirs(c.location), orchengine.ConfigSpec(), LayerWorktree, ...)` holds. The gate passed. The red-check showed the test failing with the config reload broken ("recorded hard threshold = 1234; want 160000"), so the test still covers the code. The `os.MkdirAll` of `filepath.Dir(configPath)` stays in the test and is still needed. I found no case where the proposal is wrong.
- F3: the new bullet matches `overviewLabeledOrchLine` at `internal/battencli/overvieworch.go:149-154`.
  - The line draws the watcher's recorded thresholds only when `WatcherExit == ""` and `WatcherThresholdTokens > 0`.
  - Otherwise it falls back to the configured ones when `thresholds.Known`.
  - A watcher killed without an exit record leaves `WatcherExit` empty, so its last thresholds stay drawn.

Tool calls:
1. Read `overvieworch.go` around `overviewLabeledOrchLine` with grep, because my context lacked that code and the F3 bullet's claims rest on it.
