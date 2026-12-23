```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fix's changed code through the correctness lens: the only change is the two-line doc comment of `measuredRate` in `internal/rewritecli/cli.go`.

no findings

The fix changed no function body, branch, signature or test.
The new comment matches the code: `measuredRate` passes `round` and `choice` to `MeasuredRate`, which returns `round.Rate` with zero blocks when none counts, and the function also returns where the rate came from.

No further tool calls made.
