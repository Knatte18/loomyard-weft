# Card 6 — autonomy-cells-config

**Create:**
- `plan:internal/dobbyengine#ConfigPerNameMaps` -> `func ConfigPerNameMaps() []string`
- `plan:internal/dobbyengine#checkAutonomyCell` -> `func checkAutonomyCell(name string, value any, where string, hubFile bool) (stopclass.Cell, stopclass.Verdict, error)`
- `plan:internal/dobbyengine#CheckAutonomyCells` -> `func CheckAutonomyCells(dirs configengine.Dirs) error`
- `plan:internal/stopclass#KeyAutonomyCells` -> `const KeyAutonomyCells SettingKey = "autonomy-cells"`

**Edit:**
- `internal/dobbyengine/template.yaml`
- `internal/dobbyengine#ConfigSpec`
- `internal/dobbyengine/doc.go`
- `internal/configreg#Modules`
- `internal/configreg#Module`
- `internal/landingshed#Finalize.configChangeNotice`
- `internal/landingshed#TestFinalize_ConfigChangeNotice`
- `internal/stopclass#actionTable`
- `internal/beamcli#autonomyTableKeys`
- `internal/configcli#TestConfigOverRealHub`
- `internal/configcli#setChecked`
- `internal/configcli#writeHubWide`
- `internal/configcli/doc.go`
- `cmd/lym#fileLengthRatchet`
- `docs/overview.md`

**Uses:**
- `plan:internal/beamsetting#AutonomyCellsKey`
- `plan:internal/stopclass#Cell`
- `plan:internal/stopclass#ParseCell`
- `plan:internal/stopclass#AllowedOverrides`
- `internal/dobbyengine#LoadConfig`
- `internal/configreg/doc.go`
- `internal/landingshed/doc.go`

**Intent:**
Add `beam.autonomy_cells` to the beam module and refuse an override outside its row's allowed verdicts on a write (D8).

The key.
`template.yaml` gains `autonomy_cells: {}` with a comment: the operator's overrides of single cells of the settlement table, one `<action>@<level>: <verdict>` entry each, as in `lym config beam --set autonomy_cells.accept-held@full=held`;
read per cell from the tracked beam.yaml of each beam on a task's chain and from the prime's Bolt beam.yaml, never a task worktree's file, a board entry's `run_settings` or a local or machine layer;
a verdict only within what the row allows, which `lym beam autonomy` shows.
The template's comment on `autonomy` at line 8 drops "only a knock-off reaches them" from what `full` means, so it matches the glossary's **full autonomy** line once the Slack narrowing is gone (the decision record's "Added after Discussion" entry).
`ConfigPerNameMaps` returns `[]string{beamsetting.AutonomyCellsKey}`, the shape `envconfig` declares for `env.vars`.
`ConfigSpec` sets `PerNameMaps: ConfigPerNameMaps()` and classifies the key `configengine.CategoryGuard`, which closes it to the local layer.
That category also makes `configengine.ValidateLocal` refuse it in a board entry's `run_settings` and in a run profile's blocks, since `configreg` checks both as local-layer documents.
`configreg.Modules`' beam row sets `PerNameMaps: dobbyengine.ConfigPerNameMaps()` and `CheckResult: dobbyengine.CheckAutonomyCells`.
`configreg.Module` gains the field `CheckResult func(dirs configengine.Dirs) error`: the check of the stack a write leaves, which refuses the write whatever the stack gave before it.
Each cell is one dot-free name under the map holding a scalar, which `lym config beam --set` already carries (`splitPerNameKey`, `templateValueAt`).

The check.
`checkAutonomyCell` reads one entry: `stopclass.ParseCell` of the name, then the value as a verdict string that `stopclass.AllowedOverrides` of the cell lists.
Each refusal is marked `configengine.ErrInvalid` and names the full key, rendered with `configengine.KeyName(beamsetting.Module, beamsetting.AutonomyCellsKey)` and the name, and where it was read:
- a name that does not parse: "way forward: unset it with <unset command>, and name a row id `lym beam autonomy` prints and a level, off, halts or full, joined by @, as in accept-held@full", since a set of the corrected name is refused while the file still holds the bad one;
- a cell closed to overrides: "the row <action> takes no override; way forward: unset it with <unset command>";
- a verdict the cell does not allow: "must be one of <allowed verdicts>; way forward: set one of them with <set command>, or unset it with <unset command>".
The commands follow the file that holds the entry, so the named write lands there:
with `hubFile` set, the prime's Bolt file, they are `lym config beam --layer default --set autonomy_cells.<name>=<verdict>` and `--unset autonomy_cells.<name>`, run from the prime worktree;
otherwise `lym config beam --set` and `--unset` run in the worktree of that file, by the operator or the beam's orch, since a task strand's write of the key there is refused (D8).
`CheckAutonomyCells` reads the resolved `autonomy_cells` and its origin layer from the stacked layers under the dirs: it refuses a value that is no map, and each entry `checkAutonomyCell` refuses, with `hubFile` set when the default layer holds the entry.
`setChecked` and `writeHubWide` run `module.CheckResult` over the stack the write leaves, after their `newLoadFailure` check, and refuse the write and roll the file back whenever it errs, whatever the stack gave before the write;
`writeHubWide` takes the refusal through the same `err` and `rollBack` as `newLoadFailure`'s.
So `lym config beam --set` refuses an override outside the allowed set, and so does any later `--set` or `--unset` over a file holding one, naming the entry's allowed verdicts and the write that lands in its file.
What it lets through, and its bound: the editor paths, a bare `lym config beam` (`editOne`), `--layer default` with no `--set` (`editHubWide`) and the machine layer's editor (`editMachine`), save the file with no `CheckResult`, like a hand edit;
an override such a save leaves outside the allowed set is read as unset by card 7's lookup, warned by card 8's reader and shown as refused by `lym beam autonomy`, so it never widens a cell.
An `--unset` of that entry passes once no layer of the stack holds a disallowed entry, and a module that leaves `CheckResult` nil skips the check.
`configcli/doc.go` says a beam write is refused over such a stack whatever the stack gave before it, beside its rule that a write is refused only on a new load failure.
`LoadConfig` itself passes over `autonomy_cells`, so a hand-edited bad override never stops a runtime load of the beam config (the dobby, the autonomy module, the board render); card 7's lookup reads such a cell as unset and card 8's reader warns (D8).
`dobbyengine/doc.go` names the key, its write check and that card 7's lookup reads it.

The landing notice.
`Finalize.configChangeNotice` leaves out a beam key that equals `beamsetting.AutonomyCellsKey` or opens with it followed by a dot, beside its exact match over `unnamedBeamKeys`, since `configengine.ChangedKeys` reports leaf keys such as `autonomy_cells.accept-held@full`.
`internal/landingshed/finalize.go` is listed in `fileLengthRatchet`, so the card keeps it at or under its entry, and where it ends below its entry the card lowers the entry to the new count.

The table text.
`set-autonomy`'s text names the override key beside the level key (D8): "set %s in a worktree's beam.yaml or a task's `run_settings`, or %s in a beam's or the prime's beam.yaml", its keys `KeyAutonomy` then the new `KeyAutonomyCells`.
`autonomyTableKeys` maps `KeyAutonomyCells` to the key's full name, and the block between the `lym:autonomy-table` markers in `docs/overview.md` carries the new text.

Tests.
`TestConfigOverRealHub`'s `guardRows` (tier1, the tier of the package's refusal tests over a real hub) gain a `seed` field, text written to the checked file before the write and the file's earlier bytes written back in `t.Cleanup`, so no later subtest on the shared hub sees it, and two rows run from the prime with no strand name, each with `layer: "default"`, whose checked file is the Bolt beam.yaml the loop already checks (D8 acceptance):
- `--set autonomy_cells.accept-held@halts=held` is refused, naming `operator` and `orch` as the allowed verdicts and `--layer default`, and the Bolt beam.yaml is unchanged;
- with the Bolt beam.yaml seeded with `autonomy_cells: {queue-move@full: lym}`, `--set autonomy=off` is refused naming `operator` and `orch`.
Card 12 adds the strand rows to the same test.
`TestFinalize_ConfigChangeNotice` (tier0) gains a row whose beam change sets `autonomy_cells.accept-held@full` on the task branch, and wants no notice line for it; it adds under 0.05 seconds to one tier0 run.

**ImpactSummary:** the beam template, spec and registry row gain one Guard-classified per-name map and a write check; runtime loads pass over it; the landing notice skips it; one table text and its overview line name it.
