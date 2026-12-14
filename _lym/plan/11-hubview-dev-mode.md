# Card 11 — dev mode on serve and open

**Create:**
- `plan:internal/hubview#devFiles` -> `type devFiles struct`
- `plan:internal/hubview#devFiles.version` -> `func (d *devFiles) version() (string, error)`
- `plan:internal/hubview#PanelRequest.template` -> `func (r PanelRequest) template(name string, embedded *template.Template) (*template.Template, error)`
- `plan:internal/hubview#Server.serveDevVersion` -> `func (s *Server) serveDevVersion(w http.ResponseWriter, r *http.Request)`
- `plan:internal/hubview#stateRecord.setActions` -> `func (r *stateRecord) setActions(notes []string) error`
- `plan:internal/hubview#lifecycle.noted` -> `func (l *lifecycle) noted()`
- `plan:internal/hubview#State.ServingPort` -> `func (s State) ServingPort() int`
- `plan:internal/viewcli#awaitActionsAndEnd` -> `func awaitActionsAndEnd(paths hubview.StatePaths, limit time.Duration, note func(string)) error`
- `plan:internal/viewcli#TestViewOpen_SwitchesBetweenDevAndPlainServers` -> `func TestViewOpen_SwitchesBetweenDevAndPlainServers(t *testing.T)`
- `internal/hubview/static/dev.js`

**Edit:**
- `internal/hubview#ServerConfig`
- `internal/hubview#Server`
- `internal/hubview#NewServer`
- `internal/hubview#Server.ServeHTTP`
- `internal/hubview#Options`
- `internal/hubview#Run`
- `internal/hubview#startingState`
- `internal/hubview#stateRecord.setHanded`
- `internal/hubview#State`
- `internal/hubview#WriteLauncher`
- `internal/viewcli#handHub`
- `internal/viewcli#runOpen`
- `internal/hubview#serveStatic` -> `func serveStatic(dev *devFiles) http.HandlerFunc`
- `internal/hubview#writePage` -> `func writePage(w http.ResponseWriter, dev *devFiles, status int, name string, data any)`
- `internal/hubview#loadLayouts` -> `func loadLayouts(w http.ResponseWriter, dev *devFiles, hubs []Hub, hub Hub) (viewconfig.Config, bool)`
- `internal/hubview#Server.serveAuth`
- `internal/hubview#Server.serveRoot`
- `internal/hubview#Server.lookupHub`
- `internal/hubview#Server.serveHub`
- `internal/hubview#Server.serveStylesheet`
- `internal/hubview#Server.servePanel`
- `internal/hubview#PanelRequest`
- `internal/hubview#inboxPanel.Render`
- `internal/hubview#hubsPanel.Render`
- `internal/hubview#gateRunsPanel.Render`
- `plan:internal/hubview#farmPanel.Render`
- `plan:internal/hubview#Server.serveHeader`
- `plan:internal/hubview#Server.serveAutonomy`
- `plan:internal/hubview#lifecycle`
- `plan:internal/hubview#lifecycle.begin`
- `internal/hubview#framePage`
- `internal/hubview#Server.serveLayout`
- `internal/hubview_test#TestServer`
- `internal/hubview_test#TestRun`
- `internal/hubview/templates/frame.html`
- `internal/hubview/templates/header.html`
- `internal/hubview/doc.go`
- `internal/viewcli#serveCommand`
- `internal/viewcli#serveOptions`
- `internal/viewcli#openCommand`
- `internal/viewcli#openDeps`
- `internal/viewcli#resolveOpenDeps`
- `internal/viewcli#handToServer`
- `internal/viewcli#spawnServer` -> `func spawnServer(dir, logPath, devDir string) error`
- `internal/viewcli/doc.go`
- `docs/hub-view.md`

**Uses:**
- `internal/viewcli#startBuiltServer`
- `internal/viewcli#postAction`

**After:**
- `7-hubview-action-runner`
- `8-hubview-header-and-switches`
- `9-hubview-farm-panel`

**Intent:**
D15 whole: `--dev <dir>` on `lym view serve` and `lym view open`.

The dev-mode server (`Options.DevDir`, `ServerConfig.DevDir`, a `*devFiles` over the directory held by `Server`; nil when no dev directory is set):
- It reads the templates, the static files and the layouts from the directory on each request instead of the embedded copies.
  `writePage`, `loadLayouts` and `serveStatic` take the server's `*devFiles` and read through it when it is set, and the embedded files when it is nil; their callers `Server.serveAuth`, `Server.serveRoot`, `Server.lookupHub`, `Server.serveHub`, `Server.serveLayout`, `Server.serveStylesheet` and `NewServer` pass it.
  `PanelRequest` gains the server's `*devFiles`, which `servePanel` sets, and `PanelRequest.template(name, embedded)` returns the directory's `templates/<name>` parsed anew when it is set and `embedded` otherwise.
  Every panel's `Render` (`inboxPanel`, `hubsPanel`, `gateRunsPanel`, `farmPanel`) and `Server.serveHeader` execute the template it returns.
  The directory holds `templates/`, `static/` and a `view.yaml` whose `layouts` serve every hub, in place of each hub's `view.layouts`.
- `GET /dev/version` (`serveDevVersion`) answers a digest of the directory's files' names, sizes and modification times; the served `static/dev.js`, loaded only on a dev-mode page, polls it on the panels' refresh and reloads the page when it changes.
- `ServeHTTP` refuses every POST but `HubsRoute` with 403 `the hub view runs in dev mode, which takes no action; run lym view open without --dev for a server that does`, so no action and no board write runs.
  `templates/frame.html`'s htmx-config gains `{"code":"403","swap":true,"error":false}` ahead of its `[45]..` entry, so a clicked action shows that refusal under the item.
- The header marks every page as dev mode: `serveHeader` passes the mark to `templates/header.html`.
- A hub path a dev-mode server takes through `/hubs` is persisted with `HandedHub.Dev` set, unless the record already holds it unmarked: `setHanded` marks a new path when the record's `DevDir` is set and keeps each kept path's mark.
  `startingState` drops the paths marked `Dev` only when `Options.DevDir` is empty; a dev-mode serve and its re-exec keep them, marks included.
- `startingState` takes `DevDir` from `Options.DevDir`, the serve's own `--dev`, empty without it; only a re-exec (`KeepIdentity`) keeps the previous record's, which equals its own.
  So a plain server started after a dev-mode one records no dev directory, and `setHanded` marks none of its paths.
  `DevPorts` stays kept across every serve.
- Its port: `State.Port` stays the port of a server without dev mode, and `State` gains `DevPort`, the port a dev-mode server serves on, zero in the record of a server without dev mode.
  A fresh dev-mode serve binds a free port other than `State.Port`; a dev-mode re-exec (`KeepIdentity`) binds the previous record's `DevPort`.
  Both are `listenLoopback` with `State.Port` excluded, and both record the bound port in `DevPort` and `DevPorts` and leave `Port` as it was.
  A server without dev mode binds and records `Port` as now, excluding every `DevPorts` port.
  `State.ServingPort()` returns `DevPort` when it is set and `Port` otherwise; `Run` passes it to `ServerConfig.Port`, and `WriteLauncher`, `handHub` and `runOpen` read it, so open and the launcher reach a running dev server.

`State` gains `Actions []string`, the notes of the actions in flight.
`lifecycle` gains a `changed func(notes []string)` field, called under its lock with `notes()` whenever `begin` registers an action or its end runs, and whenever `noted()` is called; `Run` sets it to `stateRecord.setActions`.
`serveAutonomy` calls `noted()` once its write's child pid is known, so the record names that pid.

`lym view open --dev <dir>` passes `--dev <dir>` to the server it spawns (`spawnServer`).
Against a running server whose `DevDir` differs from the one asked, `--dev <dir>` included and absent alike, open ends that server and starts one in the asked mode (`awaitActionsAndEnd`):
- It sends the server SIGTERM, which marks it closing under the lifecycle lock (card 7), so no action starts after the signal, and the server exits once no action is in flight.
- It then polls the server lock each `openPollInterval` until `hubview.Live` reads false, printing a waiting note that names each action `State.Actions` lists, the autonomy write's pid included, and goes on as against no server.
- `limit` caps the wait: zero waits until the server exits, and a named session such as an orch's passes its keep-warm cap, as `resolveOpenDeps` already reads it for the opener.
  At the cap open refuses: `the hub view server still waits for these actions: <notes>; end each with the end action on its item, or end the process the note names, then run lym view open again`.
The old pages show D1's `lym view open` mark.
A path open hands while the machine record lacks it is dropped by the next serve without `--dev`, and `lym view open` from that hub lists it again.

Bound: a writer of the dev directory, such as a run's agent editing its own worktree, serves script on the dev-mode server's origin, which the operator's browser runs with the cookie.
That script can read every panel and carry it off by navigating, which the record accepts; it can run no action, since the server refuses every POST but `/hubs`, and a path it hands is listed only while the server refuses every POST.
A script left in an old dev-mode tab posts to the new server with a foreign Origin, which `ServeHTTP` refuses, and cannot frame it (`frame-ancestors 'none'`).
`--dev` is the operator's flag: `refuseRunAgent` covers it.

Docs: `docs/hub-view.md` gains a dev mode section with the bound above; its state file row names the dev directory, the dev server's port, the dev ports and the actions in flight, and its URL table gains `GET /dev/version`.

Tests:
- `TestServer` (tier0) gains a subtest `DevMode` over a second server built with `ServerConfig.DevDir`, a temp dir holding copies of the frame and inbox templates and a `view.yaml`:
  a frame request, then a change to `templates/frame.html` and to `templates/inbox.html` on disk, then a second frame request and an inbox panel request that serve the changed templates;
  an action POST from the server's own Origin answers 403 naming dev mode and `lym view open`, while a `/hubs` POST answers 204 and its persisted list marks the path `Dev`.
  It adds about 0.1 seconds to one tier0 run.
- `TestRun`'s first subtest, whose previous record holds `DevDir: "/dev-dir"`, wants the fresh serve's state with an empty `DevDir` and the previous `DevPorts` kept.
- `TestRun` gains a subtest of a dev-mode serve over a record with a `Port` and a path marked `Dev`: the path is kept with its mark, the bound `DevPort` differs from `Port`, which stays, and a second serve with `KeepIdentity` binds the same `DevPort` and keeps the path.
  It adds about 0.1 seconds to one tier0 run.
- `TestViewOpen_SwitchesBetweenDevAndPlainServers` (tier1, package `viewcli`, Linux-only, with the stub `xdg-open` of the serve test) runs `lym view open --dev <dir>` and then `lym view open` from a hubforge hub's prime:
  the second open's server answers on a port other than the dev server's and records no dev directory, and a POST carrying the dev server's Origin and the new server's cookie is refused 403.

**ImpactSummary:** hubview gains a dev file source threaded through its page, panel, header, static and layout reads and their callers, a POST refusal and two state fields; serve marks itself closing on a stop and open waits for that through the lock; a server without --dev behaves as before.

**Commit:** 11: hub view: dev mode on serve and open
