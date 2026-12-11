# Card 4 — decide-takes-a-reading

**Create:**
- `plan:internal/stopclass#Cell` -> `type Cell struct`
- `plan:internal/stopclass#CellSeparator` -> `const CellSeparator = "@"`
- `plan:internal/stopclass#Cell.Name` -> `func (c Cell) Name() string`
- `plan:internal/stopclass#ParseCell` -> `func ParseCell(name string) (Cell, bool)`
- `plan:internal/stopclass#Override` -> `type Override struct`
- `plan:internal/stopclass#RefusedOverride` -> `type RefusedOverride struct`
- `plan:internal/stopclass#UnreadPlace` -> `type UnreadPlace struct`
- `plan:internal/stopclass#Reading` -> `type Reading struct`
- `plan:internal/stopclass#AllowedOverrides` -> `func AllowedOverrides(cell Cell) []Verdict`

**Edit:**
- `internal/stopclass#Decide` -> `func Decide(action Action, reading Reading) Verdict`
- `internal/stopclass#actionRow`
- `internal/stopclass#actionTable`
- `internal/stopclass/doc.go`
- `internal/stopclass_test#TestDecide_ActionRows`
- `internal/sheddriver#goDriver.acceptHeld`
- `internal/sheddriver#goDriver.landingRerunDue`
- `internal/sheddriver#goDriver.arbiterTakesHandBack`
- `internal/arbiterstop#RoundHeld`
- `internal/arbiterstop#ExtraRoundOpen`
- `internal/arbiterstop#Eligibility`
- `internal/arbiterstop#RuleBudget`
- `internal/slackcli#wireProduction`
- `internal/slackcli#orchAutonomous`
- `internal/loomcli#autonomySettingLookup`
- `internal/loomcli#pawlDeps`
- `internal/loomcli#acceptHeld`
- `internal/loomcli#grantExtraRound`
- `internal/loomcli#loomCLI.wire`
- `internal/dobbyengine#daemon.offerPiecer`
- `internal/dobbyengine#lymActs`
- `internal/dobbyengine#daemon.deliversBatchedAt`
- `internal/dobbyengine#daemon.tidyRemovesNotes`
- `internal/dobbyengine#NoteView.covered`
- `internal/dobbyengine#triageLine`
- `internal/driftengine#ApplyAutonomy`
- `internal/orchroute#moduleOfRun`
- `internal/autonomyengine#Module.holdsAt`
- `internal/autonomyengine#Module.offerAnswerer`
- `internal/autonomyengine#Module.settleAnswerer`
- `internal/autonomyengine#Module.batchHeldNotice`
- `internal/autonomyengine#Module.Hand`
- `internal/autonomyengine#Module.dispatch`
- `internal/autonomyengine#Module.closingStencilOf`
- `internal/autonomyengine#Module.offerDrafts`
- `internal/autonomyengine_test#TestDisposition_ByKindAndLevel`
- `internal/autonomyengine_test#disposition`
- `internal/loomengine#ApplyAutonomy`
- `internal/loomengine#RaddleModeAt`
- `internal/shedarbiter#rulingsReading`
- `internal/shedarbiter#Call.rulingPrecondition`
- `internal/boardengine#boardView.intakeText`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/arbiterstop/doc.go`
- `internal/driftengine/doc.go`
- `internal/orchroute/doc.go`
- `internal/autonomyengine/doc.go`
- `internal/shedarbiter/doc.go`

**After:**
- `3-bouncer-hooks-split`

**Intent:**
`stopclass.Decide` takes one reading: the level, whether it read, the overrides read with it and the places that did not read, and answers the resolved cell (D9).
This card fixes that interface and the override rules; card 7 resolves the overrides and card 8 hands real readings to the callers that ask an overridable row.

The types, in a new file `internal/stopclass/cells.go`:
- `Cell` holds `Action Action` and `Level Level`: one cell of the action rows.
  `Name` renders `<action>@<level>`, joined by `CellSeparator`, the name a cell takes under `beam.autonomy_cells`.
  `ParseCell` reads such a name back, and reports false for a name with no separator, an action the table has no row for, or a level outside `Levels()`.
- `Override` holds `Verdict Verdict` and `Source string`, the place that set it, for display.
- `RefusedOverride` holds `Name`, `Value`, `Source` and `WayForward string`: an override the lookup read as unset, kept for display.
- `UnreadPlace` holds `Place` and `WayForward string`: a place on the chain whose file did not read, or a beam absent from this machine.
- `Reading` holds `Level Level`, `Read bool`, `Overrides map[Cell]Override`, `Refused []RefusedOverride` and `Unread []UnreadPlace`.
  Its zero value beside a level, `Reading{Level: level, Read: read}`, holds no override and no unread place.

`AllowedOverrides` returns the verdicts an override may give the cell, narrowest first, `held`, `operator`, `orch`, and nil for a cell closed to overrides (D8):
a row whose every cell is `operator`, `orch` or `held` allows `operator` and `orch` at each level, and `accept-held` also allows `held` at `full` alone;
`set-autonomy`, `profile-or-project` and `end-review` allow none, marked by a new `actionRow` field `noOverride bool`;
a row with any `lym`, `none` or `setting` cell allows none, `blocking-escalate` included.

`Decide(action, reading)` answers, in order (D9):
1. the row's unread verdict when `reading.Read` is false, whatever the overrides;
2. the shipped cell when `AllowedOverrides` of the cell is nil;
3. the first, narrowest, allowed verdict when `reading.Unread` holds a place;
4. the override's verdict when `reading.Overrides` holds the cell with a verdict `AllowedOverrides` lists;
5. the shipped cell otherwise, a disallowed override included.
It still panics on an action or level outside its constants.
`actionRow.unread` becomes a `Verdict`, the answer when the level did not read (D9), and every row's literal is the verdict its unread level gives it today: `held` for `accept-held`, `lym` for `autonomy-route` and `blocking-escalate`, each row's `off` cell for every other row.
`doc.go` says the reading, the override rules and the unread verdict in place of "its most restrictive column".

Callers.
Every production `Decide` site moves to the new signature, passing `stopclass.Reading{Level: level, Read: read}` built from the level and read flag it holds today, `Read: true` where it passes `true` today; the search is `grep -rn "stopclass\.Decide(" --include=*.go internal cmd`.
The two `internal/slackcli` sites, in `wireProduction` and `orchAutonomous`, ask `slack-operator-only` and move like the rest; card 5 then removes them with the row.
Each of these sites asks a row closed to overrides, where `Decide` answers the shipped cell under any reading, so the reading built from the level is the resolved one,
except the sites that ask `accept-held` (`goDriver.acceptHeld`, `RoundHeld`, `acceptHeld` and `loomCLI.wire`) or a row `rowOf` maps (`Module.dispatch`, `Module.offerDrafts`), which card 8 hands the resolved reading.
No caller's own signature changes in this card.

File length.
`internal/loomcli/wiring.go` is listed in `fileLengthRatchet`, so the card keeps it at or under its entry, and where it ends below its entry the card lowers the entry to the new count.

Tests (D2, D3, D8, D9 acceptance, one broad tier0 table test).
`TestDecide_ActionRows`' rows gain the unread verdict they already hold and an `allowed` field naming one of three literal sets declared in the test:
`closedCells`, where no level allows an override; `openCells`, where each level allows `operator` and `orch`; and `acceptHeldCells`, where `full` also allows `held` first.
For every row and level the test asserts:
- `AllowedOverrides` of the cell equals the set's literal;
- for each of `held`, `operator`, `orch` and `lym`, a reading at that level holding that override answers it when the set allows it, and the shipped cell otherwise, so a disallowed override is refused and leaves the cell, a `held` override of `accept-held` at `halts` included;
- a reading with an unread place answers the set's first verdict, or the shipped cell for a closed cell;
- a reading whose level did not read answers the unread verdict whatever override it holds.
A subtest `CellNames` asserts that `ParseCell(Cell{action, level}.Name())` gives the cell back for every action and level, and that `accept-held`, `nope@full` and `accept-held@on` do not parse.
`TestDisposition_ByKindAndLevel` in `internal/autonomyengine` calls `Decide` with the reading built from its row's level and read flag.
The widened tier0 test adds under 0.3 seconds to one tier0 run.

**ImpactSummary:** `Decide` changes signature in the leaf package; every production caller across eleven packages and two tests passes a reading built from the level it already holds, so no verdict changes in this card.
