```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal behind F1, the new `measuredRate` doc comment in `internal/rewritecli/cli.go`.

no findings

The proposed comment matches the code. `MeasuredRate` returns `round.Rate` when no measurement of that round, model and effort counts, and `measuredRate` passes that rate through with a source string starting "the default:". It also agrees with the comment of `divide` and the `divide` long help.

Further tool calls: none.
