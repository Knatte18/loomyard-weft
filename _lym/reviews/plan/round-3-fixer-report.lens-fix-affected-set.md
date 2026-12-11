```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that each fix covers every member of the set behind its finding.

**no findings**

- **F1** (stale `runBrokered` and `Handler.facts` sites): No stale reference is left in any card. The only `Handler.facts` mention is the new explanatory line at `03-strandbroker-client.md:66`. Card 3's Edit list now names `Handler.brokeredRuns` and `runBrokeredUngatedStart`. The `EndedNoResult` and `GateVerdict` mappings are in both the `List` bullet (line 59) and the test row.
- **F2** (webster `RunResult` decode): Card 7 holds no other `websterengine#RunResult` reference. The only mention left is the "not as" clause at `07-webster-through-broker.md:38`.
- **F3** (live driver answered as joined): No "refuses a live driver" wording is left anywhere in the plan. The `tentedStart` glyph (line 6), the line 73 to 76 text and the `doc.go` sentence (line 98) agree.
- **F4** (arbiter settles no rulings again): `Call.DeferredNote` and `Call.SettleRulings` now sit on the Edit list. They are covered in the intent paragraph and the `TestCall_SpawnPath` paragraph. No other card names `Call.Settle`, so nothing else needs the same change.

Calls made:
1. `grep` over the plan directory for the sets of F1 to F4 (`runBrokered`, `Handler.facts`, `websterengine.RunResult`, `tentedStart`, live-driver and join wording, `Settle`, `DeferredNote`, `SettleRulings`). My context did not hold the other cards, so I could not check them for twins.
2. `grep` over cards 8, 3 and 0 for leftover `join`, `answers true`, `answers false` and `RunnerLive` wording, to catch stale text on the changed lines.

No throwaway repository was created.
