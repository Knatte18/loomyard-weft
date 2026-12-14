# Card 3 — hubview-layouts-panels

**Create:**
- `internal/hubview/doc.go`
- `internal/hubview/testmain_test.go`
- `internal/hubview/templates/hubs.html`
- `plan:internal/hubview#Hub` -> `type Hub struct`
- `plan:internal/hubview#Size` -> `type Size struct`
- `plan:internal/hubview#Panel` -> `type Panel interface`
- `plan:internal/hubview#PanelRequest` -> `type PanelRequest struct`
- `plan:internal/hubview#panelRefresh` -> `const panelRefresh = 5 * time.Second`
- `plan:internal/hubview#panels` -> `func panels() map[string]Panel`
- `plan:internal/hubview#hubsPanel` -> `type hubsPanel struct`
- `plan:internal/hubview#layoutSegment` -> `func layoutSegment(layout viewconfig.Layout) string`
- `plan:internal/hubview#validateLayout` -> `func validateLayout(cfg viewconfig.Config, index int) error`
- `plan:internal/hubview#layoutStylesheet` -> `func layoutStylesheet(layout viewconfig.Layout) []byte`
- `plan:internal/hubview#TestValidateLayouts` -> `func TestValidateLayouts(t *testing.T)`

**Extends:**
- `docs/overview.md`

**Uses:**
- `plan:internal/viewconfig#Config`
- `plan:internal/viewconfig#LoadConfig`
- `plan:internal/viewconfig#ModuleName`
- `plan:internal/viewconfig#LayoutsKey`
- `internal/configengine#KeyName`

**Intent:** Start the hub view's engine, `internal/hubview`, with what a page is built from: the hubs it is handed, the panel interface, the layouts' validation and the per-layout stylesheet (D3, D4).

`Hub` is one hub as the CLI layer hands it: `Shortname`, `Path` (absolute), `Handed` (reached only through `open`), `ConfigDirs configengine.Dirs` (the prime's, read through `hubgeom`) and `Cause` (the one-line cause of a hub that cannot be read, empty when it reads).
The engine never imports `internal/lymcwd`, per PATTERN-cwd-resolution: the CLI layer resolves each prime and hands these fields.
`Size` is a tile's `Width` and `Height` in grid cells.
`Panel` is the interface every panel implements, one template and one handler: `Smallest() Size` and `Render(w io.Writer, request PanelRequest) error`;
`PanelRequest` carries the page's `Hub`, every live `Hub` (`Hubs`), `Layout` (the page's layout segment),
the tile's `Size` and `Query`, so a panel's filter and sort ride the URL with `hx-push-url`.
`Query` is the page's query, without the panel route's own parameters.
`Hub.ConfigDirs` is a `configengine.Dirs` whose `Board` names the hub's Bolt checkout, as `fabricengine.ConfigDirs` of the prime sets it; a hub with a `Cause` carries a zero `ConfigDirs`, which no route reads.
`panels()` is the one registry of panels by name; this part registers `hubs` alone.
`panelRefresh` is the five seconds a panel's `hx-get` refreshes on, rendered as `every 5s` by the frame.

`hubsPanel` lists every live hub, whatever the page's hub: one block per hub with its shortname, path and, when `Cause` is set, the cause on one line, while every other block renders.
Its smallest size is 3×2. Its markup is `templates/hubs.html`, an embedded `html/template` file whose elements carry no `style` attribute, since D2's CSP admits none.
Its filter is D4's filter through the URL: two links, all hubs and the hubs that cannot be read.
Each link carries `hx-get` of the page's own URL, `/h/<shortname>/l/<layout>`, built from `Hub` and `Layout`,
with `?hubs=unreadable` for the unreadable filter and no query for all hubs, and `hx-target="body"` and `hx-push-url="true"`.
The server renders the frame again, so every tile's `hx-get` carries the filter and each later refresh keeps it,
and a bookmark keeps it too.
The panel reads the filter from `Query` and lists only the hubs with a `Cause` under it.
A hub with no shortname, which stands for a machine record that cannot be read, shows as a block with its cause alone.
D5's counts, run lines and inbox count are hub-view-now's and stay out.

`layoutSegment` is a layout's URL segment: its name lower-cased, so `Now` is `now`.
`validateLayout` checks one layout of the config read on each request, so one bad layout refuses itself and no other:
a layout whose segment is empty, not `[a-z0-9-]+`, or that of an earlier layout;
a tile naming a panel `panels()` lacks; a tile with a negative column or row or past the 12 columns (`Col + Width > 12`);
and a tile smaller than its panel's smallest size in width or height.
Each refusal names the layout, the tile by its index and panel, what it needs (the panel's smallest size, the 12 columns or the known panels) and the key `view.layouts`,
rendered by `configengine.KeyName(viewconfig.ModuleName, viewconfig.LayoutsKey)` per PATTERN-config-key-names,
with the way forward to change `view.layouts` with `lym config view` from the prime.
The input that reaches each refusal is a hub's `view.yaml` that an operator edited; the template passes.
`layoutStylesheet` returns one CSS class per tile of a layout, `.tile-<index>`, placing it with `grid-column` and `grid-row` from its column, row, width and height,
so tile placement needs no `style` attribute (D2).

`TestValidateLayouts` is tier0 and table-driven: the shipped template, read through `viewconfig.LoadConfig` over a `configengine.Dirs` whose `Board` is a temporary directory holding no `_lym/config/view.yaml`, parses, its layout's segment is `now`, and it passes;
rows with a tile below its panel's smallest size, an unknown panel, and a tile past the 12th column are each refused with a message naming the layout, the tile, the panel and `view.layouts`,
and a config holding one such layout beside a good one refuses the bad one alone.
A subtest of its own asserts `layoutStylesheet` of a two-tile layout gives the two classes with their exact grid lines,
and another renders `hubsPanel` with the `unreadable` filter over one hub with a `Cause` and one without, asserting the first listed alone and the exact `hx-get`, `hx-target` and `hx-push-url` values of the filter links.
It adds under 0.1 seconds to one tier0 run.
`testmain_test.go` is untagged and runs the package through `tmuxkit.Main`, per PATTERN-test-isolation.
`doc.go` states the package's place: the machine-wide hub view's engine, handed hubs by the CLI layer, never importing `lymcwd`, and the panel model.
`docs/overview.md`'s package tree gains the `internal/hubview/` line: the hub view's loopback server, its trust checks, layouts and panels.

**ImpactSummary:** A new package with no caller yet, plus one docs line; nothing existing changes.
