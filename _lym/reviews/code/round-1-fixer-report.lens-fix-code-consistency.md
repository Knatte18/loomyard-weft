```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the change set for F1, F3, F4 and F5.

Findings whose set I left unchecked: none. F2 is the parent's and was not changed.

no findings

- F3: `wantShortage` remains only in `internal/gatecli/tierrun_test.go`, a separate struct whose rows set it and whose assertion reads it.
- F5: the search of `gatecore`, `gatecli` and `reportengine` found no other hand-numbered typed constant beside iota.

Tool calls:
1. One `grep` over `internal/` for `wantShortage` and over three packages for hand-numbered typed constants. My context did not show the other files' uses.
