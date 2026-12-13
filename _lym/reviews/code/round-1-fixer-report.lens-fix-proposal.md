```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out as proposed (F1, F2, F3).

1. **MEDIUM**: `internal/reportcli/cost.go` `Long`, split paragraph (F1). "A session's part of unknown cost adds no dollars and counts the session as unpriced, so the split can total more than the cells over the same window" gives the wrong reason.
   - A part that adds no dollars cannot make the split total more. The split totals more because `addRun` keeps the known costs of the other parts and sessions, while `priceRun` drops the whole run's dollars if any session cost is nil.
   - The help never says that the known parts still add; `doc.go` does.
   - Concrete case: `models [{opus,0.5},{sonnet,null}]`. The stated rule covers only the sonnet part, so the reader cannot tell where the extra $0.50 comes from.
   - A wording that holds: "a session's part of known cost still adds its dollars when another part is unknown, so ...".

2. **LOW**: `internal/reportengine/costsplit.go`, `CostShare` comment (F1). "UnpricedSessions counts the group's sessions with a part of unknown cost" reads wrong for a model group.
   - With `models [{opus,0.5},{sonnet,null}]`, the opus group holds a session that has a part of unknown cost, yet `addRun` leaves its `UnpricedSessions` at 0, because only the unpriced part's groups are marked (`if part.costUSD == nil { unpricedGroups[group] = true }`).
   - The new `doc.go` sentence, "A group holding such a part counts its session", is accurate. The comment should also say the unknown part must be the group's own.

F2 and F3: no findings. The F2 wording matches `MeanUSD: tally.costUSD / float64(tally.runs)`. For F3, I found no length limit on `Short` and no other copy of the string.

Tool calls:
- One `grep` for a length limit on `Short` or a pinned copy of it: my context did not show whether any test or golden file constrains the string.
