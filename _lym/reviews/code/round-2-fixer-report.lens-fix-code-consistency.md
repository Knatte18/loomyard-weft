```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fixer's change (the new signal-wait bullet in `_lym/landing/summary.md`) agrees with its surroundings.

Unchecked finding sets: none. F1's set is one site, the bullet under `## What changes`.

No findings.

- The bullet's wait, bound, condition and reason agree with `recordTerminatingSignals` and `signalDeliveryBound` in `loop.go`, the decision record's ruling, and the gate-fix reply and report.
- The integration test it names has the lym-end case at `loop_unix_integration_test.go:47`.
- The "otherwise changes only test files in `internal/shedverbs`" claim matches the diff stat, whose other changed files are all `_test.go`.
- The rest of the summary says nothing that conflicts with the bullet.
- My Markdown search outside the run records showed no doc that the wait makes stale.

Tool calls:
- A grep of Markdown files for signal and dead-loop wording, plus `signalled()` call sites: my context lacked any doc that might describe the loop's stop path.
- A grep of `loop.go` for the wait's caller and of the integration tests for the case name: my context showed neither.
