```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals carried out as proposed (F1, F3) with concrete cases where they are wrong or break something.

Proposals checked: F1 (as proposed), F3 (as proposed). F4 was reworded by the fixer and F2 was not applied, so neither is in this lens.

**MEDIUM**: F1's new text "waiting on no gate, lock or verify" (`checklistNoWaitSource`, the help text, the `checklistWaitLine` doc comment, the test rows and `summary.md`)

- **Problem:** "no gate" is false while a row's agent runs a gate test itself.
- **Case:** an implementer agent runs `lym gate test` in the foreground for minutes, holding a slot. The hook chain returns an empty note, so the pane reads `running <row>, waiting on no gate, lock or verify` while the run is waiting on that gate.
- **Evidence:**
  - `gateWaiting` in `reviewstatus.go` reads only `gateslot.ReadWaits`, which holds waits for a slot.
  - `internal/gatecli/run.go:873` is the only wait record I found that `gatecli` writes, and it is that slot wait. A grep of `gatecli` found no write of a verify marker.
  - Shuttle sets its `gate <entry>` label only around its own gate-entry closure (`internal/shuttleengine/waitmark.go:153`).
- **Why the proposal misses it:** the review justified keeping "gate" with "the gate ... hooks do report", but the hook reports gate-slot waits and shuttle gate entries, not a running gate in general.
- **Possible direction:** word the line by what is recorded, for example "no recorded wait".

**LOW**: F1's summary sentence "the hook covers gate-slot, parent-lock, verify and shuttle gate or background-shell waits" (`_lym/landing/summary.md`)

- **Problem:** the list leaves out shuttle's third marker kind, `held`, which `shuttleWaiting` reports like the other two.
- **Evidence:** `internal/shuttleengine/waitmark.go` says "The label is `gate <entry name>`, `background shells` or `held`". The review's own F1 text names all three.

**F3:** no breaking case found. `strings.Join(strings.Fields(...), " ")` flattens a multi-line yaml error, the new row's expected text matches that result, and no other row depends on the raw error text.

Tool calls (3 of 6):
1. `waitmark.go` header and a grep for marker writers: my context lacked the shuttle marker kinds and who writes them.
2. `parentguard.go`, `verifygate.go` and a grep for `gateLabel`: my context lacked where the parent-lock wait and the shuttle gate label are written.
3. A grep of `internal/gatecli` for wait and marker writes: my context lacked what a gate test run records.
