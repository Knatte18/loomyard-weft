# Card 7 — The broker's handler places the caller, ends strands and spawns host runners

**Create:**
- `plan:internal/strandbroker#Handler` -> `type Handler struct`
- `plan:internal/strandbroker#Deps` -> `type Deps struct`
- `plan:internal/strandbroker#New` -> `func New(deps Deps) *Handler`
- `plan:internal/strandbroker#Handler.Serve` -> `func (h *Handler) Serve(verb string, peer creelengine.BrokerPeer, request json.RawMessage) (json.RawMessage, error)`
- `plan:internal/strandbroker#Handler.facts` -> `func (h *Handler) facts() (Facts, error)`
- `plan:internal/strandbroker#Handler.end` -> `func (h *Handler) end(action Action) error`
- `plan:internal/strandbroker#Handler.spawnRunner` -> `func (h *Handler) spawnRunner(action Action, prompt string) (Answer, error)`
- `plan:internal/runproc#RoleBrokerRunner` -> `const RoleBrokerRunner = "broker-runner"`

**Edit:**
- `internal/runproc/doc.go`

**Extends:**
- `internal/strandbroker/doc.go`

**Uses:**
- `plan:internal/strandbroker#Place`
- `plan:internal/strandbroker#Decide`
- `plan:internal/strandbroker#RunnerVerb`
- `plan:internal/strandbroker#WriteRunRequest`
- `plan:internal/strandbroker#ReadRunResult`
- `plan:internal/creelengine#Broker`
- `plan:internal/creelengine#BrokerPeer`
- `plan:internal/reedengine#ScanStrandIdentities`
- `plan:internal/reedengine#ServerPanes.Bindings`
- `plan:internal/reedengine#Engine.TakePanesFromRecords`
- `internal/reedengine#Engine.ListServerPanes`
- `internal/reedengine#Engine.RemoveStrand`
- `internal/shuttleengine#Runner.StopStrand`
- `internal/runproc#ChildRecord`
- `internal/runproc#End`
- `internal/loomengine#IsDriverStrand`

**After:**
- `2-reed-record-pane-ops`
- `6-strandbroker-rules`

**Intent:**
The I/O shell over card 6's rules: it is creelengine's `Broker` the daemon mounts (card 9).
The commit carries a `Pattern-Departure:` trailer naming `PATTERN-lym-files`, as card 6's does.

`Deps` holds the hub path and `Wire func(location *lymcwd.Location) (*reedengine.Engine, *shuttleengine.Runner, error)`, which creelcli fills from its own worktree wiring (card 9), and `ParentPID func(int) (int, bool)`.
`New` keeps them.

`Serve` decodes the request as card 6's `Request`, refusing bytes that do not decode, then:
1. reads the prime's reed engine through `Wire`, its server panes through `ListServerPanes` and `Bindings`, and its socket path `reedengine.ServerSocketPath(engine.Socket())`;
2. walks the peer's ancestry through `ParentPID` and places the caller with `Place` over the records `ScanStrandIdentities` answers for that socket, converted to card 6's `Record`, each with `Driver` set to `loomengine.IsDriverStrand` of the record's name, so no reed.json is read to place a caller or pick a driver;
3. polls `peer.Gone` after those reads, refusing a peer that exited, so a reused pid never stands for it;
4. gathers the rest of `Facts` in `facts`: `Program` true when the peer's `Program` claim is non-empty, `Panes` as the live panes `Bindings` answers converted to card 6's `Pane`, the hub's worktrees with `fabricengine.ReadOriginFor`'s parent worktree each, `shuttle.tenting` from the prime's shuttle config, `tenting.Look()` and `tenting.Absence()`, the registered provider engines, and every broker run under `lymdirs.BrokerRunDirName` whose request names this daemon's hub, with its request, its result and whether a `runproc` record of `RoleBrokerRunner` under its owner names its directory;
5. calls `Decide` and carries out the `Action`, answering card 6's `Answer` as JSON.

`list` answers the action's listing, each strand with its run directory from `shuttleengine.FindRun` over the target worktree.
`end` wires the target worktree, calls `TakePanesFromRecords` on its engine (card 2), stops each strand of the action through the runner's `StopStrand`, then removes it with `RemoveStrand` when it is still listed, as teardown does.
An action with an empty binding removes the strand and kills no pane, since the engine takes its pane from the record.
An orch's end of every strand of a run it parents then ends the run's registered processes with `runproc.End` over `fabriclayout.RunProcDir(hub)`, the target's slug as owner and the daemon's own pid as caller, as `Teardown.endOwnedProcesses` does for a pair (`internal/pairteardown/teardown.go`), and kills the run's tmux session through the target engine as teardown does.
`start` and `relaunch` call `spawnRunner`.

`spawnRunner` mints a run id, writes the request (hub path, target, starter, owner, kind, spec, attempt, relaunch kind and target GUID) and the prompt with `WriteRunRequest` under `RunDir(id)`, and starts `lym loom broker-run <dir>` detached:
the binary from `selfexec.LymBinary`, `Dir` the target worktree's anchor, `proc.Detach`, the environment of the daemon with `agentname.StrandNameEnv` set to the caller's name so the strands the runner adds record the caller as starter, the spawn logged at Info through `internal/logger`, the child reaped with `proc.Reap`,
and registered with `runproc.Register(fabriclayout.RunProcDir(hub), owner, runproc.ChildRecord(pid, runproc.RoleBrokerRunner, argv))`.
The argv carries only the run directory, which the broker built; no caller value reaches it, and the prompt never rides in argv.
It answers the run id and the target's shuttle run directory under its `.lym`, `shuttleengine.RunDirRoot` over the target's anchor:
the run's own directory beneath it is created by shuttle inside the runner (`createRunDir`, `internal/shuttleengine/rundir.go:245`) after this answer, so the runner records it in its result, which `list` carries.
A `Join` action answers the joined run's id and spawns nothing.

What it lets through: a placed caller may start, end and relaunch strands within D4's scope; it types nothing, captures nothing and carries no command line.
Bound: the runner's PATH is the daemon's; `Decide` has already refused a start with no tenter found.

`RoleBrokerRunner` is the runproc role of a host runner.
`runproc`'s doc sentence naming the roles of the hub's own processes under `HubOwner` gains it, since a start in the prime registers the runner there.
It does not join `subjectPassSpared` (`internal/runproc/end.go:114-121`): a runner holds one run of its owner, so a subject's process end ends it with that owner's other processes, as D5's owner choice intends.
The shell's effects are tmux, a detached process and the daemon's peer, which no tier below tier2 reaches; card 6's `TestDecide` holds every rule it carries out, card 2's test holds the record-pane end, and card 8's test holds the runner's result, so this card adds no test.

**ImpactSummary:** one new role constant and one doc sentence in runproc, which no existing switch or list reads; the handler is new and reached only through card 9's daemon wiring.
