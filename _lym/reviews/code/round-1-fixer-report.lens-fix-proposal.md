```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind the findings fixed as proposed (F1, F2, F4).

no findings

- **F1:** reading the record first, gating, then resolving the units and state directory breaks nothing I could construct. A machine that serves still reports a resolution failure, and an unreadable record still fails both steps as before. `startOwnUserServer` and `startPeerService` are the only users of the split helper in the earlier search.
- **F2:** the new sentence in `docs/gate-farm.md` states the condition the code applies, within a section already scoped to own-user serving.
- **F4:** the new message in `internal/peercli/start.go` and its twin in `docs/gate-farm.md` hold both with and without an accepted hub. The boot takeover rests on the enabled unit, and the earlier search showed no test asserting the old wording.

Tool calls: none.
