# Card 7 — viewcli-verbs

**Create:**
- `docs/hub-view.md`
- `internal/viewcli/opener_linux.go`
- `internal/viewcli/opener_windows.go`
- `plan:internal/viewcli#Command` -> `func Command() *cobra.Command`
- `plan:internal/viewcli#refuseRunAgent` -> `func refuseRunAgent(verb string) error`
- `plan:internal/viewcli#serveOptions` -> `func serveOptions(stateDir string, idleBound, lockWait time.Duration) hubview.Options`
- `plan:internal/viewcli#openDeps` -> `type openDeps struct`
- `plan:internal/viewcli#runOpen` -> `func runOpen(deps openDeps) (openResult, error)`
- `plan:internal/viewcli#openResult` -> `type openResult struct`
- `plan:internal/viewcli#spawnServer` -> `func spawnServer(dir, logPath string) error`
- `plan:internal/viewcli#handHub` -> `func handHub(st hubview.State, hubPath string) error`
- `plan:internal/viewcli#TestViewVerbs_RefuseARunAgent` -> `func TestViewVerbs_RefuseARunAgent(t *testing.T)`
- `plan:internal/viewcli#TestViewServe_HoldsOneServerAndEndsIdle` -> `func TestViewServe_HoldsOneServerAndEndsIdle(t *testing.T)`

**Edit:**
- `internal/viewcli/doc.go`
- `docs/design/gui/spec.md`
- `docs/research/gui-contents-research.md`
- `docs/research/README.md`
- `cmd/lym#newRoot`

**Extends:**
- `cmd/lym#excludedModules`
- `pattern/PATTERN-cli-cobra.md`
- `docs/overview.md`

**Uses:**
- `plan:internal/viewcli#listHubs`
- `plan:internal/viewcli#checkHandedHub`
- `plan:internal/hubview#Run`
- `plan:internal/hubview#Paths`
- `plan:internal/hubview#ReadState`
- `plan:internal/hubview#Live`
- `plan:internal/hubview#WriteLauncher`
- `plan:internal/hubview#ReexecEnv`
- `plan:internal/hubview#CookieName`
- `plan:internal/hubview#HubsRoute`
- `plan:internal/lymdirs#HubViewDirName`
- `internal/boardengine#IsRunAgentSession`
- `internal/agentname#StrandNameEnv`
- `internal/standalonestate#UserStateDir`
- `internal/selfexec#LymBinary`
- `internal/proc#ReapInheritedChildren`
- `internal/lymcwd#Resolve`
- `internal/hubforge#CopyHub`
- `internal/testkit/lymbin#Build`
- `internal/testkit/lymbin#RunWithEnv`

**Intent:** Add the cobra subtree `lym view` with `open` and `serve` (D1), mounted in `cmd/lym/main.go` per PATTERN-cli-cobra.

`Command()` returns the group `view`, with no audience, holding `serve` (audience `internal`) and `open` (audience `operator`), each with a lower-case `Short`, a `Long` under the cap and `cobra.NoArgs`.
Both verbs first run `refuseRunAgent`, which refuses a strand name `boardengine.IsRunAgentSession` reads as a run agent's, from `agentname.StrandNameEnv`,
naming the verb, that the hub view is the operator's tool, and the way forward to ask the orch or the operator to run `lym view open`, as `lym board serve` does.
The refusal keeps a run's agent from running the verbs, and guards neither the token, the routes nor `/hubs` (D2's bound).
Neither verb carries the run-process annotation, so the root marks neither as a run's own process and a pause holds neither.

`serve` resolves the per-user state directory with `standalonestate.UserStateDir` and runs `hubview.Run` with `serveOptions`:
`Paths` under it, `KeepIdentity` when `hubview.ReexecEnv` is set (which it then unsets), `CheckHub: checkHandedHub`, `ListHubs` over `listHubs`, `CheckBinary: selfexec.New().CheckWith`,
the production bounds named as constants (a 30-minute idle bound and a 5-second `LockWait`, both as the board server's), `Log: os.Stderr`, `time.Now` and `time.After`.
It calls `proc.ReapInheritedChildren` before `hubview.Run`, and so before `serve` starts a child of its own,
since a re-exec'd image keeps the children of the image it replaced (PATTERN-child-processes);
a failure is logged through `internal/logger` and `serve` goes on.
Its hidden flag `--idle-bound <duration>` replaces the idle bound; it only shortens or lengthens how long this server lives unused, is floored at one second with one warning, and reaches nothing else.
Its hidden flag `--lock-wait <duration>` replaces `LockWait`; it only changes how long this serve waits for the lock before it is refused.
A second serve while one holds the lock is refused, exit non-zero, naming the running server's pid from the state file and `lym view open` as the way to reach it.
SIGINT and SIGTERM end it cleanly.

`open` resolves the working directory's hub through `lymcwd.Resolve`, refusing outside a hub's worktree with the way forward to run it from one.
It reads `hubview.Live`; with no server it spawns one through `spawnServer`: `selfexec.LymBinary` names the binary, `view serve` runs detached through `proc.Detach` in the state directory,
its stderr appended to `server.log`, the spawn logged through `internal/logger` at `Info` and reaped with `proc.Reap`, per PATTERN-child-processes.
A spawn that fails is refused naming the server log and the way forward to check that lym runs from this shell, read the log, then run `lym view open` again.
It waits a bounded 15 seconds, polling each second, for a state whose process runs and whose lock is held, skipping a previous server's token when it spawned one;
past the bound it refuses naming the server log, whose first line holds the pid, and the way forward to end that process if it hangs and run `lym view open` again, which then finds the lock held and skips no token.
It then hands its hub with `handHub`: a `POST` of the hub path to `HubsRoute` carrying the cookie `CookieName(port)` with the token and the server's own `Origin`, which doubles as the probe.
A hand that reaches no server is tried again at the next poll, within the same bound, with the state read anew,
since a starting server holds the lock before it binds, while the file still holds the previous server's record.
A refused hand names the server's cause and its way forward. It writes the launcher with the hub's shortname through `hubview.WriteLauncher` and starts the browser opener on it,
`xdg-open` on Linux and the Windows opener, each start logged, as `internal/boardcli`'s openers do, waited on as long as the keep-warm cap allows for a named session;
an opener that fails is refused naming the launcher and the way forward to open it in a browser by hand.
It prints `{"ok":true,"address":"http://127.0.0.1:<port>/","launcher":"<path>","started":<bool>}`; the address carries no token.

`cmd/lym/main.go`'s `newRoot` adds `viewcli.Command()` to `root.AddCommand`, which `TestRegistration_AllModulesRegistered` and the `newRoot` walks of `clitree_test.go` then check,
and adds `view` to the Available modules list in `root.Long`.
`excludedModules` in `cmd/lym/sandbox_coverage_test.go` adds `view` with the reason: `open` starts a machine-wide server and a browser and `serve` binds a loopback port for the whole machine, which no sandbox scenario may do; exercised by internal/viewcli's and internal/hubview's own tests instead.
`pattern/PATTERN-cli-cobra.md`'s Package naming deviations add: `viewcli` uses `internal/hubview` and calls the functions of `hubgeom`, `hubregistry`, `fabricengine`, `fabriclayout`, `boardengine`, `standalonestate`, `selfexec`, `proc` and `logger`, with no `viewengine`.
`docs/hub-view.md` is the first page of the hub view: the server and its lifecycle, the trust boundary and its bound, the URLs, the `view` config module and its layouts, and the panels;
hub-view-board-cost completes it. `docs/overview.md`'s package tree gains `internal/viewcli/` and `internal/viewconfig/` is already there; its Modules list gains a `view` bullet naming `lym view open` and `lym view serve` and linking `docs/hub-view.md`.
`docs/design/gui/spec.md`'s layout URLs become `/h/<shortname>/l/<layout>`, pointing to `docs/hub-view.md` for the URL scheme, and its Panel sizes table gains the `hubs` panel at 3×2.
The hub view acts on the study `docs/research/gui-contents-research.md`, so its preamble's `status` becomes `acted-on` with an `outcome` naming `lym view` and `docs/hub-view.md` as the frame built on it, the panels to follow,
and its index entry in `docs/research/README.md` takes the same outcome, per PATTERN-research-preamble; the rest of the report stays as it was.
`doc.go` adds the verbs.

`TestViewVerbs_RefuseARunAgent` is tier0: it runs `lym view serve` and `lym view open` through `clihelp.Execute(Command(), …)` with `LYM_STRAND_NAME` set to a run agent's strand name,
and asserts each refusal names the verb, the operator's tool and `lym view open`. It sets the environment, so it is not parallel. It adds under 0.2 seconds to one tier0 run.
`TestViewServe_HoldsOneServerAndEndsIdle` is tier1 and Linux-only. Each call runs the built binary through `lymbin.RunWithEnv` with `LYM_STATE_HOME` set to a temporary directory, an empty strand name,
and a `PATH` whose stub `xdg-open` records the launcher path it is handed, as `internal/boardcli`'s open test does;
since `standalonestate.UserStateDir` appends `lym` to `LYM_STATE_HOME`, the test reads the files at `hubview.Paths(filepath.Join(<that directory>, "lym"))`.
It starts `lym view serve --idle-bound 10s` in a goroutine from a temporary working directory, waits for the state file and reads its pid, token and port.
From the moment the state file appears it sends the server an authorized request every second,
`GET /` at `127.0.0.1:<port>` with the cookie `hubview.CookieName(port)` set to the state file's token,
so the first server stays busy while the next two calls run, however long the second serve waits for the lock.
It runs `lym view open` from the prime worktree of a `hubforge.CopyHub` hub
and asserts `started` false, the state file's `Hubs` holding that hub's path, and the recorded launcher of mode 0600;
it sees a second `lym view serve --lock-wait 100ms` refused naming the first's pid;
it then stops sending and sees the first end within a generous deadline of a minute, its lock then free.

**ImpactSummary:** Mounts one new root subtree and lists it in the sandbox exclusions; adds docs, the design spec's URLs, the study's preamble and a PATTERN background line, and no existing verb changes.
