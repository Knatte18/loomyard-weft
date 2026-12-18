# Card 8 — farm-process-units

**Create:**
- `plan:lymnet/netdirs#PeerServiceUnitName` -> `const PeerServiceUnitName = "lym-peer-service.service"`
- `plan:lymnet/netdirs#OwnFarmServerUnitName` -> `const OwnFarmServerUnitName = "lym-farm-server.service"`
- `plan:lymnet/netdirs#OwnFarmStartLogName` -> `const OwnFarmStartLogName = "start.log"`
- `plan:lymnet/netdirs#PeerServiceLogName` -> `const PeerServiceLogName = "peer-service.log"`
- `plan:lymnet/farmserve#Unit` -> `type Unit struct`
- `plan:lymnet/farmserve#UnitState` -> `type UnitState struct`
- `plan:lymnet/farmserve#UserUnits` -> `type UserUnits struct`
- `plan:lymnet/farmserve#UserUnitsOf` -> `func UserUnitsOf(configHome string) UserUnits`
- `plan:lymnet/farmserve#PeerServiceUnit` -> `func PeerServiceUnit(lym string) Unit`
- `plan:lymnet/farmserve#OwnUserServerUnit` -> `func OwnUserServerUnit(lym string) Unit`
- `plan:lymnet/farmserve#UserUnits.Keep` -> `func (u UserUnits) Keep(ctx context.Context, unit Unit) (bool, error)`
- `plan:lymnet/farmserve#UserUnits.State` -> `func (u UserUnits) State(ctx context.Context, name string) (UnitState, error)`
- `plan:lymnet/farmserve#UserUnits.Start` -> `func (u UserUnits) Start(ctx context.Context, name string) error`
- `plan:lymnet/farmserve#UserUnits.KeepLinger` -> `func (u UserUnits) KeepLinger(ctx context.Context, user string) (bool, error)`
- `plan:lymnet/farmserve#parseUnitState` -> `func parseUnitState(output []byte) (UnitState, error)`
- `plan:lymnet/farmserve#UnitStarts` -> `type UnitStarts struct`
- `plan:lymnet/farmserve#StartOutcome` -> `type StartOutcome struct`
- `plan:lymnet/farmserve#UnitStarts.OwnUserServer` -> `func (s UnitStarts) OwnUserServer(ctx context.Context) (StartOutcome, error)`
- `plan:lymnet/farmserve#UnitStarts.PeerService` -> `func (s UnitStarts) PeerService(ctx context.Context) (StartOutcome, error)`
- `plan:lymnet/farmserve#startOwnUserServer` -> `func startOwnUserServer(lym, stateDir string) (bool, error)`
- `plan:lymnet/farmserve#startPeerService` -> `func startPeerService(lym, stateDir string) error`
- `plan:lymnet/farmserve#ownUserServes` -> `func ownUserServes(stateDir string) (int, bool, error)`
- `plan:lymnet/farmserve#ErrNoUserBus` -> `var ErrNoUserBus error`
- `plan:lymnet/farmserve#probeOwnUser` -> `func probeOwnUser(lym string) error`
- `plan:lymnet/testkit/farmkit#Systemd.SetState` -> `func (s *Systemd) SetState(name, recording string)`
- `plan:lymnet/testkit/farmkit#Systemd.RefuseLinger` -> `func (s *Systemd) RefuseLinger()`
- `plan:lymnet/testkit/farmkit#Systemd.NoBus` -> `func (s *Systemd) NoBus()`
- `plan:lymnet/testkit/farmkit#Systemd` -> `type Systemd struct`
- `plan:lymnet/testkit/farmkit#NewSystemd` -> `func NewSystemd(t testing.TB) *Systemd`
- `plan:lymnet/testkit/farmkit#Systemd.Run` -> `func (s *Systemd) Run(ctx context.Context, program string, args ...string) ([]byte, error)`
- `lymnet/testkit/farmkit/testdata/systemd.txt`
- `plan:lymnet/farmserve_test#TestUserUnitsReadEveryRecordedState` -> `func TestUserUnitsReadEveryRecordedState(t *testing.T)`
- `plan:lymnet/farmserve_test#TestContract_TheRealSystemctlAnswersAsRecorded` -> `func TestContract_TheRealSystemctlAnswersAsRecorded(t *testing.T)`
- `plan:lymnet/farmserve_test#TestUnitStartsChooseTheUnitOrTheDirectStart` -> `func TestUnitStartsChooseTheUnitOrTheDirectStart(t *testing.T)`

**Edit:**
- `internal/lymdirs#OwnFarmStartLogName`

**Extends:**
- `lymnet/farmserve/doc.go`
- `pattern/PATTERN-test-stand-ins.md`
- `pattern/PATTERN-lym-files.md`

**After:**
- `7-peer-service-mode`

**Intent:** D10's restart: systemd user units for the peer service and the own-user farm server, lingering, and the process starts that `lym peer start` and `lym machine start` share, all in `lymnet/farmserve`, which owns the modes the units run.

`UserUnits` holds `Dir` (the user unit directory, `<configHome>/systemd/user`, which `UserUnitsOf` builds from `$XDG_CONFIG_HOME` or `~/.config`), `Booted func() bool` (systemd runs: `/run/systemd/system` exists) and `Run func(ctx, program string, args ...string) ([]byte, error)`, the one boundary to `systemctl` and `loginctl`; production `Run` spawns through `spawn` with its log and waits.
Production `Run` sets `XDG_RUNTIME_DIR` to `/run/user/<uid>` when the environment has none, as a process `wsl.exe -u <user>` starts has none, so `systemctl --user` reaches a user manager lingering started.
On a hand-built `UserUnits` a nil `Booted` reads as no systemd, and a nil `Run` is a wiring fault that fails loud.
A `systemctl --user` call that cannot reach the user manager's bus returns `ErrNoUserBus`, told from its recorded output, so the caller can start directly instead.
`Unit` is a name and its file's text.
`PeerServiceUnit(lym)`: `ExecStart=<lym> farm peer-service`, `Restart=always`, and `RestartPreventExitStatus=` naming `RunningExit`, so a unit whose process finds the service's lock held stays down instead of restarting until its start limit, `WantedBy=default.target`.
`OwnUserServerUnit(lym)`: `ExecStart=<lym> farm serve -own-user`, `Restart=on-failure`, and `RestartPreventExitStatus=` naming `RunningExit` (a server already running) and `farmwire.ProbeMachineExit` (a failed start probe), `WantedBy=default.target`.
The own-user server takes a new `lym` by replacing its own process, as today, so the unit's main process stays.
`Keep` writes the unit file only when its text differs, runs `systemctl --user daemon-reload` after a write, and `systemctl --user enable <name>` only when `State` does not read it enabled; it reports whether it changed anything, so a second run changes nothing.
`State` runs `systemctl --user show --property=LoadState,UnitFileState,ActiveState <name>` and `parseUnitState` reads the `Key=Value` lines into `UnitState` (loaded, enabled, active).
`Start` runs `systemctl --user start <name>`.
`KeepLinger` reads `loginctl show-user <user> --property=Linger`, runs `loginctl enable-linger <user>` when it reads `no`, and reports false, with no error, when that is refused, so the caller names the root step `loginctl enable-linger <user>`.

`startOwnUserServer` is `internal/machinecli`'s `spawnOwnUserServer` moved here, unchanged in behaviour, with its start log name now `netdirs.OwnFarmStartLogName`, which `lymdirs.OwnFarmStartLogName` aliases.
`startPeerService` starts `<lym> farm peer-service` detached, its output appended to `PeerServiceLogName` in the peers directory, and reaps it in the background.
`ownUserServes` reports whether an own-user server runs, and its pid, by the pid its pid file in the own-user install directory names and whether that process lives; it takes no lock, so it never races a server's start for the lock.
An absent pid file reads as no server, and any other failed read is returned.
`probeOwnUser` runs `<lym> farm --probe -own-user` and waits, returning nil on exit 0 and otherwise an error carrying what the probe wrote, its refusal and way forward; a start through a unit runs it first, since `systemctl --user start` returns before the server's own start probes and would hide their refusal.

`UnitStarts` is the one choice between a start through a unit and a direct start, for both processes.
It holds `Units`, `Lym`, `StateDir` and the seams `Probe`, `SpawnOwnUser` and `SpawnPeerService`, each nil for `probeOwnUser`, `startOwnUserServer` and `startPeerService`.
Only `farmserve`'s own tests set a seam.
`StartOutcome` holds `Running` (the process served before this call), `Outside` (it serves outside its unit) and `PID` (the own-user server's, when it serves outside).
`OwnUserServer` starts directly on a machine not `Booted`, and otherwise asks `State` of the server's unit:
`ErrNoUserBus` starts directly;
any other `State` error is returned, naming `systemctl --user status <unit>` and then the same command again as its way forward;
an active unit reads `Running`;
a unit not loaded starts directly;
a loaded unit that is not active, while `ownUserServes` reads a server, reads `Running` and `Outside` with the pid, and nothing is started; an `ownUserServes` error is returned;
otherwise the loaded unit is started through `Start` once `Probe` passed, whose error is returned.
`PeerService` chooses the same way, without a probe, and tells a service outside its unit by the lock, since the service writes no pid file:
before starting a loaded unit that is not active, it takes `netdirs.PeerServiceLockName` through `filelock.TryAcquire` and releases it before the start;
a held lock reads `Running` and `Outside`, and nothing is started.
On every direct path a second service finds the lock held and exits.
A unit start would otherwise exit `RunningExit` after `systemctl --user start` had returned, unseen by the caller.
A service another start launches while the check holds the lock exits `RunningExit`; the next start finds no holder and starts it.
The units' processes run outside every lym session's memory caps, like lym's other machine-wide processes, and bound themselves as the farm server does.

The recorded boundary, per the stand-ins background: `testdata/systemd.txt` in `farmkit` holds the output of each `systemctl --user show` state the units pass through (not found, loaded and disabled, enabled and inactive, enabled and active), `loginctl show-user` with `Linger=yes` and `Linger=no`, a refused `enable-linger`, and a `systemctl --user show` that reaches no bus, each recorded from a real run on this machine with a throwaway unit `lym-recording-probe.service`, which the recording run removes again, and each with its source line (command, date, systemd version).
The user's own `enable-linger` is never refused here, since logind's `set-self-linger` defaults to yes, so the refusal is recorded from `loginctl --no-ask-password enable-linger <another user>` run unprivileged, which polkit refuses;
the bus failure from `env -u XDG_RUNTIME_DIR -u DBUS_SESSION_BUS_ADDRESS systemctl --user show lym-recording-probe.service`.
`farmkit.Systemd` replays them: it keeps each unit's state and answers each call with the recording of that state, moving a unit's state on `enable` and `start`, and records the calls, so a test reads which ran; it writes no content of its own into a recording.
`SetState` seeds a unit's state by its recording's name, so a test starts from a loaded or active unit; `RefuseLinger` answers `enable-linger` with the recorded refusal; `NoBus` answers every `systemctl --user` call with the recorded bus failure.
`TestUserUnitsReadEveryRecordedState`, tier0 in `lymnet/farmserve/units_test.go`, about 0.2 s, drives `State` and `KeepLinger` over every recording and wants the literal states, the refused linger as false with no error, and the bus failure as `ErrNoUserBus`.
`TestUnitStartsChooseTheUnitOrTheDirectStart`, tier0 in the same file, about 0.1 s, table rows over `farmkit.NewSystemd` and a temp state directory, with counting seams:
an active server unit reads running and runs no probe and no start;
a pid file naming the test's own process beside a loaded inactive unit reads outside with that pid and starts nothing;
a loaded server unit is started through `systemctl --user start` after the probe;
a failing probe is returned and starts nothing;
a `NoBus` systemd and a machine not `Booted` each start the server directly;
a loaded peer service unit is started through `systemctl --user start`;
a held service lock, taken with `filelock`, beside a loaded inactive unit reads outside and starts nothing;
a `NoBus` systemd starts the peer service directly.
`TestContract_TheRealSystemctlAnswersAsRecorded`, tier3 in `lymnet/farmserve/units_contract_test.go`, run by hand: it asks the real `systemctl --user show` for a unit that does not exist and the real `loginctl show-user` for the current user, and compares the fields `parseUnitState` and the linger read take with the recordings of those cases.
The stand-ins background lists the boundary beside the others.
The lym-files background's list of the peers directory's files gains `netdirs.PeerServiceLogName`, and says the unit files lie in the user unit directory under the config home.

**ImpactSummary:** New units, linger and unit-or-direct start API in farmserve with a recorded systemd boundary in farmkit; machinecli's spawn function is copied here and removed later, and lymdirs' start-log name becomes an alias.
