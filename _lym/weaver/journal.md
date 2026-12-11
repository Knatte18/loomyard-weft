## Batch 01-creel-broker-call, attempt 1

Client.Broker lives in internal/creelengine/brokercall.go, with unknownVerbText and ErrBrokerUnreachable.
The cap bounds the retries only; the exchange itself has no timer, so a long broker-start is never cut off by the cap.
A wait under one second left before the cap ends the retries, so no sleep is shorter than a second.
The test file has a second helper, serveEachRequest, that unknownVerbListener wraps; the drop-after-write row uses it directly.

signature change: plan:internal/creelengine_test#unknownVerbListener: func unknownVerbListener(t *testing.T, socketPath, refusal string) *atomic.Int64 -> func unknownVerbListener(t *testing.T, socketPath, hubPath, refusal string) *atomic.Int64 (the client refuses any answer whose hub path differs from its own, so the listener must echo the hub path)
signature change: plan:internal/creelengine#Client.Broker: func (c *Client) Broker(verb string, request json.RawMessage, cap time.Duration) (json.RawMessage, error) -> func (c *Client) Broker(verb string, request json.RawMessage, retryCap time.Duration) (json.RawMessage, error) (the parameter name cap shadows the builtin; types are unchanged)

Reads:
- `internal/creelengine/client.go` lines 95-143: Client.connect, whose nil-spawn failure is a connLostError, and the connect ceiling constants
- `internal/creelengine/client.go` lines 250-333: Client.exchange: HubPath check before the refusal check, connLostError on write and read drops
- `internal/creelengine/server_test.go` lines 1149-1160: TestDaemon_Lifecycle table head, where the broker rows were added
- `internal/testkit/creelfake/creelfake.go` lines 370-495: the fake Clock with After, Advance, AutoAdvance and Waits

## Batch 02-shuttle-brokered-runner, attempt 1

Broker, BrokerReed and the join live in internal/shuttleengine/brokered.go, which joins completionSignalScannedFiles.
Its Errorf returns are audited by function name in auditedNegativeVerdictReturns.
join sleeps pollFloor between polls and ends at the cap once under pollFloor remains; a non-positive joinCap never gives up.
start, attach, Open, Stop and StopStrand each call into brokered.go from one nil-broker branch placed after their toldErr check, so brokered.go repeats no toldErr check.
A match found by attachBrokered or startBrokered reads the handle's run dir from one extra List, unless a ticket or result gave it.
Inject and AcceptStartupGate moved to paneinputs.go; the shell nudge members moved to shellnudge.go; ratchet entries are run.go 1853 and wait.go 2155.
Card 3's strandbroker client fills BrokerTicket{RunID, RunDir}, BrokeredStrand{Name, GUID, Starter, RunDir, Live},
BrokeredRun{ID, Kind, OutputFiles, StrandGUID, StrandName, Ended, Result} and BrokeredResult{Outcome, Gate, Answer, RunDir, Error}.
RunKind, Relaunch and JoinRun return the recorded BrokeredResult whole, with its Error text, and error only on a join failure.

Reads:
- `internal/shuttleengine/run.go` lines 26-82: the Runner struct and its constructors, where the broker fields went
- `internal/shuttleengine/completionsignal_enforcement_test.go`: the scanned file list and the audited negative-verdict return sites
- `internal/shuttleengine/attach.go` lines 363-482: normalizeAttachSpec and outputFilesSetEqual, which the running match reuses
- `internal/shuttleengine/fixture_test.go` lines 133-185: newFixture, the Runner fixture builder
- `internal/shuttleengine/await_test.go` lines 16-30: awaitClock, the fake clock that records sleeps

## Batch 03-strandbroker-client, attempt 1

Client, RunStrand, WriteRunStrand and ReadRunStrand are in internal/strandbroker (client.go, rundir.go).
BrokeredRun.Strand is filled by Handler.brokeredRuns; a run whose strand.json cannot be read is left out of the list.
The gate verdict strings are now strandbroker.GateVerdictPass and GateVerdictFail, and loomcli's own constants are gone.
runBrokeredUngatedStart logs and goes on waiting when strand.json cannot be written, so a failed write never orphans a started run.
creelcli.BrokerDial lives in brokerdial.go and logs the keep-warm fallback at warn.
The strandbroker test starts creel's daemon in process with a recording creelengine.Broker; it skips off linux.

signature change: plan:internal/loomcli#loomCLI.runBrokeredUngatedStart: (location *lymcwd.Location, request strandbroker.RunRequest, prompt string) strandbroker.RunResult -> (location *lymcwd.Location, dir string, request strandbroker.RunRequest, prompt string) strandbroker.RunResult; loomCLI.runBrokered gained the same dir parameter after ctx (the runner writes strand.json in the broker run directory, which neither function was handed)

Reads:
- `internal/strandbroker/rundir.go`: run directory files, RunResult, and now RunStrand with its read and write
- `internal/strandbroker/handlerfacts.go` lines 152-205: Handler.brokeredRuns, which reads each run's request, result and strand
- `internal/loomcli/brokerrun.go` lines 88-130: runBrokered dispatch and the runBrokeredUngatedStart call
- `internal/creelcli/hubdirectory.go` lines 218-254: hubGeometry, which BrokerDial resolves a hub's creel geometry with
- `internal/creelengine/server_test.go` lines 32-250: the in-process daemon rig and recording broker the client test is modelled on

## Batch 04-reed-access-seam, attempt 1

Access, AccessSpec, ReedAccess and Reed live in internal/shuttleengines/access.go; TestAccess is in access_test.go.
Access always builds the engine set through NewForWorktree, then branches on tenting.Inside.
Inside a tent the join cap is KeepWarm(spec.Dirs, LYM_STRAND_NAME).Cap.
Callers pass creelcli.BrokerDial(location) as AccessSpec.Broker.
shuttlecli, gatecli (newStrandRig) and webstercli.wireHub build through Access; the access's Reed assigns to each ReedOps or strandResolver field.
lym shuttle join is internal/shuttlecli/join.go: it refuses a runner that is not brokered, else prints JoinRun's recorded result.
Inside a tent, newCardFixer and fixVerifyDeps hand Registrar an empty owner.
webstercli gained the websterCLI.worktreeName field, set in wireHub, which the tented run names to RunKind as its target.
The tented run branch is in internal/webstercli/tentedrun.go, reached from runCmd ahead of the reedUp boot.
wireStandalone refuses inside a tent through shuttleengine.NoBrokerRequest.
The comment lint (lym loom lint-comments) splits long comment lines, so keep each line short.

Reads:
- `internal/shuttlecli/cli.go` lines 80-160: Command's persistent pre-run, which built reed and the runner inline, and the verb registration
- `internal/gatecli/cardfixer.go` lines 109-209: strandRig, newStrandRig and newCardFixer, where the fixer's reed, runner and Registrar owner are built
- `internal/webstercli/wiring.go` lines 190-262: wireHub's reed, runner and setRunner wiring, and the masterStrand lookup
- `internal/webstercli/run.go` lines 87-172: runCmd, where the tented branch sits ahead of the standalone reed bring-up and runAndSync
- `internal/shuttleengine/brokered.go` lines 19-175: Broker, BrokeredResult, NoBrokerRequest, NewBrokeredRunner, Runner.RunKind and Runner.JoinRun

## Batch 06-batten-burler-weaver-through-seam, attempt 1

battencli has one helper, primeAccess(location, dirs) in cancelcmd.go, which primeShuttle, primeShuttleRunner, IntakeShuttle and ArbiterStrandLive build through.
IntakeShuttle sets the pause geometry on its runner, as it did through ShuttleRunner.
weavercli's resetDepsFor passes a zero Worktree to Access, as it passed none to shuttleengines.New.
burlercli's runCmd refuses inside a tent after ShouldAbort and before the profile read.
The pre-run's wireHub builds through Access, so a tented burler pane dials the broker before the refusal.

Reads:
- `internal/shuttleengines/access.go`: Access, AccessSpec and ReedAccess, the seam the callers build through
- `internal/battencli/cancelcmd.go` lines 565-610: primeShuttleRunner and the new primeAccess helper
- `internal/burlercli/run.go` lines 150-205: runCmd's RunE, where the tented refusal sits

## Batch 08-loom-through-broker, attempt 1

New file internal/loomcli/tented.go holds pairAccess (the one Access build, used by pairShuttleRunner and tentedResume), tentedStep, tentedStart, tentedStartFields, tentedResume and recordedFailure.
resolvePersistentPreRun aborts a tented step and also replaces cmd.RunE with a no-op, because clihelp.Abort ignores a zero exit code and a finished step would otherwise run its body.
tentedResume returns its failure and resumeCmd reports it; tentedStart reports its own failures through clihelp.SetExit.
Brokered arbiter closure is loomCLI.brokeredArbiter in arbiter.go, set as Deps.Brokered; the Go driver's tackler shuttle is built in goDriverDepsFor.
TestCall_SpawnPath gained one subtest for the brokered call, using the new callFixture.brokered field.
The cold fixer split comment lines in loomcli/doc.go, looparm.go, tented.go and shedarbiter/doc.go to pass lint-comments.

signature change: plan:internal/loomcli#loomCLI.tentedStep: func (c *loomCLI) tentedStep(cmd *cobra.Command, args []string) int -> same (unchanged; listed only to say it resolves its own location, since the pre-run has not armed c.location yet)

Reads:
- `internal/loomcli/cli.go` lines 283-320: resolvePersistentPreRun, where the tented step branch sits before arm
- `internal/loomcli/start.go` lines 628-730: startCmd RunE, where the tented start branch follows the bootstrap lock
- `internal/shedarbiter/call_test.go` lines 400-700: TestCall_SpawnPath table and loop, and callFixture.deps

## Batch 09-creel-parent-from-daemon, attempt 1

orchroute.ParentOf is in runpost.go; Live's tented branch (holdsOrchStrand) is in live.go.
creelengine: Request.ToParent, Response.Receiver, Options.ParentReceiver; dispatch's post resolves through it.
A waiting post carries the receiver in postStamp, so its pending and final responses name it.
creelcli: parentPostRouting and daemonParentReceiver are in parentreceiver.go; postCmd makes one call of the former.
The tented subtest is in TestCreelCLI, with rig.parentLive read by the daemon's ParentReceiver.
The lint-comments cold fixer splits long comment lines, so keep each line short.

Reads:
- `internal/creelcli/cli.go` lines 331-470: postCmd, where the parent routing and the ToParent request are built
- `internal/creelengine/server.go` lines 408-430: daemon.dispatch's post case
- `internal/creelcli/cli_test.go` lines 310-440: the rig struct and rig.startDaemon

## Batch 10-tented-reed-orch-verbs, attempt 1

Reed's tented wiring and brokeredStrandOps are in internal/reedcli/tented.go, with tentedRefusedVerbs and tentedRemoveRefusal.
reedCLI gained tentedRunner and tentedReed; a non-nil tentedReed is what list and remove read as "tented".
Orch's wireTented, brokeredOrchStrands, tentedRefusedVerbs and tentedRestartHint are in internal/orchcli/tented.go.
areacli's attach-client and place-window refuse inside a tent at the start of their verb function.
The comment lint splits long comment lines, so keep each line short.

Reads:
- `internal/reedcli/cli.go` lines 153-254: Command's persistent pre-run, where the tented refusal and wireTented sit
- `internal/orchcli/cli.go` lines 189-231: commandOf's persistent pre-run, where the tented refusal and wireTented sit
- `internal/orchcli/status.go` lines 196-246: statusCmd's RunE, where the restart hint branch sits
- `internal/shuttleengines/access.go`: Access, AccessSpec and ReedAccess, the seam both wireTented functions build through

## Batch 11-broker-docs-pattern-tmux, attempt 1

The card gate passes (tier0, tier1 over creelcli, guards); the tier2 test passes locally in about 310s but breaks tier2's 60s package budget, which only the parent can lift (see need).
The test skips on a host whose home is read-only or whose kernel lacks Landlock ABI 9, as the gate's farm host does; run it with lym gate test --host local --tier 2 ./internal/creelcli -- -run TestSmokeTentedCallerReachesReedOnlyThroughTheBroker.
Each run writes one approval of a throwaway config path into the user's tenter approval store, which no environment variable moves.
claude.keep_warm_cap cannot be below 60s, so the card's few seconds is impossible; the test sets 60s and waits out five caps.
Two production fixes ride in the card 11 commit: shuttleengine's startBrokered sends the engine set's default engine (row added to TestRunner_Brokered), and loomcli's shuttleSpecOf no longer sets Parent to the parent orch name, which reed refused as an unknown guid.
The test fits the shipped agent policy to the hermetic hub: lym_temp read-only, an exec grant for the stub provider, and read_only entries for the account's settings and plugins.
Home and state directory lie under /var/tmp, outside lym's temp root, which the policy lets a tent write.
Its shell strands run exec sh, since reed relaunches a pane holding only its login shell.
Step 8 rewrites the GUID of a strand named rewritten, not the caller's own, since reed relaunches a strand whose GUID no record matches.
Step 9 points the orch's state at a copy of the worker's run record, since creel refuses a tented sender's mail to an untented strand.
The board note is filed as E2 in project closed-area, waiting on tented-verbs-via-broker.

signature change: plan:internal/creelcli#brokerHub.tented: func (h *brokerHub) tented(t *testing.T, pane string, argv ...string) (int, string) -> same (unchanged; startTented and tentedCall.wait were added beside it so a step can watch a call that waits out its cap)

Reads:
- `internal/creelcli/smoke_helpers_test.go`: smokeHub, newSmokeHub and the pane helpers the broker hub builds on
- `internal/tenting/agentpolicy/grants.yaml`: lym's agent policy, which the test fits to its hermetic hub
- `internal/strandbroker/rundir.go`: the broker run directory, RunDir and the recorded result
- `internal/reedengine/resume.go` lines 118-200: Resume, which relaunches a strand bound to a shell-only pane

## Batch 11-broker-docs-pattern-tmux, attempt 2

Attempt 2 found card 11 already committed (46c704c86) with a clean tree; the card gate (tier0, tier1 over creelcli, guards) passed.
The tier2 test TestSmokeTentedCallerReachesReedOnlyThroughTheBroker runs about 310s and was not run by this gate;
it needs the gate.package_budget_exempt entry for internal/creelcli (budget_sec 400), which the parent has settled.
Run it with lym gate test --host local --tier 2 ./internal/creelcli -- -run TestSmokeTentedCallerReachesReedOnlyThroughTheBroker.
The test skips on a read-only home or a kernel without Landlock ABI 9.

signature change: plan:internal/creelcli#brokerHub.tented: func (h *brokerHub) tented(t *testing.T, pane string, argv ...string) (int, string) -> same, unchanged; startTented and tentedCall.wait were added beside it so a step can watch a call that waits out its cap (a step needs to watch a call that waits out its keep-warm cap)

Reads:
- `internal/creelcli/smoke_helpers_test.go`: smokeHub, newSmokeHub and the pane helpers the broker hub builds on
- `internal/tenting/agentpolicy/grants.yaml`: lym's agent policy, which the test fits to its hermetic hub
