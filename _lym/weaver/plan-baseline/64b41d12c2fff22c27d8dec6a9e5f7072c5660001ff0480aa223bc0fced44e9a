# Card 8 — Loom's step, driver start, resume, tackler and arbiter go through the broker in a tent

**Create:**
- `plan:internal/loomcli#loomCLI.tentedStep` -> `func (c *loomCLI) tentedStep(cmd *cobra.Command, args []string) int`
- `plan:internal/loomcli#loomCLI.tentedResume` -> `func (c *loomCLI) tentedResume(ctx context.Context, out io.Writer) error`
- `plan:internal/loomcli#loomCLI.tentedStart` -> `func (c *loomCLI) tentedStart(ctx context.Context, out io.Writer, driver string, bootstrapLock *lock.FileLock) (proceeded bool, joined bool, driverGUID string)`

**Edit:**
- `internal/loomcli#pairShuttleRunner`
- `internal/loomcli#loomCLI.stepStopRunner`
- `internal/loomcli#loomCLI.resolvePersistentPreRun`
- `internal/loomcli#loomCLI.startCmd`
- `internal/loomcli#loomCLI.resumeCmd`
- `internal/loomcli#loomCLI.goDriverDepsFor`
- `internal/loomcli#loomCLI.arbiterDepsFor`
- `internal/shedarbiter#Deps`
- `internal/shedarbiter#Call.Settle`
- `internal/shedarbiter#Call.DeferredNote`
- `internal/shedarbiter#Call.SettleRulings`
- `internal/shedarbiter#TestCall_SpawnPath`

**Extends:**
- `internal/loomcli/doc.go`
- `internal/shedarbiter/doc.go`

**Uses:**
- `plan:internal/shuttleengines#Access`
- `plan:internal/shuttleengines#AccessSpec`
- `plan:internal/shuttleengine#Runner.RunKind`
- `plan:internal/shuttleengine#Runner.Relaunch`
- `plan:internal/shuttleengine#NoBrokerRequest`
- `plan:internal/creelcli#BrokerDial`
- `internal/loomcli#mustUseLLMDriverArm`
- `internal/lock#FileLock`
- `internal/shedverbs#UntilStopFlag`
- `internal/shedrun#SelfRunID`
- `internal/strandbroker#KindLoomStep`
- `internal/strandbroker#KindLoomDriver`
- `internal/strandbroker#KindLoomArbiter`
- `internal/strandbroker#RelaunchLoomResume`
- `internal/loomengine#IsDriverStrand`
- `internal/loomengine#ArbiterEnvelope`
- `internal/loomcli#loomCLI.driverStep`
- `internal/shedarbiter#fakeShuttle`

**After:**
- `2-shuttle-brokered-runner`
- `3-strandbroker-client`
- `4-reed-access-seam`

**Intent:**
D5's loom kinds from the tented side and D6 for loomcli/looparm.go:212.
`internal/loomcli/wiring.go` is in the file-length ratchet and may only shrink, so its in-process runner stays as it is and every tented branch sits in the files below, each reaching the broker through `pairShuttleRunner`.

`pairShuttleRunner` builds through `shuttleengines.Access`, with the location's reed and shuttle configs, `Dirs` and `creelcli.BrokerDial(location)`, keeping its usage tracking.
Outside a tent it answers the runner it builds today; inside it answers a brokered runner, which every branch below uses.
`stepStopRunner` prefers the in-process `c.runner` that `wire` builds (`internal/loomcli/looparm.go:185-188`), so inside a tent (`tenting.Inside`) it returns `pairShuttleRunner(c.location)`, the brokered runner, even when `wire` built `c.runner`;
every caller of it then stops a step's runs as a broker `end` and reaches no reed socket.
Outside a tent it keeps today's order.

- `resolvePersistentPreRun`, inside a tent and for the `step` verb, runs `tentedStep` before it arms and aborts with its exit code, so neither the step's in-process rows nor its detached `--until-stop` loop run in the tent.
  The broker's `loom-step` kind runs one `--until-stop` step of the worktree's own run, so `tentedStep` first refuses through `NoBrokerRequest`, naming the host shell, a step without `--until-stop` and a step given a run-id argument other than `shedrun.SelfRunID`:
  the reaching inputs are `lym loom step` and `lym loom step <run-id>` from a tented pane.
  Otherwise it resolves the worktree from the cwd, parses the step's `--arbiter-attempt` value (0 when unset), and calls `RunKind(string(strandbroker.KindLoomStep), worktree name, attempt)`.
  It prints the recorded answer, the step's envelope, to the verb's output as the step prints it, and exits 0 when a result was recorded with no error and 1 otherwise, printing the error with its way forward.
  The Go driver's `driverStep` spawns `lym loom step`, so a tented driver reaches this branch through its child with no change of its own.
  Burler inside a loom step and every seat, bouncer and weaver row run in the step's host runner (D5).
- `startCmd`'s RunE, inside a tent, calls `tentedStart` right after `seedAndCommitBootstrap` and the bootstrap lock, before `c.reed.Up()`; the branch is a call of a few lines.
  `startCmd` reaches reed's socket before `runDriverSpawnAndWait` does: `c.reed.Up()`, `ensureStatusStrand` (`c.reed.Status`, `AddStrand`, `ReplaceStrand`), `c.reed.FollowRun()` and `spawnWatchdog` over `c.reed.TmuxPath()` (`internal/loomcli/start.go:679-712`, `sharedbootstrap.go:405-433`), so a branch inside `runDriverSpawnAndWait` would fail on the refused socket first.
  `tentedStart` skips all four and every later reed read of the start, `driverPaneProbe.Strands()` among them.
  It runs only for `mustUseLLMDriverArm(driver)`: for a Go-driver run it releases the lock and refuses through `NoBrokerRequest`, naming `lym loom start` of a Go-driver run and the host shell, since the broker's `loom-driver` kind always starts the llm driver.
  For an llm-driver run it releases the bootstrap lock, since the host runner takes the run's bootstrap lock itself, and calls `RunKind(string(strandbroker.KindLoomDriver), worktree name, 0)`;
  the host runner judges the restart refusals, removes a dead driver strand, answers a live driver strand as done with the answer `{joined: true, driver_guid}` and starts nothing (`internal/loomcli/brokerrun.go:256-259`), and otherwise starts the driver, returning once its startup passes (strand-broker-daemon).
  The host runner's `loom-driver` kind does not bring up the status strand, the viewer's follow state or the watchdog (unverified beyond the ahead snapshot's card 8 text), so a tented start leaves them to the host's `reed up` and watchdog, and the start does not resume a parked driver or answer a working driver with a no-op (`start.go:418-456`): a parked driver is resumed through `lym loom resume`, which `tentedResume` serves, and a live one is answered as joined.
  A failed result is reported through `clihelp.SetExit` and `output.Err` with `retryStart` as the function's other failures are, and `tentedStart` answers `proceeded` false for it.
  A done result whose answer holds `joined` true is a start that started nothing: `tentedStart` answers `proceeded` true with `joined` true and the answer's `driver_guid`, and `startCmd`'s success envelope then carries `joined` and `driver_guid`;
  `startSuccessFields` returns a `map[string]any` (`internal/loomcli/start.go:566`), so `startCmd` adds the two keys.
  Any other passed result answers `proceeded` true, after which `startCmd` writes its success envelope as it does after an llm driver start.
  Every step of `lym loom start` before the branch reads files and records, which the tent may.
- `resumeCmd`'s RunE, inside a tent, runs `tentedResume` in place of the resume's lock, checks and send:
  it lists strands through the brokered runner's `Reed`, picks the strand whose name `loomengine.IsDriverStrand` accepts and whose task slug is the worktree's, and calls `Relaunch(string(strandbroker.RelaunchLoomResume), its name)`;
  the host runner runs `lym loom resume`'s own checks and its guarded send (strand-broker-daemon).
  No driver strand listed is refused naming the run and the same way forward `lym loom resume` names today for a run with no live driver strand, so a tented and a host resume of that run point the caller at the same next step.
- `goDriverDepsFor`'s tackler shuttle is `sheddriver.RunnerShuttle` over `pairShuttleRunner`'s brokered runner inside a tent, and over `c.runner` outside; the tackler's ungated start then reaches the broker (D5's tackler).
- `arbiterDepsFor` sets `Deps.Brokered` inside a tent to a closure that calls `RunKind(string(strandbroker.KindLoomArbiter), worktree name, 0)` on `pairShuttleRunner`'s runner and decodes the answer, the arbiter verb's `ok` envelope, as `loomengine.ArbiterEnvelope`, whose JSON tags (`internal/loomengine/arbiter.go:288-300`) are that envelope's keys, a recorded error returned as the error.
  Both the `arbiter` verb and the Go driver's arbiter build their deps here, so both reach it.

`shedarbiter.Deps` gains `Brokered func() (loomengine.ArbiterEnvelope, error)`, nil meaning today's in-process settlement.
`Call.Settle` returns `Brokered()` when it is set, before it lists attempts, so the host runner's own call holds the attempt records and the tent spawns nothing.
When `Deps.Brokered` is set, `Call.DeferredNote` and `Call.SettleRulings` answer no note and no error, so the tented `arbiterVerb` files no board note: the host runner's `arbiterVerb` already filed them before it wrote the envelope it recorded.

What it lets through: a tented loom caller reaches the broker's `loom-step`, `loom-driver`, `loom-arbiter` and `loom-resume` for the caller's own run, scoped by the broker (D4); bounded by the tent mark choosing the path.
D8: outside a tent `pairShuttleRunner` answers today's runner, `Brokered` stays nil and every branch is skipped, so loomcli's and shedarbiter's tests pass unchanged.

`TestCall_SpawnPath` (tier0, no time to speak of) gains a case: a call whose deps set `Brokered` answers that closure's envelope and `fakeShuttle` records no start, and `SettleRulings` and `DeferredNote` answer no note (assertions of the existing case, not a new test).
The step, driver-start and resume branches forward to card 2's `RunKind` and `Relaunch`, whose joins card 2's test holds, and the plan's tmux-tier test drives `lym loom step` from a tented pane, so they add no test of their own.

`doc.go` of loomcli names the tented branches, the kinds each reaches and the refusals of a step without `--until-stop` and of a Go-driver start, and the joined answer of a live driver; shedarbiter's names `Brokered` and that it silences the deferred-findings and ruling notes.

**ImpactSummary:** pairShuttleRunner now calls the seam with its same inputs; stepStopRunner returns it inside a tent; step, start, resume, the tackler deps and the arbiter deps each gain one tented branch; shedarbiter's Deps gains one nil-by-default field Settle, DeferredNote and SettleRulings read; nothing changes outside a tent.
