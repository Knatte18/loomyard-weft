```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set, checking that the fix covers every member of each set-based finding.

Findings left unchecked: none. F1, F2, F3, F4 and F7 were checked from context, F5 and F6 by search, and F8 to F10 are single sites (no other set to search).

1. **LOW**: cards 3, 33 and 35, `cmd/lym#fileLengthRatchet` under **Edit**, and the overview's "Decision: the file-length ratchet".
   The Intents now lower the entry "only when the file shrank", but each card still lists the ratchet as an unconditional Edit target. The overview still says "card 3 for `internal/sheddriver/drive.go`, and cards 33 and 35 for `internal/shedadapters/bouncer.go`", and states no at-or-under bound.
   For card 3 the unchanged case is plausible: the wake block may now take exactly as many lines as today, which leaves a named Edit target untouched. I did not check whether card verification refuses an untouched target.

No other gaps:
- **Ratchet and length cap:** among the six packages' production files over 900 lines, `drive.go` and `bouncer.go` are on the ratchet, and `loop.go` (985) is the only other one. Each now has a bound in its card.
- **`isConditionReason` and `+13`:** the search of the cards shows no stale reference.

Tool calls:
- `filelength_test.go` ratchet list, `wc -l` of the six packages and the rule cards' targets: my context had only a grep of three ratchet entries.
- Grep of the plan cards for ratchet, `+13`, `DecisionEscalation`, `driver-beat`, `reroute.go` and `isConditionReason`: my context had not searched all cards since the edits.
