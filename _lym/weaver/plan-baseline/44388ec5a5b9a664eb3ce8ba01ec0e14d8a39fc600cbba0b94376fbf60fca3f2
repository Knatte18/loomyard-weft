# Card 6 — configreg-old-names

**Create:**
- `plan:internal/configreg#RetiredModules` -> `func RetiredModules() map[string]string`
- `plan:internal/configreg#CheckModuleName` -> `func CheckModuleName(name string) error`
- `plan:internal/configreg#movedAcrossName` -> `func movedAcrossName(module, path string) (newName string, moved bool)`
- `plan:internal/configreg#checkProfilesWrite` -> `func checkProfilesWrite(dirs configengine.Dirs) error`
- `plan:internal/configreg#TestOldNamesRefusedOnWrite` -> `func TestOldNamesRefusedOnWrite(t *testing.T)`

**Edit:**
- `internal/configreg#Module`
- `internal/configreg#Modules`
- `internal/configreg#PrepareRunSettings`
- `internal/configreg#refuseMovedKeys`
- `internal/configreg#checkProfiles`
- `internal/configreg#CheckSettingKey`
- `internal/configreg#TestProfilesCheckLoad`
- `internal/boardcli_test#stepRunSettings`

**Extends:**
- `internal/configreg/doc.go`

**Uses:**
- `plan:internal/configengine#MovedAwayName`
- `internal/configengine#Set`
- `internal/configengine#KeyName`
- `internal/configreg#MoveRunSettings`
- `internal/configreg#Lookup`
- `internal/configreg#writeConfigFile`

**Intent:**
Refuse every old cross-module name on write, naming the new full key (D5), and let the profiles check read old names by moving them in memory first (D4).

`RetiredModules` maps each module a registered module's `CrossMoves` entry takes whole (`Key` empty) and that no registered module is named, to the owning module: today `{"tapestry": "jacquard"}`.
`CheckModuleName` refuses a retired module name with `config module "tapestry" was renamed to "jacquard"; way forward: run "lym config jacquard …"` and answers nil for any other name; Card 8's `lym config tapestry` refusal calls it.
`movedAcrossName` answers the full new name of `<module>.<path>`: under a retired module the owning module with the same path (`jacquard.implementer`), and in a registered module whatever `configengine.MovedAwayName` answers over its spec (`motif.discussion.reviewer_fan` for `loom`'s `discussion.reviewer_fan`).

`PrepareRunSettings` refuses, ahead of its refusal of an unregistered module, each leaf of a retired module, and through `refuseMovedKeys` each key of a registered module that `movedAcrossName` answers, with `run setting <old full name> was moved to <new full name>; way forward: name it <new full name>`.
`refuseMovedKeys` walks each leaf under a moved-away key, so `{"loom": {"discussion": {"max_bounces": 1}}}` is refused naming the full key `motif.discussion.max_bounces`, not the area `motif.discussion`.
The input that reaches it is a board `run_settings` write holding `tapestry.implementer` or `loom.discussion.max_bounces`: `validateRunSettings` in `internal/boardcli/runsettings.go` calls `PrepareRunSettings` with no move before it, so the write is refused (D4).
`CheckSettingKey` refuses a retired module and a moved-away key the same way, ahead of its unregistered-module refusal, so a recipe row's setting reference `tapestry.plan.max_bounces` or `loom.discussion.reviewer_fan` is refused naming `jacquard.plan.max_bounces` or `motif.discussion.reviewer_fan`.

`checkProfiles`, the profiles module's `CheckLoad`, runs each recipe block through `MoveRunSettings` and checks the moved block, writing nothing, so a profile an older build wrote with `tapestry.implementer` still loads and its runs start (D4, Bound of D5).
`checkProfilesWrite` is `checkProfiles` as it stands today, with no move: each block straight through `PrepareRunSettings`, so an old cross-module name is refused naming the profile, the recipe and the new full key.
`Module` gains a field `CheckWrite func(configengine.Dirs) error`, the check of a write to the module's file when it is stricter than `CheckLoad`; `Modules` sets the profiles module's `CheckWrite` to `checkProfilesWrite`, and every other module leaves it nil.
Card 8 makes `lym config profiles --set` run it.

`TestOldNamesRefusedOnWrite` is the one broad tier0 test of the acceptance criteria, a table over refusals, each row asserting the error names the new full key:
`CheckModuleName("tapestry")` names `jacquard`;
`configengine.Set` over the registered `loom` spec and a temp `loom.yaml`, setting `discussion.reviewer_fan`, names `motif.discussion.reviewer_fan` and `lym config motif --layer` with the layer the set named, and leaves the file unwritten;
the profiles module's `CheckWrite` over a board `profiles.yaml` holding `light: {tapestry: {tapestry: {implementer: weaver}}}` names `jacquard.implementer`;
`CheckSettingKey("tapestry", "implementer")` names `jacquard.implementer` and `CheckSettingKey("loom", "discussion.reviewer_fan")` names `motif.discussion.reviewer_fan`;
`PrepareRunSettings` over `{"tapestry": {"implementer": "weaver"}}` names `jacquard.implementer`, and over `{"loom": {"discussion": {"max_bounces": 1}}}` names `motif.discussion.max_bounces`.
A last row runs the profiles module's `CheckLoad` over the same `profiles.yaml` and asserts it passes.
It writes its files with `writeConfigFile` and adds about 0.2 s to one tier0 run.
`TestProfilesCheckLoad`'s row "a moved key is refused naming the profile, the recipe and both full names" now passes, since `checkProfiles` moves `loom.code_max_bounces` before it checks: the row flips to a pass and asserts nothing is written; the retired-key and unknown-key rows still refuse.
`stepRunSettings`'s row holding `{"loom":{"discussion":{"advisors":…}}}` names `{"motif":{"discussion":{"advisors":…}}}` instead, so it keeps asserting the closed-key refusal and not the moved one.
`doc.go` gains a paragraph on the cross-module names: where they are moved in memory and where they are refused.

**ImpactSummary:** Writes of old cross-module names through run_settings, recipe references and profile sets now refuse; reads through checkProfiles move instead of refusing; one new Module field, nil for every module but profiles.
