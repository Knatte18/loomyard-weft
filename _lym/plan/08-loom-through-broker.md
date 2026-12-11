# Card 8 — Loom's step, driver start, resume, tackler and arbiter go through the broker in a tent

**Create:**
- `plan:internal/loomcli#loomCLI.tentedStep` -> `func (c *loomCLI) tentedStep(cmd *cobra.Command, args []string) int`
- `plan:internal/loomcli#loomCLI.tentedResume` -> `func (c *loomCLI) tentedResume(ctx context.Context, out io.Writer) error`

**Edit:**
- `internal/loomcli#pairShuttleRunner`
- `internal/loomcli#loomCLI.resolvePersistentPreRun`
- `internal/loomcli#loomCLI.runDriverSpawnAndWait`
- `internal/loomcli#loomCLI.resumeCmd`
- `internal/loomcli#loomCLI.goDriverDepsFor`
- `internal/loomcli#loomCLI.arbiterDepsFor`
- `internal/shedarbiter#Deps`
- `internal/shedarbiter#Call.Settle`
- `internal/shedarbiter#TestCall_SpawnPath`

**Extends:**
- `internal/loomcli/doc.go`
- `internal/shedarbiter/doc.go`

**Uses:**
- `plan:internal/shuttleengines#Access`
- `plan:internal/shuttleengines#AccessSpec`
- `plan:internal/shuttleengine#Runner.RunKind`
- `plan:internal/shuttleengine#Runner.Relaunch`
- `plan:internal/creelcli#BrokerDial`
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
Outside a tent it answers the runner it builds today; inside it answers a brokered runner, which every branch below uses, and which a step stop already reaches through `stepStopRunner` as a broker `end`.

- `resolvePersistentPreRun`, inside a tent and for the `step` verb, runs `tentedStep` before it arms and aborts with its exit code, so neither the step's in-process rows nor its detached `--until-stop` loop run in the tent.
  `tentedStep` resolves the worktree from the cwd, parses the step's `--arbiter-attempt` value (0 when unset), and calls `RunKind(string(strandbroker.KindLoomStep), worktree name, attempt)`.
  It prints the recorded answer, the step's envelope, to the verb's output as the step prints it, and exits 0 when a result was recorded with no error and 1 otherwise, printing the error with its way forward.
  The Go driver's `driverStep` spawns `lym loom step`, so a tented driver reaches this branch through its child with no change of its own.
  Burler inside a loom step and every seat, bouncer and weaver row run in the step's host runner (D5).
- `runDriverSpawnAndWait`, inside a tent, releases the bootstrap lock it was handed, since the host runner takes the run's bootstrap lock itself, and calls `RunKind(string(strandbroker.KindLoomDriver), worktree name, 0)`;
  the host runner removes a dead driver strand and starts the driver, returning once its startup passes (strand-broker-daemon).
  A failed result or join is reported through `clihelp.SetExit` and `output.Err` with `retryStart` as the function's other failures are, and a passed one returns what the function returns after its llm driver start passes.
  Every step of `lym loom start` before it reads files and records, which the tent may; the driver strand table read at `driverPaneProbe.Strands()` is the first reed read and is the one the branch replaces.
- `resumeCmd`'s RunE, inside a tent, runs `tentedResume` in place of the resume's lock, checks and send:
  it lists strands through the brokered runner's `Reed`, picks the strand whose name `loomengine.IsDriverStrand` accepts and whose task slug is the worktree's, and calls `Relaunch(string(strandbroker.RelaunchLoomResume), its name)`;
  the host runner runs `lym loom resume`'s own checks and its guarded send (strand-broker-daemon).
  No driver strand listed is refused naming the run and the same way forward `lym loom resume` names today for a run with no live driver strand, so a tented and a host resume of that run point the caller at the same next step.
- `goDriverDepsFor`'s tackler shuttle is `sheddriver.RunnerShuttle` over `pairShuttleRunner`'s brokered runner inside a tent, and over `c.runner` outside; the tackler's ungated start then reaches the broker (D5's tackler).
- `arbiterDepsFor` sets `Deps.Brokered` inside a tent to a closure that calls `RunKind(string(strandbroker.KindLoomArbiter), worktree name, 0)` on `pairShuttleRunner`'s runner and decodes the answer as `loomengine.ArbiterEnvelope`, a recorded error returned as the error.
  Both the `arbiter` verb and the Go driver's arbiter build their deps here, so both reach it.

`shedarbiter.Deps` gains `Brokered func() (loomengine.ArbiterEnvelope, error)`, nil meaning today's in-process settlement.
`Call.Settle` returns `Brokered()` when it is set, before it lists attempts, so the host runner's own call holds the attempt records and the tent spawns nothing.

What it lets through: a tented loom caller reaches the broker's `loom-step`, `loom-driver`, `loom-arbiter` and `loom-resume` for the caller's own run, scoped by the broker (D4); bounded by the tent mark choosing the path.
D8: outside a tent `pairShuttleRunner` answers today's runner, `Brokered` stays nil and every branch is skipped, so loomcli's and shedarbiter's tests pass unchanged.

`TestCall_SpawnPath` (tier0, no time to speak of) gains a case: a call whose deps set `Brokered` answers that closure's envelope and `fakeShuttle` records no start.
The step, driver-start and resume branches forward to card 2's `RunKind` and `Relaunch`, whose joins card 2's test holds, and the plan's tmux-tier test drives `lym loom step` from a tented pane, so they add no test of their own.

`doc.go` of loomcli names the tented branches and the kinds each reaches; shedarbiter's names `Brokered`.

**ImpactSummary:** pairShuttleRunner now calls the seam with its same inputs; step, start, resume, the tackler deps and the arbiter deps each gain one tented branch; shedarbiter's Deps gains one nil-by-default field Settle reads first; nothing changes outside a tent.
