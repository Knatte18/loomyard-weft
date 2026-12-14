# Card 5 — hubview-lifecycle

**Create:**
- `plan:internal/lymdirs#HubViewDirName` -> `const HubViewDirName = "hub-view"`
- `plan:internal/hubview#StatePaths` -> `type StatePaths struct`
- `plan:internal/hubview#Paths` -> `func Paths(stateDir string) StatePaths`
- `plan:internal/hubview#State` -> `type State struct`
- `plan:internal/hubview#HandedHub` -> `type HandedHub struct`
- `plan:internal/hubview#ReadState` -> `func ReadState(paths StatePaths) (State, bool, error)`
- `plan:internal/hubview#Live` -> `func Live(paths StatePaths) (bool, error)`
- `plan:internal/hubview#WriteLauncher` -> `func WriteLauncher(paths StatePaths, st State, shortname string) (string, error)`
- `plan:internal/hubview#hardenFile` -> `func hardenFile(path string) error`
- `plan:internal/hubview#ReexecEnv` -> `const ReexecEnv = "LYM_VIEW_REEXEC"`
- `plan:internal/hubview#ErrRunning` -> `var ErrRunning error`
- `plan:internal/hubview#Options` -> `type Options struct`
- `plan:internal/hubview#Run` -> `func Run(ctx context.Context, opts Options) error`
- `plan:internal/hubview#watchServer` -> `func watchServer(ctx context.Context, opts Options, server *Server) string`
- `plan:internal/hubview#TestRun` -> `func TestRun(t *testing.T)`

**Edit:**
- `internal/hubview/doc.go`

**Extends:**
- `internal/lymdirs/doc.go`
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `plan:internal/hubview#NewServer`
- `plan:internal/hubview#Server.lastRequest`
- `plan:internal/hubview#Server.handed`
- `internal/lock#AcquireWriteLockWithin`
- `internal/selfexec#Watcher.CheckWith`
- `internal/boardserve/owneronly_other.go`
- `internal/boardserve/owneronly_windows.go`

**Intent:** Add the hub view server's lifecycle (D1 bar the action holds, which hub-view-actions builds).

`lymdirs.HubViewDirName` names the server's directory under the per-user lym state directory, per PATTERN-lym-files; `lymdirs/doc.go` adds it to the names under that directory,
and `pattern/PATTERN-lym-files.md`'s Machine-wide state gains its bullet: the hub view's directory `lymdirs.HubViewDirName` holds the machine-wide server's owner-only state file with its token, its locks, launcher page and log.
`Paths(stateDir)` gives the files in `<stateDir>/hub-view/`: `state.json`, its lock `state.lock`, the single-instance lock `server.lock`, `launcher.html` and `server.log`.
`State` is the owner-only record: `PID`, `Token`, `Port` (the port of a server without dev mode), `DevDir` and `DevPorts` (D15's, read and kept, written empty here),
and `Hubs []HandedHub`, each `Path` with a `Dev` mark for a path a dev-mode server took.
The input that reaches the `Dev` and `DevPorts` branches is a state file a dev-mode server of D15, which hub-view-dev builds, left behind; this part writes neither.
It is read and written through `internal/state`, so an unknown key survives a rewrite (PATTERN-tolerant-records), and the file and the launcher are made readable by their owner alone
by `hardenFile`, declared per platform in `owneronly_other.go` and `owneronly_windows.go` of the package, as `internal/boardserve`'s `hardenFile` is.
`Live` reports whether a server holds `server.lock`, tried without blocking, and a missing directory reads not live and is not created.
`WriteLauncher` writes `launcher.html`, owner-only, whose script replaces its location with `http://127.0.0.1:<port>/auth?token=<token>&hub=<shortname>` (D2), and returns its path.

`Options` holds `Paths`, `LockWait`, `IdleBound`, `ShutdownBound`, `KeepIdentity` (set by the CLI when `ReexecEnv` is in its environment), `CheckHub` (D3's check, from the CLI), `ListHubs`,
`CheckBinary func(beforeExec func(), failed func(error))` (production: `selfexec.New().CheckWith`), `Setenv func(key, value string) error` (nil is `os.Setenv`), `Log`, `Now` and `After`.
`KeepIdentity` lets a fresh serve keep the previous token; a process that sets `ReexecEnv` to get it already reads that token in the owner-only state file, so it lets through nothing D2's bound does not.
`Run`:
1. Takes `server.lock` within `LockWait`; a held lock returns `ErrRunning`, having written nothing. The input is a second `lym view serve` while one runs.
2. Reads the previous `State` and writes nothing. A fresh serve keeps the handed paths that pass `CheckHub`, drops every path marked `Dev`, keeps `DevDir` and `DevPorts`, and draws a new token;
   with `KeepIdentity` it keeps the token too.
3. Binds `127.0.0.1` on the previous `Port` when it is free and not one of `DevPorts`, otherwise on a free port that is not one of them, so a server without dev mode never binds a dev-mode server's port.
   It never binds any other address. It then writes the whole record once, `PID`, `Token`, `Port`, the kept `Hubs`, `DevDir` and `DevPorts`, and logs its pid to `Log`.
   No write precedes the bind, so the file never names a new token before its port is bound,
   and a hub reached only through `open` stays listed across an idle exit.
4. Serves `NewServer` with `HandedChanged` rewriting the state file's `Hubs`.
5. Runs `watchServer`, the one unbounded wait: it wakes on `After` from one second, doubling to eight while no authorized request came since its previous wake, back to one second on one.
   Each wake calls `CheckBinary`; its `beforeExec` sets `ReexecEnv` through `Setenv`, writes the state file, and closes the listener, the HTTP server and the lock,
   so the re-exec'd image takes the same lock, port and token, and open pages go on refreshing.
   Its `failed` logs the exec's error and ends `Run`, returning that error: the listener and lock are already closed, so the server cannot go on,
   and the next `lym view open` finds the lock free and starts a fresh server.
   `internal/lock`'s `FileLock` opens through `os.OpenFile`, which sets close-on-exec, so no lock descriptor survives the exec;
   a serve that takes the lock in that window wins and the re-exec'd image returns `ErrRunning`, and the old pages show `view.js`'s `lym view open` line.
   Each wake ends the server once `Now` less `lastRequest` reaches `IdleBound`.
6. On exit it stops taking connections, waits up to `ShutdownBound` for requests in flight, then releases the lock and returns.
The server is no run's process and no hub's, so it registers in no `runproc` directory; its state file is its record.
This part holds no action, so the hold of the re-exec and the idle exit on actions in flight, and the closing 409, stay hub-view-actions'.

`Run` and `watchServer` live in `internal/hubview/run.go`.
`cmd/lym/daemonwakeups_test.go`'s `unboundedWaitFiles` gains `internal/hubview/run.go`, and `pattern/PATTERN-daemon-wakeups.md`'s Unbounded waits gain its bullet:
the hub view's watch loop in `internal/hubview`, from one second doubling to eight while no authorized request comes, each wake checking whether the binary was replaced and whether the idle bound passed; it spawns nothing.
`doc.go` gains the lifecycle.

`TestRun` is tier0 and drives `Run` with a fake clock, a fake `CheckBinary` and a `Setenv` that records its calls over a temporary state directory, as `internal/boardserve`'s `TestRun` does, on a real loopback listener;
no row touches the process environment, so its subtests stay parallel. Its rows:
a fresh serve over a state file naming a handed path `CheckHub` accepts, one it refuses and one marked `Dev` keeps the first alone, draws a new token and writes the file owner-only;
a second `Run` while the first holds the lock returns `ErrRunning`;
a `CheckBinary` that calls `beforeExec` and then `failed` makes `Run` return that error with the lock free,
with `ReexecEnv` recorded through `Setenv` and the state file holding the same token and port,
and a following `Run` with `KeepIdentity` serves on that port with that token;
a previous port listed in `DevPorts` is not bound;
`WriteLauncher` writes a file of mode 0600 whose target is exactly `http://127.0.0.1:<port>/auth?token=<token>&hub=<shortname>`;
and the server ends once the fake clock, started at the server's build, passes `IdleBound` with no authorized request.
It adds under 2 seconds to one tier0 run.

**ImpactSummary:** Adds one lymdirs name, one listed wait file and two PATTERN background bullets; the new lifecycle has no caller until the CLI mounts it.
