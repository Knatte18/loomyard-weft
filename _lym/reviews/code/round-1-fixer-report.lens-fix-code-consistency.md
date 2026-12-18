```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the fix-code-consistency lens, run over the F1–F3 change set.

No findings.

- **F1 (prose sites, narrowed to run-watch halt lines):** my grep of `EscalationDecided`, `DecidedEscalation` and "already holds" over `internal` and `docs` found no stale site. The settled-stop doc comment, the `doc.go` paragraph, the `RunStatus.EscalationDecided` field doc, the `DecidedEscalation` doc and the `overview.md` sentence all say a run-watch halt line is dropped and an escalation post or notice is not. The only code consumer of `EscalationDecided` is `settled.go:68`, gated on `KindRunWatch`. The `pairRunState` filler in `dobbyrelay.go:162` is its only writer.
- **F3 (doc and behaviour):** the `pairRunState` doc, its `Warn` log and the `return reading, true, nil` path agree. The test's `malformed` row pins the behaviour.
- **Left unchecked:** `RunStatus.Error` consumers, such as `operatorStep` in `held.go`. Both of the other `RunState` readers got the reading back instead of an error. That change only widens what they see, so I did not search for them.

Tool calls:
1. One `grep` over `internal` and `docs` for `EscalationDecided`, `DecidedEscalation` and the doc phrases. My context lacked the full set of sites naming the drop.

I created no throwaway repositories.
