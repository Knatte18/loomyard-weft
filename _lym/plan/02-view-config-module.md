# Card 2 — view-config-module

**Create:**
- `internal/viewconfig/doc.go`
- `internal/viewconfig/template.yaml`
- `plan:internal/viewconfig#ModuleName` -> `const ModuleName = "view"`
- `plan:internal/viewconfig#LayoutsKey` -> `const LayoutsKey = "layouts"`
- `plan:internal/viewconfig#Config` -> `type Config struct`
- `plan:internal/viewconfig#Layout` -> `type Layout struct`
- `plan:internal/viewconfig#Tile` -> `type Tile struct`
- `plan:internal/viewconfig#ConfigTemplate` -> `func ConfigTemplate() string`
- `plan:internal/viewconfig#ConfigSpec` -> `func ConfigSpec() configengine.Spec`
- `plan:internal/viewconfig#LoadConfig` -> `func LoadConfig(dirs configengine.Dirs) (Config, error)`

**Edit:**
- `internal/configreg#Modules`
- `internal/configreg#TestModules_SeedOnlyAndHubWideFlags`
- `cmd/lym#configStrictnessDegradingSet`
- `pattern/PATTERN-config-layers.md`

**Extends:**
- `docs/overview.md`

**Uses:**
- `internal/configreg/doc.go`
- `internal/hibernateconfig#ConfigSpec`
- `internal/configengine#LoadOrTemplate`

**Intent:** Add the hub-wide `lym config` module `view` in the new package `internal/viewconfig`, modelled on `internal/hibernateconfig` (D4).
`Config` holds `Layouts []Layout` (`yaml:"layouts"`); a `Layout` holds `Name string` and `Tiles []Tile`;
a `Tile` holds `Panel string` and `Col`, `Row`, `Width`, `Height int`, with the YAML keys `panel`, `col`, `row`, `width` and `height` of the spec's sketch in `docs/design/gui/spec.md`.
`template.yaml` is embedded and ships the one layout whose panel exists in this part: `name: Now` with one tile `{panel: hubs, col: 0, row: 0, width: 12, height: 3}`,
and an inline comment on `layouts` saying what a layout, a tile and its grid of 12 columns are, and that a layout's name, lower-cased, is its URL segment, so `Now` is served at `/h/<shortname>/l/now`.
`ConfigSpec` returns `Name: ModuleName`, the template, `HubWide: true` and `Categories: {LayoutsKey: configengine.CategoryCrossPair}`:
the layouts belong to the hub's one view, served by a process shared across pairs, so a worktree's local layer refuses them and `TestModules_EveryTemplateKeyClassified` needs no `wantLocalKeys` entry.
`LoadConfig` resolves through `configengine.LoadOrTemplate`, so a hub with no `_lym/config/view.yaml` reads the template,
and an unmarshal error is wrapped with `configengine.MarkInvalid`, as `hibernateconfig.LoadConfig` does.
It only parses: validating a layout against the panels is `internal/hubview`'s, which knows them.
`doc.go` states that, the key's classification, and that `LoadConfig` takes its directories from the caller and never resolves a cwd.

`configreg.Modules` registers `{Name: viewconfig.ModuleName, Template: viewconfig.ConfigTemplate, HubWide: true, CheckLoad: checkLoad(viewconfig.LoadConfig), Spec: viewconfig.ConfigSpec}`, last in sort order after `webster`.
`TestRegistration_MatchesDeclarers` then finds the new `ConfigTemplate` declarer registered, and `TestNames` sees the sorted order.
`TestModules_SeedOnlyAndHubWideFlags` adds `m.Name == "view"` to its hub-wide chain, the one change the hub-wide flag forces there.
`configStrictnessDegradingSet` in `cmd/lym/configstrictness_test.go` adds `"internal/viewconfig": true`, since `LoadConfig` calls `LoadOrTemplate`,
and `pattern/PATTERN-config-layers.md`'s Strictness list of degrading callers adds `viewconfig` beside `hibernateconfig`.
`docs/overview.md`'s package tree gains a line beside `internal/hibernateconfig/`: the hub-wide `view.yaml` config, the hub view's layouts.
The module adds no write a task session makes: only its template ships, and no card writes a hub's `view.yaml`.
The widened configreg tests run in the time they took, under 0.1 seconds added to one tier0 run; the template's parse and validation are tested where they are validated, in `internal/hubview`.

**ImpactSummary:** One new registry entry and its two pinned test sets; every existing module, the registry's fingerprint inputs bar the new entry, and every reader stay unchanged.
