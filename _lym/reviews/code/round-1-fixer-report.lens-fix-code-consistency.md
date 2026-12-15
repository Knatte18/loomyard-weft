```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: sibling sites of F1, F3 and F4.

Findings:

- **LOW** — `internal/battencli/overvieworch.go:148`. The overview and `lym orch status` disagree on when a watcher's recorded thresholds count.
  - `status.go:72` prints `watcher_threshold_tokens` only when `watcherLive` (a lock probe) is true. The overview's gate is `WatcherExit == ""`.
  - A killed watcher leaves `WatcherExit` empty. Its thresholds stay drawn in the overview, while `status` prints null for them.
  - F3's `fix` text prescribes this and the review notes it, so it is a known trade-off. It is the one place the change set and its sibling consumer differ.

Sets checked:

- **F1:** `grep "config does not load"` over `*.go` and `*.md`. No other help text or doc links a threshold difference to a config load failure. The other hits are unrelated modules.
- **F3:** `overviewLabeledOrchLine` has one non-test caller, `overview.go:767`. `loadOverviewThresholds` has one, `overview.go:875`, and it is still the fallback. No other renderer draws orch thresholds.
- **F4:** `c.sleep = time.Sleep` is set in `wireCLI` at `cli.go:354`. The only caller of `watchCmd()` outside tests is `cli.go:237`, and its path goes through `wireCLI` (`cli.go:225`, `cli.go:249`). The two `TestWatch` cases and the new test set `c.sleep`. The integration tests that call `wireCLI` do not call `watchCmd`, so none reaches `watcher.Run` with a nil `sleep`.

Tool calls:
1. Grepped the three finding sets (F1 text, F3 callers, F4 `watchCmd`/`Run`/`c.sleep` sites); my context lacked these searches.
2. Read `cli.go:252-262` and `cli.go:350-356`, and grepped `wireCLI(` callers and `WatcherThresholdTokens` consumers, to confirm `c.sleep` is set on every real path and to find the sibling consumer in `status.go`.

No throwaway repositories created.
