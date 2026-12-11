# Card 13 — autonomy-page

**Create:**
- `plan:internal/boardengine#AutonomyPageFile` -> `const AutonomyPageFile = "AUTONOMY.md"`
- `plan:internal/boardengine#renderAutonomyPage` -> `func renderAutonomyPage(modes *BeamModes) string`

**Edit:**
- `internal/boardengine#BeamModes`
- `internal/boardengine#renderFiles`
- `internal/boardengine#boardView.settingCells`
- `internal/boardengine#isBoardOverview`
- `internal/boardengine/doc.go`
- `internal/hubgeom#BeamModes`
- `internal/hubgeom#BoardSettingKeys`
- `internal/hubgeom/doc.go`
- `internal/boardengine_test#TestRenderToDisk_ShowsTheHubSettingsRows`
- `internal/configcli#TestConfigWriteRerendersTheBoard`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `plan:internal/hubgeom#AutonomyTableKeys`
- `plan:internal/beamsetting#AutonomyCellsKey`
- `plan:internal/stopclass#Reading`
- `internal/configcli#touchesBoardSetting`

**After:**
- `5-autonomy-cells-config`
- `7-readers-carry-the-reading`
- `12-resolved-autonomy-table`

**Intent:**
The readable page `AUTONOMY.md` in the Bolt checkout shows the root's resolved table, and the README links it (D11).

`boardengine.BeamModes` gains `RootCells stopclass.Reading`, the reading of the prime's autonomy, and `TableKeys map[stopclass.SettingKey]string`, the names its setting keys render as.
`hubgeom.BeamModes` fills them from `AutonomyWithRefusal(prime, prime.WorktreeName)` and `AutonomyTableKeys()`.
`renderAutonomyPage` renders a heading, one line saying it is the root's table as read on the machine the README names, that a beam's own overrides show in `lym beam autonomy` run in that beam, and where an override is set,
then `stopclass.RenderActions(modes.TableKeys, modes.RootCells)`, then one line per refused override and per unread place with its way forward.
`renderFiles` adds `AutonomyPageFile` to the files it renders when the modes hold `TableKeys`, so the render manifest writes and prunes it with the rest.
`boardView.settingCells` ends the root's Autonomy cell with a link to `AUTONOMY.md`.
That cell is the README's one Autonomy cell of the hub's settings: the Settings section's root row shows the hub's level, and `hubSettingsTable` holds no Autonomy row, so the link goes there rather than into a second row repeating the root's level (D11's "Autonomy cell").
`isBoardOverview` claims `AUTONOMY.md`, so a replayed push of it names no entry change and the board re-renders it.
`hubgeom.BoardSettingKeys` lists `beamsetting.AutonomyCellsKey` under the beam module, so a `lym config beam` write of an override in the prime re-renders the board through `touchesBoardSetting`, which already matches a key below a shown top-level key.
A hand edit of the Bolt file shows at the next board write.
`boardengine/doc.go` and `hubgeom/doc.go` name the page and the key.

File length.
`internal/boardengine/render.go` is listed in `fileLengthRatchet`, so the card keeps it at or under its entry:
`renderAutonomyPage`, `AutonomyPageFile` and the helper that adds the page to the rendered set live in a new file of `internal/boardengine`, so `renderFiles` gains one line at most, offset in the same file.
Where `render.go` ends below its entry, the card lowers the entry to the new count.

Tests (D11 acceptance).
`TestRenderToDisk_ShowsTheHubSettingsRows` (tier0) gains a case whose reader returns `RootCells` holding `accept-held@full: held` from `/bolt/beam.yaml` and `TableKeys` from `hubgeom.AutonomyTableKeys()`,
and wants `AUTONOMY.md` written holding the overridden cell with its source, and the README's root Autonomy cell holding the link; it adds under 0.1 seconds to one tier0 run.
`TestConfigWriteRerendersTheBoard` (tier1, not parallel) installs `hubgeom.BeamModes` with `boardengine.InstallBeamModeReader` for its run and installs a nil reader again on cleanup, naming that process-global state;
it gains the case `beam --set autonomy_cells.queue-move@halts=operator` from the prime, wanting the README and `AUTONOMY.md` re-rendered, the page holding the override.

**ImpactSummary:** the board render gains one page from two new BeamModes fields hubgeom fills, one README link and one replay claim; BoardSettingKeys gains one beam key, so prime writes of it re-render the board.
