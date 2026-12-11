# Card 13 — resolved-autonomy-table

**Create:**
- `plan:internal/stopclass#ResolvedCell` -> `type ResolvedCell struct`
- `plan:internal/stopclass#ResolveCells` -> `func ResolveCells(reading Reading) []ResolvedCell`
- `plan:internal/hubgeom#AutonomyTableKeys` -> `func AutonomyTableKeys() map[stopclass.SettingKey]string`
- `plan:internal/beamcli#autonomyViewOf` -> `func autonomyViewOf(acting string, reading stopclass.Reading) *autonomyView`
- `plan:internal/beamcli#autonomyCellView` -> `type autonomyCellView struct`
- `plan:internal/beamcli#TestAutonomyView_CarriesTheResolvedCells` -> `func TestAutonomyView_CarriesTheResolvedCells(t *testing.T)`

**Edit:**
- `internal/stopclass#RenderActions` -> `func RenderActions(keys map[SettingKey]string, reading Reading) string`
- `internal/stopclass#rowNames.cell` -> `func (n rowNames) cell(row actionRow, resolved ResolvedCell) string`
- `internal/stopclass/doc.go`
- `internal/hubgeom/doc.go`
- `internal/beamcli#autonomyView`
- `internal/beamcli#readAutonomy`
- `internal/beamcli#autonomyTable` -> `func autonomyTable(reading stopclass.Reading) string`
- `internal/beamcli#autonomyCmd`
- `internal/beamcli/doc.go`
- `internal/beamcli#TestOverviewAutonomyTable_MatchesTheRenderer`
- `docs/overview.md`

**Delete:**
- `internal/beamcli#autonomyTableKeys`

**Uses:**
- `plan:internal/stopclass#Reading`
- `plan:internal/stopclass#enforcement`

**After:**
- `8-readers-carry-the-reading`
- `9-cells-move`
- `10-row-enforcement`

**Intent:**
`lym beam autonomy` prints the resolved table of the worktree it runs in, and its JSON carries each cell (D11).

stopclass.
`ResolvedCell` holds `Action`, `Level`, `Verdict`, `Shipped Verdict`, `Reports bool`, `Source string` and `UnreadPlace string`.
`ResolveCells` returns one per row and level, in row order and level order, each `Verdict` as `Decide` answers it for a reading at that level that read, with the reading's overrides and unread places:
`Source` is the override's source where an override decided it, and `UnreadPlace` the first unread place where the narrowest verdict did.
`RenderActions` renders the header `| Row | Action | off | halts | full | Enforcement |`: the row id in a code span, the text, the three resolved cells, and `code` or `text: <path>`.
`rowNames.cell` renders a resolved cell as today's cell text, followed by `(set in <source>; shipped <verdict>)` for an overridden cell and `(narrowest while <place> does not read; shipped <verdict>)` for a narrowed one.
With a reading holding no override and no unread place the table is the shipped one, which the `docs/overview.md` block holds.

hubgeom.
`AutonomyTableKeys` is `autonomyTableKeys` moved, so the board render of card 14 can name the keys as `lym beam autonomy` does: hubgeom already imports `beamsetting`, `configengine`, `loomengine` and `dobbyengine`, and gains `driftengine`, whose dependencies hold no `internal/hubgeom`, so no cycle forms; its max-runs name is `configengine.KeyName(beamsetting.Module, dobbyengine.MaxRunsKey)`.
`autonomyTableKeys`' one caller, `autonomyTable`, calls it.

beamcli.
`autonomyViewOf` builds the view from a reading: `Worktree`, `Level`, `Read` and `Table`, `autonomyTable(reading)`, as today;
`Cells []autonomyCellView` with JSON keys `row`, `level`, `verdict`, `shipped`, `source` and `unread_place` from `ResolveCells`;
`Refused` and `Unread`, each override the lookup refused with its way forward and each unread place with its way forward, under JSON keys `refused` and `unread_places`.
`readAutonomy` reads the reading through `hubgeom.AutonomyWithRefusal` and returns `autonomyViewOf(acting, reading)` and the refusal.
`autonomyCmd`'s help says the table is resolved, an overridden cell names its place, a refused override and an unread place are listed with their ways forward, and the last column names what enforces each row.
`beamcli/doc.go`, `hubgeom/doc.go` and `stopclass/doc.go` say the same where they describe the table.

Tests (D11 acceptance).
`TestOverviewAutonomyTable_MatchesTheRenderer` compares the block with `autonomyTable(stopclass.Reading{})`, and the block in `docs/overview.md` carries the new columns.
`TestAutonomyView_CarriesTheResolvedCells` (tier0) passes a read reading at full holding `accept-held@full: held` from `/bolt/beam.yaml`, one refused override and one unread place,
marshals the view with `json.Marshal`, as `lym beam autonomy --json` prints it, and decodes it into a map,
and wants the `accept-held` cell at full to carry `verdict` `held`, `shipped` `orch` and that `source`, the queue-move cell at halts to carry the narrowest `operator` with its `unread_place`, the `refused` and `unread_places` lists to carry their ways forward, and the `table` text to name the source.
It adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** `RenderActions` takes a reading and gains two columns; its one production caller moves to the resolved table and gains JSON cells; the key-name map moves from beamcli to hubgeom with its one caller.
