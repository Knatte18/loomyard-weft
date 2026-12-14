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
