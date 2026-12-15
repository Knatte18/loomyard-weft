```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (return the warning as a third value and prepend it to the attempt's result log at four sites).

**Finding 1 — LOW — the first attempt's saved log still lacks the warning when the tier is rerun**
- Changed text: `internal/gatecli/run.go`, `withUncheckedWarning(result, warning)` applied after `retryTier` returns.
- Summary: the warning is prepended only to the final result. `retryTier` calls `attempt()` twice when it reruns for a shortage, a crash or slice pressure. It passes the first result to `recordFirst`, which calls `e.writeRecord(first.record, first.log, ...)` before the warning is added.
- Evidence: `run.go` lines 690-696 build `first.log` straight from `attempt()`, with no `withUncheckedWarning` in the `recordFirst` closure. When the listing failed and a rerun happens, the first run's saved log reads like a checked run. This is the symptom F1 describes.
- A fix that holds: apply `withUncheckedWarning(first, warning)` inside the `recordFirst` closure as well, or wrap the `attempt` closure so every attempt's result carries the warning. The `retried.log` that `retryTier` builds then carries it once, and nothing doubles.

**Not findings**
- `farmroute.go`: `failedOnShortage(retried)` now reads a log with the warning at its head. The warning holds git's cause text, and a cause like "cannot fork" would match `shortageMarkers`. That happens only on a non-zero exit and only when git itself failed to fork. The post-run warning appended at `tierrun.go:205` already behaves the same way.
- A refusal result gets a log that holds only the warning. `refusal` is checked first everywhere I can see in this context, but I did not read the consumers of `log`.
- No test was added for the new behaviour. Under the rubric this is not a finding, because a lost warning in a log loses no data and corrupts no state.

Tool calls: none; my context already held every changed file and the review.
Throwaway repositories created: none.
