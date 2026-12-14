## Batch 01-prime-of-hub, attempt 1

PrimeOfHub now lives in internal/hubgeom/primeofhub.go, with its error texts unchanged.
internal/loomcli has its own primeOfHub, which takes a *lymcwd.Location and is unrelated.
The card gate ran tier0 only, so machinecli's and hubgeom's integration tests have not run.

Reads:
- `internal/hubgeom/primeofhub.go`: PrimeOfHub(hub string) (*lymcwd.Location, error), the resolver from a hub path to its prime

## Batch 02-view-config-module, attempt 1

viewconfig.LoadConfig only parses; internal/hubview has to validate the layouts and test the template's parse.
The card gate skips cmd/lym's TestConfigStrictness_PinnedCallSiteSets by its marker; it passes when run by name.

Reads:
- `internal/viewconfig/config.go`: Config, Layout, Tile, ModuleName, LayoutsKey and LoadConfig(dirs configengine.Dirs) (Config, error)
- `internal/viewconfig/template.yaml`: the shipped `Now` layout: one hubs tile, 12 wide and 3 high

## Batch 03-hubview-layouts-panels, attempt 1

internal/hubview has no caller yet. A new panel registers in panels() in panel.go and takes its own embedded template.
The card gate ran tier0 only.

Reads:
- `internal/hubview/hub.go`: Hub: Shortname, Path, Handed, ConfigDirs, Cause
- `internal/hubview/panel.go`: panelRefresh, Size, Panel (Smallest, Render), PanelRequest (Hub, Hubs, Layout, Size, Query), panels()
- `internal/hubview/layout.go`: gridColumns, layoutSegment, validateLayout(cfg, index) error, layoutStylesheet(layout) []byte with classes .tile-<index>
- `internal/hubview/hubspanel.go`: hubsPanel and its embedded templates/hubs.html; its filter links build /h/<shortname>/l/<layout>
