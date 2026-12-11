```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F2 and F3 fix change set against its sibling docs, tests and callers.

Findings whose set I left unchecked: none.

No findings. The other statements of the refused and started-line contracts still agree with the change: `internal/hardenshed/doc.go:67`, `NewLiveGate`'s doc, `internal/gatecli/doc.go:94`, `internal/gateslot/doc.go:43` and the `hardenLiveRun` test rows.

Tool calls:
1. One `grep` over `internal` and `docs` for the refused and started-line wording, because my context held only some of those sites.
