```yaml
lens: repo-invariants
outcome: reported
```

Task: repo-invariants lens. For each card I checked test seams, doc text the card makes false, and whether the card can pass its own gate given the order.

**Per-card list**
- Card 1: seams held (a constant only). Doc held, since it edits the `beamsetting.go` package comment. Order held. The test-only-code guard is not hit: it lives in `cmd/lym`, runs at landing, and card 5 wires the constant before then.
- Card 2: seams held. Doc held (`docs/overview.md` block). Order held: the completeness check in `TestDecide_ActionRows` gets the new row, and the enforcement scan does not exist yet.
- Card 3: seams held. It lists the new `shedrecipe.Env` hooks in `envkit.FullEnv` and `intentionallyNil`, and the reflective walk is `collectSeamStructs` over `shedrecipe.Env` (envkit_test.go:268). Doc held: `shedadapters/doc.go` and the doc comments on `extraround.go` and `EscalationFacts` are targets. Order held.
  - Broken: **file-length ratchet**. It grows `internal/shedadapters/bouncer.go` (2412) and `internal/loomcli/wiring.go` (1663), turning one hook into two, and no card targets the ratchet entries.
- Card 4: seams held (the type changes add no struct field). Doc held (`stopclass/doc.go` is a target). Order held: it runs after card 3, and card 2's `unread` field is converted here.
- Card 5: seams held. Doc held (`dobbyengine/doc.go`, overview). Order held: its `plan:` Uses derive the edge to card 4.
  - Broken: **file-length ratchet**. It grows `internal/landingshed/finalize.go` (1669) in `configChangeNotice`.
- Card 6: seams held. Doc held (`dobbyengine/doc.go`). Order held: no production caller until card 7, and the test-only-code guard only runs at landing.
- Card 7: seams held. Doc held (`hubgeom/doc.go`).
  - Broken: **file-length ratchet**. It edits `internal/sheddriver/drive.go` (1148, the `Deps.Autonomy` field) and `loomcli/wiring.go` (1663).
- Card 8: seams held.
  - Broken: **doc text**. `internal/loomcli/doc.go:167-168` and `internal/sheddriver/doc.go:42-43` still say the held verdict holds at `full`, and card 8 moves that cell. No card edits either file; cards 4, 7 and 10 only list them under Uses.
  - Broken: **file-length ratchet**. It shrinks `bouncer.go` (deletes `autonomyKeyName`, rewords `operatorSettles`), and the guard fails on a shrink whose entry is not lowered.
- Card 9: seams held. Doc held (`stopclass/doc.go`). Order held: it runs after card 3, so the `blocking-escalate` reference exists for the scan.
- Card 10: doc text does not apply: its own hunk is the refusal wording, and the false sentence in `loomcli/doc.go` belongs to card 8, as above. Order held: it runs after card 8, which runs after cards 3 and 7.
- Card 11: seams held. Doc held (`configcli/doc.go`). Order held: it runs after card 5.
- Card 12: doc held (beamcli, hubgeom and stopclass `doc.go`).
  - Broken: **order**. It needs cards 7 and 8, which no `**After:**` or ref covers.
- Card 13: doc held (boardengine and hubgeom `doc.go`).
  - Broken: **order**. It needs cards 5, 6 and 7, which no `**After:**` or ref covers.
  - Broken: **file-length ratchet**. It grows `internal/boardengine/render.go` (1110) in `renderFiles`.
- Cards 14 and 15: prose only. Doc held: card 15 covers `PATTERN.md`, `PATTERN-autonomy-table.md` and `PATTERN-config-layers.md`. A search of `pattern/` and `PATTERN.md` found no other entry describing the changed behaviour.

**Findings**

1. **BLOCKING · design** · cards 3, 5, 7, 8, 13 · `PATTERN-file-length`
   - Summary: these cards edit files the ratchet lists at exact counts (`bouncer.go` 2412, `finalize.go` 1669, `loomcli/wiring.go` 1663, `drive.go` 1148, `boardengine/render.go` 1110). No card targets `cmd/lym#fileLengthRatchet` or states a line budget. The guard fails on growth past an entry and on a shrink below one.
   - Evidence: `cmd/lym/filelength_test.go:33,42,46,52,53`; `pattern/PATTERN-file-length.md` Rule and Enforcement.
   - Fix: each card that changes a listed file either keeps the file at its count or lowers the entry. Lowering means adding `cmd/lym#fileLengthRatchet` to that card's targets. Card 13 instead moves `AUTONOMY.md` rendering into a new file and keeps `render.go` at or under 1110.

2. **MEDIUM · consistency** · card 8 · `internal/loomcli/doc.go:167-168`
   - Summary: the doc says the `held` verdict of `circling accept` "holds at `full` and at a level that does not read". After card 8 it holds only under an `accept-held@full` override, an unread level or an unread override place. No card edits the file.
   - Fix: add `internal/loomcli/doc.go` to card 8's (or card 10's) `**Edit:**` targets.

3. **MEDIUM · consistency** · card 8 · `internal/sheddriver/doc.go:42-43`
   - Summary: the doc says the driver relays an operator-alone escalation where the table holds the accept "at full autonomy or a level that does not read". Card 8 moves the `full` cell to `orch`. Cards 4 and 7 only list this doc under Uses.
   - Fix: add `internal/sheddriver/doc.go` to card 8's `**Edit:**` targets.

4. **MEDIUM · design** · cards 12 and 13 · card order
   - Card 12: its test expects `accept-held` at `full` to carry `shipped` `orch`, a cell card 8 moves. Its `readAutonomy` takes the `Reading` that card 7's re-signed `hubgeom.AutonomyWithRefusal` returns. Its `**After:**` is only `9-row-enforcement`, which runs only after card 3.
   - Card 13: its tier1 case runs `beam --set autonomy_cells.queue-move@halts=operator`, which needs card 5's per-name map and card 6's resolver. `hubgeom.BeamModes` filling `RootCells` needs card 7. Its `**After:**` is only `12-resolved-autonomy-table`.
   - Evidence: the `**After:**` and Tests sections of `_lym/plan/12-resolved-autonomy-table.md` and `13-autonomy-page.md`.
   - Fix: card 12 gets `**After:**` `7-readers-carry-the-reading` and `8-cells-move`. Card 13 gets `**After:**` `5-autonomy-cells-config` and `7-readers-carry-the-reading`.

No throwaway repositories created.

Tool calls:
1. Grep of the doc.go files the cards only list under Uses, for wording about full, held and the operator-alone mark: the manifest did not read those doc.go files.
2. Read of the matching doc passages, plus a grep of `pattern/` and `PATTERN.md` for the changed behaviour: needed to confirm the false text and to look for other PATTERN entries.
3. Located the test-only-code guard, the beamsetting tests and the envkit reflective seam walk: needed to judge the seam and gate invariants, which the manifest lacked.
