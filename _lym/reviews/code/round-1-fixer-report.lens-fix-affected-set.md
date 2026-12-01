```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Each set I re-searched is covered:
- **F1:** the only `"LYM_"` prefix constant left is `envconfig.ReservedPrefix`. `gaterun/child.go`'s `LYM_GATE_CHILD_` is a different, longer marker, not a second declaration of the lym prefix.
- **F6:** `NewRunListing` has one non-test caller, `internal/battencli/dobbyreads.go:326`, which passes `entryOf`. The three test calls in `runread_integration_test.go` pass the new `entries` argument.
- **F11:** the two docs that list the changes touching every run, `loop.go:51` and `doc.go:55`, both name the hibernate request.

Tool calls:
1. Grep for `"LYM_"` literals, `NewRunListing(` callers and the "pause records … runs directory" doc sites. My context lacked a repo-wide search for those three sets.
2. Grep for other `LYM_` prefix checks outside `envconfig`. My context lacked it, and it found only the unrelated `childMarkerPrefix`.
