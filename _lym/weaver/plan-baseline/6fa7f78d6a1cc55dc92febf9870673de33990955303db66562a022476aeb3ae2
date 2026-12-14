# Card 8 — the header H1 to H5 with the autonomy and tenting switches

**Create:**
- `plan:internal/hubview#HeaderFacts` -> `type HeaderFacts struct`
- `plan:internal/hubview#AccountWindow` -> `type AccountWindow struct`
- `plan:internal/hubview#Daemon` -> `type Daemon struct`
- `plan:internal/hubview#headerTemplate` -> `var headerTemplate *template.Template`
- `plan:internal/hubview#Server.serveHeader` -> `func (s *Server) serveHeader(w http.ResponseWriter, r *http.Request)`
- `plan:internal/hubview#Server.serveAutonomy` -> `func (s *Server) serveAutonomy(w http.ResponseWriter, r *http.Request)`
- `plan:internal/viewcli#readHeader` -> `func readHeader(prime *lymcwd.Location) (hubview.HeaderFacts, error)`
- `plan:internal/viewcli#autonomySetter` -> `func autonomySetter(prime *lymcwd.Location) func(level stopclass.Level, env []string, started func(pid int)) error`
- `plan:internal/viewcli#TestViewHeader_SwitchesWriteTheirSettingsAndHoldTheReexec` -> `func TestViewHeader_SwitchesWriteTheirSettingsAndHoldTheReexec(t *testing.T)`
- `internal/hubview/templates/header.html`

**Edit:**
- `internal/hubview#Hub`
- `internal/hubview#NewServer`
- `internal/hubview#actionTable`
- `internal/hubview#framePage`
- `internal/hubview#Server.serveLayout`
- `internal/hubview/templates/frame.html`
- `internal/hubview/static/view.css`
- `internal/hubview/doc.go`
- `internal/viewcli#readHub`
- `internal/viewcli#listHubs`
- `docs/hub-view.md`

**Uses:**
- `plan:internal/hubgeom#SetAutonomy`
- `internal/hubgeom#ReadAccountOverview`
- `internal/hubgeom#DobbyStart`
- `internal/hubgeom#AutonomyQuietly`
- `internal/viewcli#startBuiltServer`
- `internal/viewcli#postAction`
- `internal/viewcli#seedHaltedRun`
- `plan:internal/hubview#ViewWhy`

**After:**
- `3-hubgeom-autonomy-setter`
- `7-hubview-action-runner`

**Intent:**
D10's header, on every page of a hub, above the layout's tiles.

What it shows, redrawn from the hub's records at each refresh (`GET /h/<shortname>/header`, loaded by the frame with the panels' trigger, `templates/header.html`):
- H1: the hub's run counts by state, read from `hub.runs()`, as plain counts, since the Runs layout does not exist yet.
- H2: the hub's held gate slots and waiters, through `readHubGate`, and the farm up or down from whether its listener mirrors a queue (`readFarmQueue`).
- H3: one dot per dobby and orch of the prime and of each local beam, live or not, with the beam count.
- H4: one bar per window of each account the account overview returns, with its used share and its reset time; no bar when no engine keeps accounts.
- H5: `OperatorCount(InboxItems(runs))`, the inbox items the operator settles, linked to the hub's Now layout.
- The autonomy switch, off, halts or full, at the prime's `beam.autonomy`, and the tenting switch, `on` or `off`, at `shuttle.tenting`.

`HeaderFacts` carries what the CLI reads from the prime: `Daemons []Daemon` (name, dobby live, orch live), `Beams int`, `Accounts []AccountWindow` (account, window label, used percent, reset time), `AccountsKept bool`, `Autonomy stopclass.Level` and `Tenting bool`.
`Hub` gains `ReadHeader func() (HeaderFacts, error)` and `SetAutonomy func(level stopclass.Level, env []string, started func(pid int)) error`, both built by viewcli, so hubview imports no `lymcwd`, `hubgeom` or engine package.
A header whose facts do not read shows the one-line cause in their place, and H1, H2 and H5 still show.

viewcli's `readHeader(prime)`:
- reads the dobby of the prime and of each beam `hubgeom.DobbyStart(prime).Beams()` lists through `dobbyengine.Live`, and each orch through `orchcli.OrchLive`, as `lym beam status` reads them;
- maps `hubgeom.ReadAccountOverview(prime)`'s accounts and their read windows to `AccountWindow`s, with `AccountsKept` its `kept`;
- reads the prime's level with `hubgeom.AutonomyQuietly(prime, prime.WorktreeName)` and `shuttle.tenting` from the prime's shuttle config, as `readAsking` loads it.
`readHub` and `listHubs` set both seams on every hub with a prime.

The autonomy switch (`POST /h/<shortname>/autonomy`, field `level`, `serveAutonomy`) is the one action the view runs in process:
- The level must be one of `stopclass.Levels()`, else 422.
- It takes `lifecycle.begin` with the key `<shortname>/autonomy` of the page's hub and a note naming the autonomy write and, once known, its child's pid.
  While closing it answers 409, the closing 409 naming that pid when the write still runs; while a write of this hub still runs, a second post answers `begin`'s 422 naming that pid and starts none.
- It calls `hub.SetAutonomy` with `childEnv(os.Environ())` in a goroutine of the server, which records the pid `started` hands it; the request waits at most `Options.ActionWait`.
  Past it the switch shows the write as still running with the child's pid for the operator to end, since that `lym config` child registers in no `runproc` directory and has no end action.
- `autonomySetter(prime)` calls `hubgeom.SetAutonomy(prime, level, hubview.ViewWhy, selfexec.LymBinary, env, started)`, converting the level to `dobbyengine.AutonomyLevel`, and then `reedengine.RequestBarRefresh(prime.HubPath)`, as reed's verb does.
  The setter's lock serialises a click in the view with one on the bar, and a click on the level already set writes nothing.
- The switch redraws from the level the next header read gives, never from the click.

The tenting switch is a row of card 7's action table, `tenting`: `config shuttle --layer default --set tenting=<true|false> --why <why>` in the prime, owner `runproc.HubOwner`, its value checked to `true` or `false`.
`shuttle.tenting` is a confinement key, taken only in the hub's default layer (`internal/configengine/layers.go`), so the switch is the hub's tenting; it shows `on` and `off` and redraws from the setting.
Its child is a flight under the key `tenting`, read through `PanelRequest.Flights` as an inbox item's is: while it runs the switch is disabled, shows `running since <age>` and offers the end action (`POST /h/<shortname>/end` with that key), and a refusal it ended with shows under the switch.

Bound: both switches write only their one key, with the why `the hub view`, through the same writers reed's buttons and `lym config` use, keeping their locks and refusals.

Docs: `docs/hub-view.md` gains the header's section: H1 to H5, the two switches, the still-running write with its pid, and that every setting the view writes carries a why naming the hub view.
Its URL table gains `GET /h/<shortname>/header` and `POST /h/<shortname>/autonomy`.
`doc.go` of `internal/hubview` names the header and its two seams.

Test: `TestViewHeader_SwitchesWriteTheirSettingsAndHoldTheReexec` (tier1, package `viewcli`, Linux-only) runs `lym view serve --action-wait 1s` from a copy of the built binary in a temp directory, hands it a hubforge hub with the two halted runs of card 7's test, and:
- (D10) posts `level=full`: the prime's `hubgeom.Autonomy` reads `full`, the hub's event record (read through `internal/hubevents`) holds the write with the why `the hub view`, and the next header shows `full`;
  posts `tenting` `true`, then `false`: the hub's default-layer `shuttle.yaml` holds each value in turn, and the header shows `on`, then `off`;
- (D11) the header's H5 counts 1, the operator's halt, not the orch's;
- (D1, a child in flight) takes the hub's board write lock (`fabricengine.BoltLockPath(boardDir, fabriclayout.BoardWriteLockFile)`, held through `lock.AcquireWriteLock`), posts `tenting` `true` and sees it still running; replaces the binary with a fresh copy; sees, over several watch wakes, the server not re-exec'd (its log holds one `lym view serve pid` line) and a new post answer 409 naming the restart;
  sees the header show the switch running with its end action; makes the board dir's `shuttle.yaml` unreadable with `permkit.Chmod(t, path, 0)` and frees the lock, so the child's write refuses at its read under the lock; then sees the server answer again on the same port with the same token, its log holding a second `lym view serve pid` line;
  restores the file's mode with `permkit.Chmod`, since the header's facts read that file, and sees the next header still showing the child's refusal under the switch;
- (D1, the in-process write) takes the lock again, posts `level=halts` and sees the switch name the write's pid; a second `level` post answers 422; replaces the binary again, sees no re-exec while the write waits, frees the lock, and sees the re-exec once the write ended, on the same port with the same token.

**ImpactSummary:** New header fragment, route and template in hubview with two new Hub seams that viewcli fills, one more action table row; the frame gains a header slot and the existing panels are unchanged.

**Commit:** 8: hub view: the header with its autonomy and tenting switches
