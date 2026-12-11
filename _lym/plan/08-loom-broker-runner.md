# Card 8 — The hidden host runner holds a brokered run and records its result

**Create:**
- `plan:internal/loomcli#loomCLI.brokerRunCmd` -> `func (c *loomCLI) brokerRunCmd() *cobra.Command`
- `plan:internal/loomcli#loomCLI.runBrokered` -> `func (c *loomCLI) runBrokered(ctx context.Context, request strandbroker.RunRequest, prompt string) strandbroker.RunResult`
- `plan:internal/loomcli#TestBrokerRunCmd_RecordsAResultForEveryEnd` -> `func TestBrokerRunCmd_RecordsAResultForEveryEnd(t *testing.T)`
- `plan:internal/loomcli#TestBrokerRunCmd_RecordsAKindsRefusal` -> `func TestBrokerRunCmd_RecordsAKindsRefusal(t *testing.T)`

**Edit:**
- `internal/loomcli#loomCLI.resolvePersistentPreRun`

**Extends:**
- `internal/loomcli#Command`
- `internal/loomcli/doc.go`
- `docs/overview.md`

**Uses:**
- `internal/loomcli#loomCLI.driverStep`
- `internal/loomcli#loomCLI.startLLMDriverArm`
- `internal/loomcli#loomCLI.resumeParkedDriver`
- `internal/loomcli#retryResume`
- `internal/loomcli#loomCLI.driveCmd`
- `internal/loomcli#loomCLI.arm`
- `internal/loomcli#resolveDriverStrandAction`
- `internal/loomcli#loomCLI.refuseOverUnfinishedMerge`
- `internal/loomcli#loomCLI.refuseRestart`
- `internal/loomcli#retryStart`
- `internal/loomengine#LoomBootstrapLock`
- `internal/loomcli#newWiredPairFixture`
- `plan:internal/webstercli#RunAndSync`
- `plan:internal/strandbroker#RunnerVerb`
- `plan:internal/strandbroker#ReadRunRequest`
- `plan:internal/strandbroker#WriteRunResult`
- `plan:internal/strandbroker#ReadRunResult`
- `plan:internal/strandbroker#WriteRunRequest`
- `plan:internal/shuttleengine#Runner.RequireTenter`
- `plan:internal/shuttleengine#RevivalWrapRequiringTenter`
- `plan:internal/shuttleengine#Runner.RelaunchUnderAccount`
- `plan:internal/reedengine#Engine.TakePanesFromRecords`
- `plan:internal/reedengine#Engine.ReplayStrand`
- `internal/shuttleengine#Runner.Attach`

**After:**
- `2-reed-record-pane-ops`
- `3-shuttle-broker-entries`
- `5-webster-run-deps`
- `6-strandbroker-rules`

**Intent:**
D5: a brokered run is held by a detached `lym loom broker-run <dir>` outside every tent, so it outlives a creel daemon restart and the run loop's sends happen in a host process lym composed.

`brokerRunCmd` is a hidden verb named by `strandbroker.RunnerVerb`, shaped as `driveCmd` is: `Hidden: true`, the internal audience annotation, one argument, the broker run directory.
`Command` adds it to the loom subtree.
`resolvePersistentPreRun` skips it beside `checklist` and `pusher`, since its cwd is a target worktree that may hold no loom run, and arming it would abort before its RunE (`internal/loomcli/cli.go:281`, `:308-313`).
Its RunE reads the request and prompt with `ReadRunRequest`, runs `runBrokered`, and always writes the result with `WriteRunResult`, a request that does not read included, so `list` never shows a run that ended with no result while the runner ran to its end.
It exits 0 once the result is written, and 1 when the result itself cannot be written.

`runBrokered` first resolves the target worktree from the request, recording a failed result naming it when it does not resolve.
It then refuses, as a failed result, when `tenting.Look()` finds no tenter, so no ungated start, account relaunch or replay below warns and runs untented;
the refusal names the running lym binary's path not resolving as the cause, with a restart of creel's daemon from a host shell, or turning `shuttle.tenting` off.
The runner's shuttle runner for those three kinds gets `RequireTenter` (card 3); the reed engine under it gets `TakePanesFromRecords` (card 2) and its revival through `RevivalWrapRequiringTenter`.
It then runs the request's kind, whole, as the same code does today in a fresh process that reads the target's files:
- an ungated start builds `shuttleengine.Spec` from the request's spec, `Parent` set to the target's reed geometry `ParentName` as an in-process start sets it, the prompt from the file; it runs `Runner.Attach` first, superseded-strand removal included, and joins a live match; otherwise it runs the spec and records the outcome;
- `webster`: `webstercli.RunAndSync(target)`, which runs the webster run and commits its records as `lym webster run` does, recording the outcome, its result and a sync failure with its way forward;
- `loom-step`: arms the CLI for the target run through `c.arm` with the target anchor and the `step` verb, as the pre-run arms `lym loom step`, then `driverStep` with the request's attempt, recording the envelope bytes it answers; an arm that fails records its refusal;
- `loom-arbiter`: the arbiter's settle of the target run's stop attempt, `shedarbiter.NewCall` and `Settle` as loom's wiring builds them, recording the envelope;
- `loom-driver`: arms the CLI for the target run through `c.arm` with the target anchor and the `start` verb, which sets the fields `startLLMDriverArm` reads (`c.cfg`, `c.registry`, `c.driverPaneProbe`, `c.driverStarter`, `c.runDeps`);
  it first calls `c.refuseRestart` with the context, a buffer for its output writer and `retryStart`, which judges the run `c.arm` armed, as `lym loom start` does (`internal/loomcli/start.go:641`), and records a refusal as the failed result with the error text the buffer holds;
  it then takes the run's bootstrap lock, reads the driver strand action through `c.driverPaneProbe.Strands()` and `resolveDriverStrandAction` as `runDriverSpawnAndWait` does, refuses a live driver as a join,
  and passes the action and GUID to `startLLMDriverArm`, returning once the driver's startup passes; an arm that fails records its refusal;
- `replay`: `ReplayStrand` of the target GUID (card 2), which relaunches that held or unbound strand alone with its stored line through the revival rewrite;
- `account`: `Runner.RelaunchUnderAccount` of the target GUID;
- `loom-resume`: arms the CLI for the target run through `c.arm` with the target anchor and the `resume` verb, which sets the fields `resumeParkedDriver` reads (`c.location`, `c.runID`, `c.driverSender`);
  it calls `c.refuseRestart` with the context, a buffer for its output writer and `retryResume`, which judges the run `c.arm` armed, as `lym loom resume` does (`internal/loomcli/resume.go:350`), and records a refusal as the failed result with the error text the buffer holds;
  it takes the run's bootstrap lock, `loomengine.LoomBootstrapLock(c.location)`, as `resume.go:340-353` does, passes it to `refuseOverUnfinishedMerge` and releases it on every path out;
  it runs `lym loom resume`'s other checks, the driver strand live and the park marker present, then `resumeParkedDriver` of the target GUID with `retryResume`,
  which types loom's composed resume line into the live parked driver through shuttle's guarded send; it replays nothing, since the driver's record binds a live pane (card 6).
`refuseRestart` reads `c.ownerOf`, which construction sets (`internal/loomcli/cli.go:225`), and `c.shedPaths`, which `wire` sets; it writes its refusal envelope to the buffer before it records an exit through `clihelp.SetExit`, so the runner passes the verb's `cmd.Context()`, as `resume.go:337` does, and reads the refusal from the buffer.
Each records the outcome, the gate verdict where the kind judges one, the kind's answer, and the shuttle run directory.
A `replay` or `account` relaunch that reed refuses because its target is unknown, or because its pane is live although the strand has no identity record for `Decide` to read, records that refusal with the way forward of ending the strand through the broker's `end` and starting it again.

What it lets through: a host process runs a typed spec or one of lym's own kinds for a worktree D4 already scoped; the runner reads no file the request names, and only tests whether an output file exists, as shuttle's done check does.
Bound: it writes its shuttle run directory under the target's `.lym`, which the tent can replace with a link, as a host-started batten run does today.
A gated kind runs on the runner and reed engine its own wiring builds, which keep today's warn-and-go and reed.json's own kills inside the target worktree's session; the pre-check above is their only tenter guard.

Its tests sit in two files, as one file's functions name one tier:
`internal/loomcli/brokerrun_test.go` holds the tier0 test and `internal/loomcli/brokerrun_integration_test.go` the tier1 test.

`TestBrokerRunCmd_RecordsAResultForEveryEnd` is tier0, offline, about 0.5 s, and not parallel since it sets `XDG_STATE_HOME`.
It runs the verb in process through `clihelp.ExecuteIn(Command(), cwd, &out, ...)` over broker run directories written by `strandbroker.WriteRunRequest`:
one whose target worktree does not resolve, and one whose directory holds no request.
Each run writes a result whose outcome is failed and whose error names its cause, the unresolved worktree or the missing request, read back through `ReadRunResult`; the target resolves before the tenter check, so neither row stops at it.
The result is the record a joined caller reads, so its write on a failing end is the critical branch.

`TestBrokerRunCmd_RecordsAKindsRefusal` is tier1, since it needs a hub pair, which `hubforge` builds with git; `bootstrapheal_integration_test.go` already holds a `newWiredPairFixture` test on its own in the same way.
Over `newWiredPairFixture`'s pair, with a stand-in tenter on PATH as `tenting.Look` reads under test, a `loom-step` request for the pair, which holds no loom run, reaches the kind's dispatch and records the arm's refusal as a failed result.
A kind that runs to success needs a live provider session, which only tier3 reaches; each kind's own code keeps its existing tests.

`doc.go` names the hidden verb beside `drive`, and `docs/overview.md`'s loomcli line names it among the hidden verbs.

**ImpactSummary:** resolvePersistentPreRun gains one name in its skip list, which only the new hidden verb reaches; Command gains one subcommand; every existing loom verb's pre-run is unchanged.
