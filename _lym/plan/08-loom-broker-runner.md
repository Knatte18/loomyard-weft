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
- `internal/loomcli#newWiredPairFixture`
- `plan:internal/webstercli#RunDeps`
- `plan:internal/strandbroker#RunnerVerb`
- `plan:internal/strandbroker#ReadRunRequest`
- `plan:internal/strandbroker#WriteRunResult`
- `plan:internal/strandbroker#ReadRunResult`
- `plan:internal/strandbroker#WriteRunRequest`
- `plan:internal/shuttleengine#Runner.RequireTenter`
- `plan:internal/shuttleengine#RevivalWrapRequiringTenter`
- `plan:internal/shuttleengine#Runner.RelaunchUnderAccount`
- `plan:internal/reedengine#Engine.TakePanesFromRecords`
- `plan:internal/reedengine#Engine.ReplayHeldStrand`
- `internal/shuttleengine#Runner.Attach`

**After:**
- `2-reed-record-pane-ops`
- `3-shuttle-broker-entries`

**Intent:**
D5: a brokered run is held by a detached `lym loom broker-run <dir>` outside every tent, so it outlives a creel daemon restart and the run loop's sends happen in a host process lym composed.

`brokerRunCmd` is a hidden verb named by `strandbroker.RunnerVerb`, shaped as `driveCmd` is: `Hidden: true`, the internal audience annotation, one argument, the broker run directory.
`Command` adds it to the loom subtree.
`resolvePersistentPreRun` skips it beside `checklist` and `pusher`, since its cwd is a target worktree that may hold no loom run, and arming it would abort before its RunE (`internal/loomcli/cli.go:281`, `:308-313`).
Its RunE reads the request and prompt with `ReadRunRequest`, runs `runBrokered`, and always writes the result with `WriteRunResult`, a request that does not read included, so `list` never shows a run that ended with no result while the runner ran to its end.
It exits 0 once the result is written, and 1 when the result itself cannot be written.

`runBrokered` first resolves the target worktree from the request, recording a failed result naming it when it does not resolve.
It then refuses, as a failed result, when `tenting.Look()` finds no tenter, so no path below warns and runs untented; the runner's shuttle runner gets `RequireTenter` (card 3).
The reed engine under that runner gets `TakePanesFromRecords` (card 2) and its revival through `RevivalWrapRequiringTenter`.
It then runs the request's kind, whole, as the same code does today in a fresh process that reads the target's files:
- an ungated start builds `shuttleengine.Spec` from the request's spec, `Parent` set to the target's reed geometry `ParentName` as an in-process start sets it, the prompt from the file; it runs `Runner.Attach` first, superseded-strand removal included, and joins a live match; otherwise it runs the spec and records the outcome;
- `webster`: `websterengine.Run(webstercli.RunDeps(target), RunOptions{})`, recording the outcome and its result;
- `loom-step`: arms the CLI for the target run through `c.arm` with the target anchor and the `step` verb, as the pre-run arms `lym loom step`, then `driverStep` with the request's attempt, recording the envelope bytes it answers; an arm that fails records its refusal;
- `loom-arbiter`: the arbiter's settle of the target run's stop attempt, `shedarbiter.NewCall` and `Settle` as loom's wiring builds them, recording the envelope;
- `loom-driver`: `startLLMDriverArm` as loom's start calls it, returning once the driver's startup passes;
- `replay`: `ReplayHeldStrand` of the target GUID (card 2), which relaunches that held strand alone with its stored line through the revival rewrite;
- `account`: `Runner.RelaunchUnderAccount` of the target GUID;
- `loom-resume`: `ReplayHeldStrand` of the held driver strand, then `resumeParkedDriver` of the target GUID with `retryResume` into the pane the replay bound, as a parked driver's resume types loom's resume line today.
Each records the outcome, the gate verdict where the kind judges one, the kind's answer, and the shuttle run directory.
A relaunch refused because its target is not held, which reed.json's `Held` decides and `Decide` cannot see, records that refusal with D3's way forward: removing the strand with `lym reed remove` from the host shell and starting it again.

What it lets through: a host process runs a typed spec or one of lym's own kinds for a worktree D4 already scoped; the runner reads no file the request names, and only tests whether an output file exists, as shuttle's done check does.
Bound: it writes its shuttle run directory under the target's `.lym`, which the tent can replace with a link, as a host-started batten run does today.

`TestBrokerRunCmd_RecordsAResultForEveryEnd` is tier0, offline, about 0.5 s, and not parallel since it sets `XDG_STATE_HOME`.
It runs the verb in process through `clihelp.ExecuteIn(Command(), cwd, &out, ...)` over broker run directories written by `strandbroker.WriteRunRequest`:
one whose target worktree does not resolve, and one whose directory holds no request.
Each run writes a result whose outcome is failed and whose error names its cause, the unresolved worktree or the missing request, read back through `ReadRunResult`; the target resolves before the tenter check, so neither row stops at it.
The result is the record a joined caller reads, so its write on a failing end is the critical branch.

`TestBrokerRunCmd_RecordsAKindsRefusal` is tier1, since it needs a hub pair, which `hubforge` builds with git.
Over `newWiredPairFixture`'s pair, with a stand-in tenter on PATH as `tenting.Look` reads under test, a `loom-step` request for the pair, which holds no loom run, reaches the kind's dispatch and records the arm's refusal as a failed result.
A kind that runs to success needs a live provider session, which only tier3 reaches; each kind's own code keeps its existing tests.

`doc.go` names the hidden verb beside `drive`, and `docs/overview.md`'s loomcli line names it among the hidden verbs.

**ImpactSummary:** resolvePersistentPreRun gains one name in its skip list, which only the new hidden verb reaches; Command gains one subcommand; every existing loom verb's pre-run is unchanged.
