# Card 17 — host-refusal

**Create:**
- `plan:internal/hubregistry#Records.IsAreaHub` -> `func (r Records) IsAreaHub(hubPath string) (bool, error)`
- `plan:internal/areacli#RootCheck` -> `func RootCheck(canonicalCwd, commandPath string) error`
- `plan:internal/areacli#GuardPath` -> `func GuardPath(path string) error`
- `plan:internal/lymcwd#InstallHubGuard` -> `func InstallHubGuard(guard func(path string) error)`
- `plan:cmd/lym#underAreaHub` -> `var underAreaHub bool`
- `plan:cmd/lym#TestAreaHubRefusal` -> `func TestAreaHubRefusal(t *testing.T)`

**Edit:**
- `cmd/lym#newRoot`
- `cmd/lym#notifyExitAndSweep`
- `cmd/lym#TestPersistentPreRunE_InstallsSeams`
- `internal/lymcwd#resolveCore`
- `internal/hubregistry#Records.Live`
- `internal/hubregistry#Records.Record`
- `internal/hubregistry_test#TestAreaHubsInLiveLookupAndFind`
- `internal/machinecli#deps`
- `internal/machinecli#runStart`
- `internal/machinecli#hubsToSweep`
- `internal/machinecli#lookupHub`
- `internal/machinecli#hubFixture`
- `internal/machinecli#TestStart_StartsOnlyWhatThisMachineOwns`
- `internal/reedcli#reedCLI.windowCmd`
- `internal/reedcli#reedCLI.watchdogCmd`
- `internal/slackcli#slackCLI.relay`
- `internal/creelcli#daemonCmd`
- `internal/shuttleengine/claudeengine#Claude.recordedHubAccountDirs`
- `plan:internal/areacli_test#TestArea`

**Extends:**
- `internal/hubregistry/doc.go`
- `internal/areacli/doc.go`
- `internal/machinecli/doc.go`
- `internal/reedcli/doc.go`
- `internal/slackcli/doc.go`
- `internal/creelcli/doc.go`
- `internal/shuttleengine/claudeengine/doc.go`

**Intent:** D7: while a hub is an area hub, every lym verb run outside the area refuses over it, wherever the hub comes from.

`hubregistry.Records.IsAreaHub` reports whether the hub is an area hub by `areaengine`'s `Proc.IsAreaHub` (area file or a scope holding a process) or the area registry lists it as one (`AreaHubs`, which drops an entry whose area is off with no scope holding a process).
`Records.Live` and `Records.Record` read no Bolt shortname record of a hub `AreaOff` answers false for: `Live` leaves out a machine-record entry of such a hub that the area registry does not list yet (between `lym area init` and `lym area start`), and `Record` keeps such an entry without `entryGone`'s read, so no host daemon or walk reads under an area hub (D7).
`TestAreaHubsInLiveLookupAndFind`, tier0, gains a row under 0.05 seconds: a machine-record entry whose hub has an area file and no registry entry is absent from `Live`, and its Bolt shortname record is a link to an unreadable file that no read touches.

`areacli.RootCheck`, the first step of the root pre-run in `cmd/lym/main.go`, ahead of every other root-level step (logger mint and arm, seams, stencil seed) and any `.git` resolution, run also under `go test`:
when `HostProc().Self()` finds the process outside every area, it refuses, for every verb, the exempt ones too, a canonical cwd on or under any directory `lyma-<uid>-*` of the host system temp directory (an area root, which agents write), naming the way forward: run it from a directory outside every area root.
That directory is `/tmp` unless the host `TMPDIR` sets another, the directory `AreaRootPath` derives the area root under; inside an area `TMPDIR` names a run directory under the area root (card 6), so lym there, whose cwd may lie under the area root, skips this refusal.
Then, unless the command path is exempt (`lym area …`, `lym reed attach`, `lym help` and help output), it walks the canonical cwd's ancestors and refuses when any has a hub key (`areaengine.HubKey`) with `IsAreaHub` true, unless the process runs inside that hub's area.
The refusal names the way forward: run it from a shell window of the hub's server, after `lym area start` from a host shell when no server runs; over a hub whose area file is gone it names `lym area stop` (D2).
So a directory with its own `.git` nested under an area hub never resolves to a hub of its own outside the check.
`underAreaHub` is set whenever the canonical cwd lies on or under an area hub, refused or exempt.
On refusal the pre-run writes the envelope and aborts with exit 1.
While `underAreaHub` is set, an exempt verb runs none of the root steps that resolve the cwd or read under the hub: no logger mint or arm against the hub's anchor, no stencil seed (`seedStencils` resolves the cwd through `.lym-anchor`), D7's "an exempt verb skips those steps' hub reads";
and `notifyExitAndSweep` skips `logger.NotifyExit`'s arm of the durable sink and the log sweep with its hub config load, so neither a refusal nor an exempt verb writes or reads under the hub at exit.
For a non-exempt verb the pre-run then installs `GuardPath` with `lymcwd.InstallHubGuard`; `TestPersistentPreRunE_InstallsSeams` gains `lymcwd.InstallHubGuard` among the installs it pins.

`GuardPath` refuses a path on or under an area hub the same way, walking the canonical path's ancestors; `lymcwd.resolveCore` calls the installed guard on its input path before it reads any file under it, so every hub lym derives from a path argument (`lym reed window <dir>`'s, `cliwire`'s told directories) passes the check first.
The verbs that take their hub on a flag call `GuardPath` on it before reading anything under it: `lym reed watchdog --hub-path`, `lym creel daemon --hub-path` and `lym slack relay --hub-path`; inside the hub's own area each passes.
`lym reed window` calls it on its told directory before its desktop config read, since its pre-run resolves no location.

machinecli: `deps` gains `isAreaHub func(hubPath string) (bool, error)`, wired to `Records.IsAreaHub`; nil, as a hand-built test `deps` leaves it, reads as no area hub.
`runStart` and `hubsToSweep` skip each area hub, an entry the registry marks (`Entry.Area`) or whose `isAreaHub` holds, printing a notice that names the hub and the same way forward, so `lym machine start` pulls no area hub's board, starts none of its worktrees and opens none of its workspaces;
`lookupHub` refuses a shortname resolving to an area hub with the refusal.
claudeengine: `Claude.recordedHubAccountDirs`, outside an area, leaves out each hub `Records.IsAreaHub` reports, reading nothing under it, so a host Claude engine of another hub reads no account directory under an area hub.
The hub walks were found by searching every caller of `hubregistry.Open` that reads `Live`, `Lookup` or `Find`: `machinecli/hubs.go`, `slackcli/wiring.go`, `creelcli/hubdirectory.go` and `claudeengine/machineusage.go`; slackcli's and creelcli's take an area hub's names from its area-registry entry (card 22).
Host creel's geometry of an area hub comes from its area-registry entry (card 22).
Bound: the refusal covers lym only; D16's docs (card 25) state that no other host program may run git over an area hub.

Tests:
`TestStart_StartsOnlyWhatThisMachineOwns`, tier0, gains one row under 0.05 seconds: `hubFixture` gains an `area` field that sets the live entry's `Area`, and a live entry with `Area` true starts nothing and the output carries the notice naming it.
`TestAreaHubRefusal`, tier1, over `hubforge` hubs, a built lym and temp `XDG_CONFIG_HOME`, `XDG_STATE_HOME` and `HOME`, with an area file written for the hub (no area started; on any kernel):
`lym board list` in the hub refuses with the way forward, and the hub's tree (every path and mtime) is unchanged afterwards;
with `<hub>/x/wt` holding a `.git` file and `<hub>/x` a `_bolt/_lym` and a reed config whose `tmux` names a script that writes a marker, `lym reed up` in `<hub>/x/wt` refuses and the marker never appears (D3, D7; the `window` and `boot` halves of that criterion are the host-exit part's and card 11's);
with the hub's `desktop.machine.yaml` naming a script, `lym reed window <worktree>` run from outside the hub refuses and the script never runs;
`lym area show` in the hub runs and creates no file under the hub; `lym area show` in a directory `lyma-<uid>-x` under the system temp directory refuses naming the way forward;
run from outside every hub, `lym reed watchdog --hub-path <hub>` and `lym creel daemon --hub-path <hub>` each refuse before reading under the hub, and a standalone verb resolved through `cliwire`'s `Module.ResolveStandalone` with its plan-directory flag naming a directory under the area hub refuses through the guard `lymcwd.resolveCore` calls;
`lym machine start` run from another hub with the area hub in the registry prints the notice naming the area hub and leaves its prime's `.git` without a `FETCH_HEAD`.
`TestArea` gains subtests (D7, D2, D8): with the area running, a host lym verb refuses before any other root step and `lym area show` and `lym reed attach` run;
lym run from a pane with its cwd in a directory under the area root runs;
with the area file removed while a pane lives, a host lym verb over the hub refuses naming `lym area stop` and the registry keeps the hub's entry; after `lym area stop`, every registry reader drops it and `lym board list` works as on a hub without an area.

**ImpactSummary:** A new first step in the root pre-run, whose area-root cwd refusal applies only outside every area, and a guard seam in lymcwd's resolver, both inert for hubs with no area file and no registry entry; three flag-taking verbs, reed window, two machine walks and the Claude engine's hub walk gain the same check.
