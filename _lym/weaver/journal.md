## Batch 01-farmwire-run-protocol, attempt 1

New run messages are in internal/farmwire/runmessages.go; NewRunWriter is in runwriter.go.
SocketMessage.Kind is a FrameType (no separate kind constants); its payload fields are the pointers LeaseRequest,
LeaseAnswer, RunRequest, RunResult, QueueReport, plus Data for raw output or tree bytes.
RunRequest carries the guard settings as flat fields; SamplePeriod and PipeWaitDelay are time.Duration,
BusyQuitSeconds, TimeoutSeconds and GraceSeconds are ints, MemoryQuitBytes is int64, InfoExclude and ExcludesFile are []string.
LeaseAnswer.Refusal for short free space is free text saying busy; no constant exists for it.
farmwire has its own GuardKill (stdlib-only package), so convert from gaterun.GuardKill.
A new field on any farmwire message must be added to TestDecodePairing's FieldNames rows.

Reads:
- `internal/farmwire/runmessages.go`: LeaseRequest, LeaseAnswer, TierCommand, RunRequest, GuardKill, RunResult, QueueHolder, QueueReport, SocketMessage
- `internal/farmwire/messages.go`: ProtocolVersion, frame type constants 1-12, frozen messages
- `internal/farmwire/mux.go`: RunBufferBytes and Mux Register, Unregister, Serve
- `internal/gaterun/command.go` lines 14-75: gaterun's Command, Guards and Outcome types
- `internal/gaterun/stops.go` lines 12-50: Stops and its guard-stop helpers

## Batch 02-gitrepo-tree-stream, attempt 1

The card gate key runs tier0 only; run new tier1 tests with `lym gate test --tier 1 <pkg>`. cmd/lym's git boundary guards are not in the card key either.
gaterun.RunAttempt(ctx, Attempt, output) is in internal/gaterun/attempt.go. Command.Env must be the whole environment; RunAttempt sets Command.Tier, Command.Output and Guards.Stderr.
AttemptResult carries Refusal, Started, ExitCode, Stops, TimedOut, StrayLine, PrebuildSeconds, CommandSeconds; convert Stops to farmwire.RunResult (GuardKills, ProcessCap, MemoryCap). Memory guard lines are already in output; the MemoryCap line is not.
RunAttempt's Root must be the unpacked tree and BuildRoot the directory whose cmd/lym is built (empty builds nothing); pass buildvcs.StampFlags(identity) as BuildFlags.
attemptExitCode in attempt.go repeats gatecli's tierExitCodeOf and crashSignals set, since card 4's targets did not cover moving them; change both together.
A command env naming XDG_RUNTIME_DIR or DBUS_SESSION_BUS_ADDRESS starts under systemd-run, which turns `$$` in the line into `$`. A farm run's command env must name neither; attempt tests strip both. Local tiers have the same rewrite today (out of scope here).
Repo.InitEmpty takes one slice: the caller joins ExcludePatterns' info and global lines. Repo.WriteWorktreeTar writes only regular files (0644 or 0755) and symlinks, with no directory entries, so the unpacker creates parent directories itself.

Reads:
- `internal/gitrepo/treestream.go`: WriteWorktreeTar, ExcludePatterns, InitEmpty
- `internal/gaterun/attempt.go`: Attempt, AttemptResult, RunAttempt
- `internal/gaterun/command.go` lines 14-75: Command, Guards, Outcome
- `internal/buildvcs/buildvcs.go`: Identity, Running, StampFlags
- `internal/gatecli/tierrun.go` lines 564-675: runInvocations, the local attempt's prebuild, guards and command loop
- `internal/farmwire/runmessages.go`: RunRequest, TierCommand, GuardKill, RunResult

## Batch 05-farmserve-ram-root, attempt 1

farmserve.Run calls prepareRAMRoot (serve.go), which mounts and sweeps but drops the *ramRoot:
the scheduler must change it to keep the root, and treat a nil root (empty Options.RAMRoot or a failed mount) as no root.
newRun, freeMB and runDir.remove have no production caller yet; runDir holds only `path`, so join the lymdirs.FarmRun*Name children on it.
cmd/lymfarm now parses `serve [-test-root dir [-test-size size]]` with its own FlagSet after the mode word.
A tier1 test runs several servers by starting bash through lymbin.StartFarm (see ramroot_integration_linux_test.go);
StartFarm sets no stdout, so a script writes to stderr, and its cleanup skips a command already waited on, so the script traps its own jobs.
The card gate is tier0; run farm tests with `lym gate test --tier 1 ./internal/farmserve ./internal/farmlisten`.

Reads:
- `internal/farmserve/serve.go` lines 33-148: Options, Run (lock, RAM root, pid file, pairings, dial loops) and prepareRAMRoot
- `internal/farmserve/ramroot.go`: ramRoot, openRAMRoot, sweep, runDir, newRun, remove
- `internal/farmserve/ramroot_linux.go`: mountTmpfs and ramRoot.freeMB
- `internal/lymdirs/dirs.go` lines 150-235: the Farm directory, file and size constants
- `internal/testkit/lymbin/farm_linux.go`: StartFarm and its namespace and ambient capability setup

## Batch 06-lymfarm-runner-mode, attempt 1

Open gap: farmlisten.State now has Refused and Queue, but `lym gate status` (gatecli farmStatus) shows neither,
and card 8 says Refused is shown there with its way forward (stop the farm server on that machine, or end the held one).
farm.go was not a card 8 target; a later card or the parent must cover it.
Runner contract for the server: exec `<own binary> run <runDir>` with LYMFARM_RUN set, fd 3 as the result pipe
(ExtraFiles), one JSON RunRequest on stdin, and stdin held open until the result is read; closed stdin means no result, exit 0.
The runner's PATH needs go and git, and the tree must already be a git repository.
It leaves RunResult.UnpackSeconds and LowFreeSpace unset for the server to fill.
Frame contract the listener assumes: every run frame it sends (lease request, start, data, end, cancel)
carries the run id in the frame header; the farm must set LeaseAnswer.RunID in the body (that is what is matched)
and the header run id on data and end frames; the farm's FrameRunEnd body is the JSON RunResult.
Listener use: h.lease(ctx, request, client) sets request.RunID itself; client gets raw output bytes;
read relay.result only after <-relay.done() (nil means no verdict).
When the gate client's socket closes, call relay.cancel() and close the socket, which frees a drain blocked in Write.
Outside the card targets: cmd/lymfarm/cloexec_{unix,windows}.go (keeps the Windows build) and the hub literal in farmlisten/run.go.
The card gate may run a cold fixer for comment lint, which edits files without committing.
gitkit.MustRun takes a program name first; use gitkit.Git for a git command.

Reads:
- `internal/farmserve/runner.go`: RunnerOptions, RunRunner, runEnvKey, the command and prebuild env, and the RunResult conversion
- `internal/farmserve/runner_integration_linux_test.go` lines 35-175: helpers that lay out a run directory, start `lymfarm run` with fd 3 and read its result
- `internal/farmlisten/relay.go`: runRelay, hub.lease, start, cancel, done, the buffering receiver and drain
- `internal/farmlisten/accept.go`: hub and heldFarm, serve, control (queue report, lease answer), hold, drop, writeRecord
- `internal/farmlisten/relay_test.go` lines 20-150: the scripted farm end over net.Pipe and the lease helpers
- `internal/farmlisten/state.go` lines 38-70: State with Farms, Queue, Refused and RefusedFarm
- `internal/gatecli/farm.go` lines 197-226: farmStatus, the farm object of `lym gate status`
- `internal/farmserve/ramroot.go` lines 60-95: newRun and runDir.remove, which lay out and delete a run directory

## Batch 07-farmserve-runs, attempt 1

The farm serves leases and runs (internal/farmserve/connection.go). A lease answer's Machine is always set, and Tree only on a grant;
a busy refusal starts "busy: ". A run with no verdict ends with an empty FrameRunEnd, for which farmlisten's relay.end logs
a "does not decode" Warn and leaves result nil. A queue report is sent on connect and on every holder or queue change.
A tree entry that is a symlink goes through fslink.CreateFileLink.
The card gate runs no guard step: `lym gate test --tier 0 ./cmd/lym` caught a raw os.Symlink that the card gate passed.
Beyond the card's targets: new files connection.go, spool.go, unpack.go, freespace.go and nofollow_{unix,windows}.go, and
TheProcessCap in runner_integration_linux_test.go now forks shells instead of starting 1100 `sleep`s, which tripped the
memory guard (5.8 to 8 GB) even when run alone.
Run farm tests with `lym gate test --tier 1 ./internal/farmserve ./internal/farmlisten`.

Reads:
- `internal/farmserve/connection.go`: the frames the farm takes and sends for leases, run start, cancel, run end and queue reports
- `internal/farmserve/runsession.go`: runSession.run, the unpack and InitEmpty step, the runner start, and the end and kill sequence
- `internal/farmserve/scheduler.go`: lease order, slot clamp, busy and no-root refusals, and report()
- `internal/farmserve/runsession_integration_linux_test.go` lines 380-500: a dialer served over net.Pipe with a scripted caller end that leases, starts and cancels runs

## Batch 09-farm-lease-socket, attempt 1

Farm lease client is internal/gateslot/farmlease.go: RequestFarmLease(ctx, farmPaths(location).Socket, request),
then Answer, Run and Release. A *FarmRefusal comes from RequestFarmLease or from Run (withdrawn before the run started).
Run returns (result, true, nil), (zero, false, nil) for no verdict, or the tree func's own error. The lease is over once Run returns.
Socket protocol: FrameLeaseRequest/Answer, FrameRunStart, FrameRunData, FrameRunEnd (with RunResult from the listener);
the listener sends FrameRunCancel for "ended with no result" and a not-granted LeaseAnswer for a refusal.
Listener server side is farmlisten/socket.go, drain and ActiveRuns counting farmlisten/drain.go.
farmlisten tests needing a socket must use paths under lymtemp.MkdirTemp (socketPaths in socket_test.go).
Beyond the card's targets: farmStatus and status.go's help now carry socket_cause, with an assertion in
TestFarmStatusReadsALiveListenerByItsLock. `lym gate status` still shows neither Refused, Queue, Draining nor ActiveRuns.
Not covered by a test: the drain's fswatch wake and runFarmListen's Draining closure.
Checked besides the card gate: tier0 ./cmd/lym, tier1 farm tests of farmlisten, farmserve and gatecli, and farmlisten under -race.

Reads:
- `internal/gateslot/farmlease.go`: FarmRefusal, FarmLease, RequestFarmLease, Run, Answer, Release
- `internal/farmlisten/socket.go`: serveSocket, serveClient and the socket message exchange
- `internal/farmlisten/drain.go`: drainWhen, startDrain and the active-run counting
- `internal/farmlisten/run.go`: Options with Draining, DrainFiles and DrainAfter, and Run
- `internal/farmlisten/state.go` lines 20-70: Paths.Socket and State with SocketCause, ActiveRuns, Draining and DrainCause
- `internal/gatecli/farm.go`: runFarmListen, listenerDrainCause, farmPaths, farmTokenPath and farmStatus
- `internal/farmlisten/socket_test.go` lines 25-190: helpers for a listener with a scripted farm and for leasing and running over the socket

## Batch 10-gate-records-host, attempt 1

The farm attempt is internal/gatecli/farmattempt.go: runFarmAttempt(ctx, out, run, env, request, lease, tree),
with *gateslot.FarmLease as the farmLease and worktreeTree{root: request.root} as the production farmTree.
It never releases the lease: the caller releases it, before a local rerun too.
`fallback` carries only the bare cause (no record, no "gate test:" prefix), so the caller prints its own line.
`noVerdict` is the whole printed line; its record has outcome gateslot.OutcomeNoVerdict (added beside RunRecord, not in
the plan), ExitCode 1, no counts and no failures. The record's wait fields are left for the caller, as for a local run.
A tree send that fails after the env-override line was printed falls back, so the local run prints that line again.
testRequest.farmGrace and farmSetup are filled in cli.go, rungate.go and redfirst.go; red-first builds a testRequest
too, so the farm route must decide whether its overlay runs (an -overlay file outside the worktree) stay local.
runFarmAttempt and farmRunRequest repeat runInvocations' "holds no tier test" line and runTierChecked's stray-line
handling, since neither function was a card target; change both together.
RunRecord.Host is set only on farm attempts; gateslot.Wait.Host has no writer yet.
cmd/lym's tier-purity guard rejects time.Sleep on a non-constant duration in a tier0 test file, and the card gate
does not run it: check with `lym gate test --tier 0 ./cmd/lym`.

Reads:
- `internal/gatecli/farmattempt.go`: farmLease, farmTree, worktreeTree, farmRunRequest, runFarmAttempt and noVerdictResult
- `internal/gatecli/tierrun.go` lines 40-80: tierResult with noVerdict and fallback
- `internal/gatecli/run.go` lines 640-860: runListed, runGreenAware (executor and retryTier), runWithSlots, report and writeRecord
- `internal/gatecli/executor.go`: the executor seam and localExecutor
- `internal/gateslot/farmlease.go`: RequestFarmLease, FarmLease.Run, Answer, Release and FarmRefusal
- `internal/gatecli/cli.go` lines 40-70: the production defaults, defaultFarmGrace and defaultFarmSetup included

## Batch 12-gatecli-farm-routing, attempt 1

Farm routing is internal/gatecli/farmroute.go (farmRoute, farmLeaser seam, ensureFarmListener, acquireFarm, runFarm,
rerunAfterFarm); the drain wait is awaitListenerDrain in pair.go. No renames.
rerunAfterFarm repeats retryTier's rerun marks (tierrun.go was not a target): change both together.
A test hub that needs the listener socket must be copied into a short directory (newShortHub in
farmrun_integration_linux_test.go); a hub under t.TempDir of a long test name passes the 108-byte socket limit.
Run the farm tests with `lym gate test --tier 1 ./internal/gatecli -- -run 'TestFarmRun|TestFarmListenerStarts'`.
Not covered by a test: startFarmListener's wait for a replaced listener's drain. That wait does not end on a signal
inside a `lym gate test` call, which catches signals.
A listener a gate call starts has that call's worktree anchor as its cwd, a task worktree included; not checked what
happens to it when that pair is torn down.
The rerun's record carries no local slot wait, since report() resets a rerun's wait.
Still open from card 8: `lym gate status` shows neither Refused, Queue, Draining nor ActiveRuns.
Besides the card gate: all of tier1 ./internal/gatecli and ./cmd/lym, and tier0 of both, passed.

Reads:
- `internal/gatecli/farmroute.go`: when a tier goes to the farm, the listener start, the lease, fallback and the one local rerun
- `internal/gatecli/run.go` lines 640-760: runListed and runGreenAware with the farm branch
- `internal/gatecli/pair.go` lines 320-420: startFarmListener with the start lock, and awaitListenerDrain
- `internal/gatecli/farmrun_integration_linux_test.go` lines 40-300: the farmRig that pairs a hub, starts a farm server with -test-root and runs gate calls against it

## Batch 13-gate-status-farm, attempt 1

`lym gate status` now shows host, waits and the farm's up, reason, slots, holders, queue and refused, which closes the
card 8 and 12 gap on Refused, Queue and Draining; ActiveRuns is still not shown (card 13 did not ask).
Open gap: a held farm with another protocol version gets no lease but status reports it up, since the card's down
reasons do not list that case.
TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity (card 12) failed once in two full tier1 ./internal/gatecli
runs: tier6 ran locally (record Host empty) instead of on the farm. It passed alone and in the second full run;
the cause is not known, since the assertion does not print the gate output that names the fallback.
The card gate's cold fixer edited two comments for comment lint; they are in commit 13.
Besides the card gate: tier0 ./cmd/lym passed, and the new tier1 test passed.

Reads:
- `internal/gatecli/farm.go` lines 232-340: farmPaths, farmStatus, farmDownReason and liveListener
- `internal/gatecli/status.go`: statusCmd and runStatus with the held, waits and farm keys
- `internal/gatecli/farmroute.go` lines 36-126: listenerLeaser.Machine, readListener, and acquireFarm's wait record with the farm host
- `internal/farmlisten/state.go` lines 42-82: State, RefusedFarm and Farm
