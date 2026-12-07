```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F7 change set.

Unchecked findings: none.

no findings

F7's set is the callers of `Runner.HasGateWaits`. The grep already in context over `internal` and `cmd` shows only the three wiring tests the review named, in `internal/loomcli`, `internal/webstercli` and `internal/gatecli`. The fixer changed no file, so there is no coverage gap in a change set.

No further tool calls made, and no throwaway repository created.
