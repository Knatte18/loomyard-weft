# Card 3 — Shuttle refuses an untented brokered launch and exports the account relaunch

**Create:**
- `plan:internal/shuttleengine#Runner.RequireTenter` -> `func (r *Runner) RequireTenter()`
- `plan:internal/shuttleengine#RevivalWrapRequiringTenter` -> `func RevivalWrapRequiringTenter(dirs configengine.Dirs, worktreeRoot, paneDir string, filter func(line string) string, accounts TentAccountReader) func(strandGUID, line string) (string, error)`
- `plan:internal/shuttleengine#Runner.RelaunchUnderAccount` -> `func (r *Runner) RelaunchUnderAccount(guid string) (Result, error)`

**Edit:**
- `internal/shuttleengine#tenterSeams`
- `internal/shuttleengine#reviveLine`
- `internal/shuttleengine#RevivalWrap`
- `internal/shuttleengine#Runner.launchWithTenter`
- `internal/shuttleengine#TestRunner_StartsSessionsInTenter`
- `internal/shuttleengine#TestRevivalLine`
- `internal/shuttleengine/doc.go`

**Uses:**
- `internal/shuttleengine#Run.relaunchUnderAccount`
- `internal/shuttleengine#Runner.Attach`

**After:**
- `2-reed-record-pane-ops`

**Intent:**
D3 and D5: a brokered launch or replay never takes the path that warns and runs without tenter, and the `account` relaunch kind needs an entry outside the package.

`tenterSeams` gains `required bool`, zero meaning today's warn-and-go-on.
With it set, `launchWithTenter`'s and `reviveLine`'s branches that find no tenter while the switch is on return an error naming `tenting.Absence()`'s cause.
`tenting.Look()` answers the running lym binary, which runs tenter as a verb, so on Linux outside go test it finds none only when that binary's path does not resolve, as when `/proc/self/exe` cannot be read (`internal/tenting/tenting.go:299-317`, `internal/selfexec/binary.go:48-68`);
the way forward names the running lym binary's path not resolving, with a restart of creel's daemon from a host shell, or turning `shuttle.tenting` off.
The switch off still launches and revives untented, as today.
`Runner.RequireTenter` sets it on the runner's seams; `RevivalWrapRequiringTenter` is `RevivalWrap` with it set, the two sharing one body, and `RevivalWrap`'s signature and behaviour stay as they are.
The host runner (card 8) calls both on the runner and engine it builds, so the guard holds for an ungated start, the account relaunch and a replay.
For a gated kind it rests on card 8's pre-check that `tenting.Look()` answers a path, since the runners the kind's own wiring builds keep today's warn-and-go.
What it skips: nothing; it turns a warning into a refusal for callers that ask.

`RelaunchUnderAccount` relaunches the held strand guid's run in its strand, under the account the worktree resolves to now.
It finds the run by `FindRun` over the runner's config and anchor, rebuilds its `*Run` from that record the way `attach`'s `reconstruct` does, calls `relaunchUnderAccount(relaunchContinue, true)`, and on a relaunch that ran waits the run to its end and returns its Result.
A guid with no run record is refused naming the strand, with the way forward of relaunching it with the `replay` kind, or removing it with `lym reed remove` from the host shell and starting it again; a declined relaunch returns its error.
Its stop goes through reed's `EndStrandProcess`, which on an engine set by `TakePanesFromRecords` (card 2) kills only the record's pane.
The relaunch itself is the path `accountrelaunch_test.go`'s tests already pin; this entry adds only the record load, so it takes no test of its own.

Tests, tier0, about 0.2 s more:
`TestRunner_StartsSessionsInTenter` gains a row: the switch on, no tenter found and `RequireTenter` set refuses the launch, where the existing row with it unset warns and launches.
`TestRevivalLine` gains the same row through seams with `required` set.
The refusal guards a session running outside tenter, so it carries its rows.

`doc.go` names the required-tenter mode and the account relaunch entry.

**ImpactSummary:** tenterSeams gains one field defaulting to today's behaviour; launchWithTenter and reviveLine branch on it; RevivalWrap keeps its signature; one new Runner entry wraps the existing relaunch.
