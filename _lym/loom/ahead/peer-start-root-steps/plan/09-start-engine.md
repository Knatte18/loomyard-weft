# Card 9 — start-engine

**Create:**
- `plan:lymnet/peerengine#StartRequest` -> `type StartRequest struct`
- `plan:lymnet/peerengine#StartResult` -> `type StartResult struct`
- `plan:lymnet/peerengine#RootStep` -> `type RootStep struct`
- `plan:lymnet/peerengine#Start` -> `func Start(dirs Dirs, request StartRequest) (StartResult, error)`
- `plan:lymnet/peerengine#LackingRootSteps` -> `func LackingRootSteps(dirs Dirs, record Record, wsl bool) ([]RootStep, error)`
- `plan:lymnet/peerengine#RecordPeerServiceStarted` -> `func RecordPeerServiceStarted(dirs Dirs) error`
- `plan:lymnet/peerengine#wslSSHPort` -> `const wslSSHPort = "2222"`
- `plan:lymnet/peerengine#defaultSSHPort` -> `const defaultSSHPort = "22"`
- `plan:lymnet/peerengine#MissingPackages` -> `func MissingPackages(dpkgStatus string, named []string) ([]string, error)`
- `plan:lymnet/peerengine_test#TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps` -> `func TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps(t *testing.T)`

**Edit:**
- `lymnet/peerengine#Record`
- `lymnet/peerengine#Record.SetupPort`
- `lymnet/peerengine#storeSetupDestination`
- `lymnet/peerengine#Dirs`
- `lymnet/peerengine#UserDirs`
- `lymnet/farmserve#RunEntry`
- `lymnet/farmserve_test#TestMissingPackages`
- `lymnet/peerengine/doc.go`

**Delete:**
- `lymnet/farmserve#missingPackages`
- `lymnet/farmserve#MissingPackages`

**Uses:**
- `plan:lymnet/peerengine#WriteRootSteps`
- `plan:lymnet/peerengine#SyncPolicy`
- `plan:lymnet/peerengine#ReadSetupRecords`
- `lymnet/peerengine_test#machineDirs`

**After:**
- `4-root-step-scripts`

**Intent:** D11's record side of `lym peer start` and D9's root steps a machine lacks.

`Record` gains `SSHPort` (`json:"ssh_port,omitempty"`), the port this machine's offers name, and `PeerService` (`json:"peer_service,omitempty"`), set once a `lym peer start` started the peer service.
`Record.SetupPort` returns `SSHPort` and false while none is recorded; `storeSetupDestination` checks a destination's port with `sshdest` itself instead of through `SetupPort`.
`storeSetupDestination` also records `SSHPort` when the record holds none, so `SetupPort` reads it: the port of the destination `Record.SSH` already holds, else that of the new one.
It changes nothing only when the record names that destination and holds a port.
`Dirs` gains `DpkgStatus`, which `UserDirs` sets to `netdirs.FarmDpkgStatusFile`; empty on a hand-built `Dirs` checks no package, and so does a missing file, as on a machine with no dpkg, whose peer setup script refuses at its own package step.
The dpkg status file has one parser: farmserve's `missingPackages` moves into peerengine as `MissingPackages`, unchanged, and `RunEntry`'s `packages` word calls it; the entry test's packages subtest keeps covering it.
The test export alias `farmserve.MissingPackages` goes with it, and `TestMissingPackages` (tier0, in `farmserve_test`, where its dpkg recording lies) keeps every row and calls `peerengine.MissingPackages` instead; it adds no time to a tier0 run.

`StartRequest` carries `FarmUser`, `WSL`, `Distro`, `User`, `SSHPort` (the `--ssh-port` value, empty when not given), and `HubRecords` and `HubPathKey`, which it hands to `RootSteps` unchanged.
`Start`, under the record's lock:
records the serving mode on a first run, one whose record has no `Mode`: `ModeFarmUser` with a farm user, `ModeOwnUser` without one, except a WSL distribution with neither a farm user nor a recorded mode, which records no mode (the exception);
never changes a recorded mode nor `ServingOff`;
records the SSH port: `request.SSHPort`, else the record's `SSHPort`, else the port of the destination an earlier build's `offer --ssh` stored in `Record.SSH`, so an upgraded machine keeps the port its peers' `gate.farm.ssh` names, else `wslSSHPort` in a WSL distribution with a farm user or in the exception, else `defaultSSHPort`; a port that is no number from 1 to 65535 is refused naming `--ssh-port`.
Then, outside the lock, on a farm-user machine it writes the peer setup script through `WriteRootSteps`, and in a WSL distribution the Windows script, and calls `SyncPolicy`.
`StartResult` returns the mode recorded, the port, `Exception`, the written scripts, the policy write and `LackingRootSteps`.
Run again over the same machine it changes nothing that holds: the record and the scripts come out byte for byte the same.

`RootStep` is a root step's name, the command that runs it and why it is lacking.
`LackingRootSteps` reads the setup records and names:
the Windows script (WSL only, command its `\\wsl.localhost\<distro>\…` path run as administrator) when its record is missing, below `WindowsSetupRevision`, or names another port;
the peer setup script (farm-user mode, command `sudo sh <path>`) when its record is missing, below `PeerSetupRevision`, names another port, or when dpkg's status at `DpkgStatus` lacks one of the base packages.
A changed port so names both on WSL, since sshd's drop-in and the Windows port proxy each hold it.
`RecordPeerServiceStarted` sets `PeerService` under the record's lock.

Test, tier0, about 0.5 s: `TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`, table rows over `machineDirs` with `Lym` set, each with literal expected mode, port and lacking step names:
a farm-user machine off WSL records farm-user and 22, writes the peer setup script and names it lacking;
one in WSL records 2222 and names the Windows and peer scripts;
a WSL distribution with no farm user and no mode records 2222 and no mode, is the exception, writes the Windows script alone and names it;
that machine run again with a farm user records farm-user and keeps 2222;
`--ssh-port 2200` wins over a recorded port;
a record an earlier build wrote with `ssh://lymfarm@home.lan:2200` in `SSH` and no `SSHPort` records 2200;
a farm-user record approved before its policy directory existed has the policy written by `Start` once the directory is made;
a recorded own-user mode and a `serve off` stay on a machine with a farm user;
peer and Windows setup records at the current revisions and port name nothing lacking, one below the revision names its script, one at another port names both, and a dpkg status lacking `tmux` names the peer script;
a second run leaves the record file's bytes equal.

`doc.go` says what `Start` records and when a root step is lacking.

**ImpactSummary:** Adds the start step and two record fields; `SetupPort`'s meaning moves to the recorded port, read by peercli's offer and notes, which the next cards rework.
