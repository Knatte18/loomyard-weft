# Card 9 — cells-move

**Create:**
- `plan:internal/stopclass#RowReports` -> `func RowReports(action Action) bool`

**Edit:**
- `internal/stopclass#actionTable`
- `internal/stopclass_test#TestDecide_ActionRows`
- `docs/overview.md`
- `internal/shedadapters#Bouncer.operatorSettles`
- `internal/shedadapters#Bouncer.decideVerbs`
- `internal/shedadapters#TestBouncer_HardCapAwaitsOperator`
- `contracts/stencils/loom/loom-template-arbiter.md`
- `internal/sheddriver#haltRun`
- `internal/sheddriver#driveHaltRun`
- `internal/sheddriver#TestGoDriver_HandBackClassOfAStop`
- `internal/arbiterstop_test#TestRoundHeld`
- `internal/autonomyengine_test#TestModule_HoldsARoundTheTableHoldsAtFull`
- `internal/loomcli#circlingFake`
- `internal/loomcli#circlingFake.deps`
- `internal/loomcli#TestCirclingVerb_Refusals`
- `internal/loomcli#TestCirclingVerb_AcceptsFinalizeFixReviewHalt`
- `internal/loomcli#TestWiring_RunAutonomyForcesTheRunsKeysOverABeamHub`
- `internal/loomcli/doc.go`
- `internal/sheddriver/doc.go`
- `cmd/lym#fileLengthRatchet`

**Delete:**
- `internal/shedadapters#autonomyKeyName`

**Uses:**
- `internal/shedadapters/doc.go`
- `plan:internal/stopclass#Cell`
- `plan:internal/stopclass#Override`
- `plan:internal/beamsetting#AutonomyCellsKey`
- `internal/loomcli#writeConfigFile`

**After:**
- `3-bouncer-hooks-split`
- `8-readers-carry-the-reading`

**Intent:**
Move the cells D2 moves and set D3's reporting flags.

Cells (D2): `accept-held` reads `operator`, `orch`, `orch`; `scope-note` reads `operator`, `orch`, `orch`; `queue-move` reads `operator`, `orch`, `orch`.
No other cell moves.
`accept-held`'s unread verdict stays `held` (D9), so an unread level still refuses the accept and still marks the hard-cap round as the operator's.
Reports (D3): `resume`, `design-question` and `accept-held` gain `reports: true`, joining `scope-note` and `queue-move`, which carry it already; every `orch` cell of those rows then renders `orch, reports`.
The block between the `lym:autonomy-table` markers in `docs/overview.md` carries the moved cells and flags.

What changes for the callers.
At `full` with no override, `accept-held` reads `orch`: `lym loom circling accept` passes over an open BLOCKING finding, the driver no longer reads the operator-alone mark, `RoundHeld` holds no round, and the Bouncer's `HardCapOperatorAlone` hook answers false while `SpentBudgetEscalates` still answers true through `blocking-escalate` (card 3).
`held` comes only from an `accept-held@full` override, an unread level or an unread override place (D2).

Wording that names a change of level (D1, D2), reworded with the cell so no commit names a step that cannot settle the round.
`Bouncer.operatorSettles` and `Bouncer.decideVerbs` no longer tell anyone to set `beam.autonomy` lower or wait for it to read lower.
`operatorSettles` says the round holds what no accept passes while the settlement table's `accept-held` cell for the run reads held, so only the operator settles it:
the operator changes what sets that cell, the `accept-held` override in `beam.autonomy_cells`, rendered with `configengine.KeyName(beamsetting.Module, beamsetting.AutonomyCellsKey)`, or a beam.yaml that does not read, as `lym beam autonomy` shows, and runs `lym loom circling accept`; or raises the binding cap and runs `lym loom circling continue`.
`decideVerbs`' first line reads "- none while the settlement table's `accept-held` cell for this run reads held: only the operator settles this round, so report back to your parent session", and its accept line follows "once the operator has settled what holds that cell".
Both say the operator then runs `lym loom circling accept` themselves: the operator-alone mark the record holds stays set once the cell stops reading held, so the round stays the operator's and the orch is not told again.
`operatorSettles` and `decideVerbs` are the only users of `autonomyKeyName`, so the card deletes it.
The texts tests assert were searched with `grep -rn "is full or cannot be read\|reads lower than full\|readable level other than full" internal`; only `TestBouncer_HardCapAwaitsOperator` asserts one, its decision row's brief check, which takes the new first line.
`contracts/stencils/loom/loom-template-arbiter.md`'s section on the extra round at the hard cap says an open extra round stands at the hard cap with a BLOCKING finding open, and the round goes to the orch, or to the operator alone only where the `accept-held` row reads held, unless the arbiter grants the extra round;
the brief and notice name the round as the operator's alone only in that held case.
`internal/loomcli/doc.go` and `internal/sheddriver/doc.go` say the held verdict holds under an `accept-held` override, an unread override place or a level that does not read, in place of "at `full` and at a level that does not read" and "at full autonomy or a level that does not read".
For each file `fileLengthRatchet` lists that this card changes, `internal/shedadapters/bouncer.go`, the card keeps the file at or under its entry, and where it ends below its entry the card lowers the entry to the new count.

Tests.
`TestDecide_ActionRows`' rows for the three rows carry the moved cells; its `accept-held` row keeps the `acceptHeldCells` set (D2, D3 acceptance; under 0.05 seconds more).
Its rows gain a `reports` column, true for `resume`, `design-question`, `accept-held`, `scope-note`, `queue-move` and every other row whose `actionTable` entry carries the flag today, and the test asserts it against `RowReports`, which `export_test.go` adds to return the row's `reports` field for the external test, so a dropped or added flag fails (D3 acceptance).
Every test that pinned a held verdict at `full` with no override gets the same verdict from an `accept-held@full: held` override in its reading, so the held paths stay pinned:
- `haltRun` gains an `overrides map[stopclass.Cell]stopclass.Override` field that `driveHaltRun` puts in the reading; `TestGoDriver_HandBackClassOfAStop`'s row "an escalation only the operator settles reaches the operator at full autonomy" sets the override.
  The no-override path at full reads the mark as below full does, which the row "below full autonomy such an escalation keeps its cause's class" already reaches, so no row is added.
- `TestRoundHeld`'s rows at full pass the override, and a new row "SpentBudgetWithOpenFindingsAtFullWithNoOverride" wants no hold.
- `TestModule_HoldsARoundTheTableHoldsAtFull` holds its round through the test's own `HeldRound` closure, which calls `arbiterstop.RoundHeld`, while `Deps.Level` feeds only `holdsAt`.
  The test passes `stopclass.Reading{Level: stopclass.LevelFull, Read: true, Overrides: map[stopclass.Cell]stopclass.Override{{Action: stopclass.ActionAcceptHeld, Level: stopclass.LevelFull}: {Verdict: stopclass.VerdictHeld}}}` to the `RoundHeld` call in that closure, and fakes `Deps.Level` with the same reading.
  The file comment of `held_test.go` then names a run held under an `accept-held@full` override.
- `circlingFake` gains `overrides`, which `circlingFake.deps` puts in the reading; the rows of `TestCirclingVerb_Refusals` and `TestCirclingVerb_AcceptsFinalizeFixReviewHalt` that want a refusal at full set the override.
  The accept at `full` over an open BLOCKING finding with no override is pinned by card 11's tier1 step, so this card adds no row for it.
The search for those tests was `grep -n "LevelFull\|AutonomyFull"` over the tests of `internal/sheddriver`, `internal/arbiterstop`, `internal/autonomyengine` and `internal/loomcli`, read against which of them assert a held verdict, hold or refusal.
The new rows add under 0.1 seconds to one tier0 run.

The Bouncer hooks at a read level (D2, tier1).
`TestWiring_RunAutonomyForcesTheRunsKeysOverABeamHub` already wires the task pair under the beam's level; each step also asserts `c.env.SpentBudgetEscalates()` and `c.env.HardCapOperatorAlone()`:
at `full`, true and false; at `halts`, false and false; at `off`, false and false.
A last step writes `autonomy: full` and `autonomy_cells: {accept-held@full: held}` to the beam's tracked beam.yaml and wants `HardCapOperatorAlone()` true, so a wire that swaps the two rows or drops the overrides fails.

**ImpactSummary:** three cells and three reporting flags of the leaf table, the Bouncer's operator-alone wording and the arbiter stencil; at full the accept over BLOCKING moves to the orch for every reader of `accept-held`, with the held paths kept under tests through an override.
