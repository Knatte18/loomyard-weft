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

## Batch 04-hubview-server, attempt 1

internal/hubview.Server still has no caller. Its lastRequest() and handed() are unexported, for the run loop inside the package.
The handler asks ServerConfig.ListHubs, CheckHub and HandedChanged for everything about hubs; the CLI layer supplies all three.
A Hub's Cause is shown as is, followed by a generic way-forward line, so put any specific way forward into the Cause.
internal/hubview/layout_test.go (card 3) is not gofmt-clean; this batch left it alone, and the card gate passes with it.
The card gate ran tier0 only.

Reads:
- `internal/hubview/server.go`: ServerConfig, Server, NewServer, ServeHTTP's checks, lastRequest, handed, the auth, hubs-post and static routes, CookieName, HubsRoute
- `internal/hubview/pages.go`: the hub lookup with its 404, 409 and 422 answers, the root redirect, the layout frame, stylesheet and panel routes
- `internal/hubview/server_test.go`: TestServer and the send helper, which checks every response's headers and HTML

## Batch 05-hubview-lifecycle, attempt 1

hubview.Run has no caller yet. The CLI must pass LockWait, IdleBound, ShutdownBound, KeepIdentity (ReexecEnv present, then unset it),
CheckHub, ListHubs, CheckBinary (selfexec.New().CheckWith), Log, Now and After; only Setenv may be nil.
hubview exports no default durations, and Run neither opens nor truncates Paths.Log.
The card gate's comment lint flags a comment sentence wrapped across lines; keep each sentence or clause on its own line.
internal/hubview/layout_test.go is still not gofmt-clean.
The card gate ran tier0, plus tier1 over the packages of the edited cmd/lym test file; tier2 and up did not run.

Reads:
- `internal/hubview/run.go`: Options, Run, ErrRunning, ReexecEnv and the watch loop
- `internal/hubview/state.go`: StatePaths, Paths(stateDir), State, HandedHub, ReadState, Live and WriteLauncher(paths, st, shortname)

## Batch 06-viewcli-hub-list, attempt 1

internal/viewcli.listHubs and checkHandedHub have no production caller until the verbs wire them.
The card gate skips TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, so it did not check that.
The card gate ran tier0 guards and tier1 over internal/viewcli; tier2 and up did not run.

Reads:
- `internal/viewcli/hubs.go`: listHubs(stateDir, handed) []hubview.Hub, the ListHubs seam, and checkHandedHub(path) (string, error), the CheckHub seam
- `internal/viewcli/hubs_test.go`: TestListHubs (tier1): hubforge hubs, a machine record and a hubview server over listHubs
- `internal/hubview/server.go` lines 51-104: ServerConfig and NewServer

## Batch 07-viewcli-verbs, attempt 1

`lym view open` and `serve` are wired; hubview.Run and viewcli's listHubs and checkHandedHub now have production callers.
TestSpawnObservability_ProductionSpawnsAreLogged needs internal/logger imported in every file that calls exec.Command; the card gate skips that guard, so run it by name.
TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain (tier1) has not run over the hub view; tier2 and up did not run.
The server's shutdown bound is 30 seconds, a constant in internal/viewcli/cli.go.

Reads:
- `internal/viewcli/cli.go`: Command, refuseRunAgent, serve, serveOptions and the server's production bounds
- `internal/viewcli/open.go`: open: openDeps, runOpen, handToServer, handHub, spawnServer, awaitOpener
- `docs/hub-view.md`: the hub view's first page: server, trust boundary, URLs, layouts and panels
