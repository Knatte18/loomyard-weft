# Card 10 — peer-start-verb

**Create:**
- `plan:internal/peercli#sshPortFlag` -> `const sshPortFlag = "ssh-port"`
- `plan:internal/peercli#runStart` -> `func runStart(ctx context.Context, out io.Writer, d deps, sshPort string) int`
- `plan:internal/peercli#wslDistro` -> `func wslDistro() (string, bool)`
- `plan:internal/peercli#rootStepsNote` -> `func rootStepsNote(steps []peerengine.RootStep) string`
- `plan:internal/peercli#TestPeerStart` -> `func TestPeerStart(t *testing.T)`

**Edit:**
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#newCommand`
- `internal/peercli#setupNote`
- `internal/peercli#policyNote`
- `internal/peercli#farmUserNote`
- `internal/peercli#runApprove`
- `internal/peercli#runRevoke`
- `internal/peercli#runKeepOff`
- `internal/peercli#runServe`
- `internal/peercli#runList`
- `internal/peercli#newHarness`
- `internal/peercli#TestPeerVerbs`
- `internal/peercli/doc.go`

**Delete:**
- `internal/peercli#setupWayForward`

**Uses:**
- `plan:lymnet/peerengine#Start`
- `plan:lymnet/peerengine#LackingRootSteps`
- `plan:lymnet/peerengine#RecordPeerServiceStarted`
- `plan:lymnet/peerengine#HasFarmUser`
- `plan:lymnet/farmserve#UserUnits`
- `plan:lymnet/farmserve#PeerServiceUnit`
- `plan:lymnet/farmserve#OwnUserServerUnit`
- `plan:lymnet/farmserve#StartOwnUserServer`
- `plan:lymnet/farmserve#StartPeerService`
- `plan:lymnet/farmserve#OwnUserServes`
- `plan:lymnet/farmserve#ProbeOwnUser`
- `plan:lymnet/testkit/farmkit#NewSystemd`
- `plan:lymnet/testkit/farmkit#Systemd.SetState`
- `plan:lymnet/testkit/farmkit#Systemd.RefuseLinger`
- `plan:lymnet/testkit/farmkit#Systemd.NoBus`

**After:**
- `8-farm-process-units`
- `9-start-engine`

**Intent:** D11: `lym peer start` is the one start step, a cobra command of `peercli`; D10: it writes the restart; D9: verbs name it where a root step lags.

`newCommand` adds `start` with `--ssh-port`, the operator audience and a `Long` that names what it records, writes and starts, under the byte cap.
`runStart`:
refuses inside a tent (`d.inTent`), naming the way forward: run it from a shell outside the tent, or have the orch run it; it does not refuse under a strand;
refuses on WSL when `d.wsl` reads WSL with no distribution name (no `WSL_DISTRO_NAME`, as in an sshd login), since the Windows script and its `\\wsl.localhost\<distro>\…` path need the name; the way forward is to run it from the distribution's own terminal or through `wsl.exe -d <distro>`, each of which sets `WSL_DISTRO_NAME`;
calls `peerengine.Start` with the farm user (`d.farmUser`), the WSL distribution (`d.wsl`), the operator's login name, `--ssh-port`, and the hub records' shell pattern and hub-path key built from `standalonestate.HomeStateSubdir`, `standalonestate.LymDirName`, `lymdirs.HubsDirName`, `hubregistry.RecordFileName` and `hubregistry.HubPathKey`;
in the exception, a WSL distribution with neither a farm user nor a mode, starts nothing, leaves `PeerService` unset and prints the Windows script as the missing root step, whose last step runs `lym peer start` again;
otherwise, on a machine whose units read `Booted`, first keeps lingering (`KeepLinger`; a refusal adds the root step `loginctl enable-linger <user>`), since lingering starts the user manager a later `systemctl --user` call needs,
then keeps the peer service's unit and, in own-user mode, the farm server's (`Keep`), and starts each process through its unit, the farm server only once `ProbeOwnUser` passed, whose refusal it prints with its way forward, leaving the unit enabled and not started;
a unit that reads active is left as it is and reported running;
in own-user mode where the farm server's unit is not active and `OwnUserServes` reads a server that runs, that server runs outside the unit: it keeps the unit enabled, does not start it and says so, naming the server's pid, `kill <pid>`, and the next boot or the next `lym machine start` once that server ended;
where a `systemctl --user` call returns `ErrNoUserBus`, or on a machine without systemd, it starts the processes directly through `StartPeerService` and `StartOwnUserServer`, which runs the server's start probes, and on a bus failure prints the units as kept but not reachable, naming `lym peer start` again from a login shell;
then records `RecordPeerServiceStarted`.
`ServingOff` starts no own-user server; the peer service still starts.
It prints the mode, the port, the scripts' paths, each lacking root step with its command through `rootStepsNote`, the units and what started, and nothing else to do.
`deps` gains `wsl` (`wslDistro` in production: WSL when `WSL_DISTRO_NAME` is set or the `WSLInterop` file exists, with the name `WSL_DISTRO_NAME` holds), `operator` (the login name), `units` (`farmserve.UserUnitsOf` over the user's config home), `ownUserServes`, `probeOwnUser`, `startPeerService` and `startOwnUserServer`; `productionDeps` wires them, and `farmUser` to `peerengine.HasFarmUser`.

Bound: under a strand a first run may record the serving mode and the SSH port, write and enable the units, enable lingering, and start the peer service and the own-user farm server, which serves no peer until the operator approves one; a later run starts only what the record allows.
It grants nothing: it approves no peer, hub or slot, never changes a recorded mode or `serve off`, and the shell guard's `peer-grant` row, which matches approve, keep-off and serve on, leaves it alone.
The discovery port it opens is reached as D12's bound states.

The verbs' notes follow the new root steps: `setupNote` names `lym peer start` on this machine, which prints each root step it lacks, in place of `sudo sh <script>`, and `setupWayForward` goes;
`policyNote`'s missing policy directory names `lym peer start`;
`runRevoke` says the peer's ports stay parked until the farm machine's next boot after the drop-in's root step, and that a forward it holds ends within a minute, in place of the authorized_keys sentence;
`runApprove`, `runKeepOff` and `runServe` add `rootStepsNote` of `LackingRootSteps` when a root step lags, so a `lym` whose needed setup revision is above the applied one, or whose port differs, names `lym peer start`;
`runList` names a revoked peer's link as parked until the next boot, and lists lacking root steps under `root_steps` with that way forward.

Tests, tier0 (`TestPeerStart`, about 1 s; `TestPeerVerbs`, under 0.1 s more):
`newHarness` sets the new seams: units over a temp config directory with a `farmkit.NewSystemd(t)`'s `Run` and `Booted` true, no WSL, no running own-user server, a passing probe, and process starters that count their calls.
`TestPeerStart` rows, each asserting the envelope, the unit files' text and the recorded systemd calls:
a systemd machine in own-user mode enables lingering, then writes and enables both units once, with `Restart=always` and `Restart=on-failure` plus `RestartPreventExitStatus=3 4`, and starts both through `systemctl --user start`; a second run, with both units seeded active through `SetState` and `ownUserServes` reading true, writes, enables and starts nothing new and names no server outside the unit;
beside an own-user server that serves outside the unit (unit not active, `ownUserServes` true), the unit is enabled and not started, and the output says so with the pid;
a failing probe prints its refusal, enables the farm server's unit and starts it not;
a `NoBus` systemd starts both processes through the direct starters and names `lym peer start` from a login shell;
inside a tent it is refused and the record is unchanged; under a strand it runs;
WSL with no distribution name is refused naming `wsl.exe -d <distro>`;
a recorded own-user mode and a `serve off` stay;
a `RefuseLinger` systemd prints the root step `loginctl enable-linger <user>`;
on WSL with no farm user it records no mode, starts nothing, leaves the record's `PeerService` unset and names the Windows script; with a farm user it names the peer setup script with `sudo sh`.
`TestPeerVerbs`: the approve and revoke notes name `lym peer start` and the parked ports in place of the script path and `authorized_keys`; the list output names `lym peer start` where it named the peer setup script; the keep-off row on a machine with no policy directory wants its note to name `lym peer start`.

`doc.go` lists `start`, the units and its strand and tent rules, and drops the `sudo sh` notes.

**ImpactSummary:** One new verb and six new seams in peercli; the approve, revoke, keep-off, serve and list notes change wording, which only TestPeerVerbs asserts.
