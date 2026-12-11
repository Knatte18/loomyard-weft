## Batch 01-reed-record-bound-panes, attempt 1

Own-window panes sit in the session listing (windows), not in the shell-window listing (live).
Card 1's record reads therefore take `sessionPanes(live, windows)` (identity.go), not live alone.
Card 2's `recordPaneLocked` reads the strand's own record file; `killablePaneLocked` and `removedPaneIDsLocked` are the
one-line seams every kill site calls, and both list the session once through `listSessionPanesLocked`.
`ReplayStrand` switches the engine to record-pane mode only for its launch and restores the mode after.
The comment lint rewraps comments after a gate run: read identity.go, doc.go, lock.go and reconcile.go again before editing them.
A fake-tmux test that removes a pane must script list-panes so the pane drops out after kill-pane,
or the reconcile after the kill reaps it again; `recordPaneEngine` in identity_test.go does so.

Reads:
- `internal/reedengine/identity.go`: identity record scan, bindings, restore and the record-pane mode helpers
- `internal/reedengine/reconcile.go`: planReconcile, ownWindowsHoldingNoStrand and reconcileLocked
- `internal/reedengine/lifecycle.go` lines 775-876: Resume, whose launch loop moved to resumelaunch.go
- `internal/reedengine/spawn.go` lines 86-110: launchStrandLocked and its previousPaneID
- `internal/reedengine/hold.go`: EndStrandProcess, ReleaseStrandHold and RelaunchStrand

## Batch 03-shuttle-broker-entries, attempt 1

Card 3: `tenterSeams.required` is read by `launchWithTenter` and `reviveLine`; `tenterRequiredError` in tenter.go builds the refusal.
`RevivalWrap` and `RevivalWrapRequiringTenter` share `revivalWrapUnder`.
`RelaunchUnderAccount` (accountrelaunch.go) builds its `Spec` from the run record's Role, Engine, Model, Interactive, OutputFiles and ForkSubagents,
normalizes it with `normalizeAttachSpec`, rebuilds the `*Run` through `reconstruct`, and calls `relaunchUnderAccount(relaunchContinue, true)`.
A new `Errorf` return in a shuttleengine function needs an entry in `auditedNegativeVerdictReturns` in completionsignal_enforcement_test.go.
Card 5: `webstercli.RunAndSync` wires with `preflight.ModeHub` and `location.AnchorPath()` as the directory, and takes no test of its own.
The gate's cold fixer rewraps comments after a gate run; read the files again before editing them.

Reads:
- `internal/shuttleengine/tenter.go` lines 200-510: tenterSeams, RevivalWrap, reviveLine, launchWithTenter and the tenter check helpers
- `internal/shuttleengine/accountrelaunch.go` lines 215-430: relaunchUnderAccount, relaunchSpec and the relaunch end helpers
- `internal/shuttleengine/attach.go` lines 293-410: reconstruct and normalizeAttachSpec
- `internal/shuttleengine/completionsignal_enforcement_test.go` lines 125-170: auditedNegativeVerdictReturns, the audited Errorf return counts
- `internal/webstercli/run.go` lines 20-160: runDeps, RunAndSync and the run verb's fabric sync mapping
- `internal/webstercli/cli.go` lines 194-236: resolvePersistentPreRun and its call to wire

## Batch 04-creel-broker-verbs, attempt 1

Card 4 landed. `Broker`, `BrokerPeer` and `IsBrokerVerb` live in the new internal/creelengine/broker.go beside `serveBroker`.
The verb constants and the `Broker` fields of Request and Response are in protocol.go, and `Options.Broker` is in server.go.
`serve` routes a broker verb ahead of `resolve`, so it never lists strands.
`BrokerPeer.Gone` is the peer's pidfd poll and is valid only until `Broker.Serve` returns.
`TestDaemon_Protocol` has three new rows over a `recordingBroker` and the rig's `broker` field.
The gate's comment fixer rewraps comments after a run: read doc.go and server.go again before editing them.

Reads:
- `internal/creelengine/server.go` lines 35-80: Options, where the Broker field sits
- `internal/creelengine/server.go` lines 268-370: serve, resolve, refuseOtherArea and fail
- `internal/creelengine/protocol.go`: the verbs, Request, Response and maxRequestBytes
- `internal/creelengine/server_test.go` lines 32-120: the rig and its options
- `internal/creelengine/server_test.go` lines 1014-1067: the other-area rows of TestDaemon_Protocol and the end of its table

## Batch 06-strandbroker-rules, attempt 1

Card 6 landed as internal/strandbroker: request.go (Request, Spec, Answer, kinds), facts.go (Record, Pane, Worktree,
BrokeredRun, Facts, Action and the listing types), refusal.go (Refusal with a Rule, every refusal names a way forward),
place.go, decide.go and decidestart.go, rundir.go (RunRequest, RunResult, RunDir and the three files).
Beyond the card's names: Verb constants VerbStart, VerbList, VerbEnd and VerbRelaunch are what Decide takes
(card 7 maps creel's broker-* verbs onto them); StrandTarget is an Action's target with the record's binding only when
that pane is live, so a held, unbound or stale-bound strand carries an empty binding; Facts also carries
TenterAbsence and TentingKeyName (the shell renders the key through configengine's helper).
Record.Worktree holds the worktree's root path, matched to Worktree.Path; Worktree.Beam is declared but no rule reads it.
A typed start with an empty Engine is refused, since only a named provider engine is known to start an LLM session;
card 7 and 8 clients must name the engine.
An ungated start needs both a spec and a non-empty prompt.
The prime's owner is runproc.HubOwner, whose value is _bolt.
The gate's cold fixer rewraps comments and may replace literals after a run; read the files again before editing.

Reads:
- `internal/shuttleengine/spec.go` lines 21-170: shuttleengine.Spec fields the broker's Spec mirrors
- `internal/reedengine/identity.go` lines 50-300: StrandIdentityDir and ScanStrandIdentities, the per-anchor identity records filtered by Socket
- `internal/lymdirs/dirs.go` lines 225-250: ReedIdentityDirName and BrokerRunDirName
- `internal/creelengine/broker.go` lines 1-60: the Broker seam and BrokerPeer that card 7's shell implements

## Batch 07-strandbroker-handler, attempt 1

Card 7: the shell is in internal/strandbroker handler.go (Serve, Place, carry-out), handlerfacts.go (facts and the run-directory scan) and handlereffects.go (end, spawnRunner).
Beyond the card's names: Facts gained Socket, which Place reads, so Serve wires the prime once, inside facts().
ListedStrand gained RunDir, which list fills from shuttleengine.FindRun.
RoleBrokerRunner lives beside the other roles in internal/runproc/record.go, not only in doc.go.
The runner is `lym loom broker-run <dir>` (RunnerVerb): argv is [lym, "loom", RunnerVerb, dir], and card 8's verb must match.
A runner is live when a runproc record of RoleBrokerRunner under the request's Owner carries the run directory in its argv.
A worktree whose origin record cannot be read keeps an empty Parent, so no orch parents it.
Identity records' Worktree is mapped from the engine's anchor to the worktree root before Place and Decide read it.
The note for D9 is filed on the board as the note creel-mail-sender-identity in the closed-area project.
Card 9: daemonOptions sets Broker through wireBroker, a closure over wireShuttle with a zero reedengine.Outside.
The gate's comment fixer rewraps comments after a run: read the files again before editing them.

Reads:
- `internal/strandbroker/decide.go`: Decide, callerScope and the scope rules the handler's Action carries
- `internal/strandbroker/rundir.go`: RunDir, RunRequest, RunResult and the run directory's three files
- `internal/reedengine/identity.go` lines 22-72: StrandIdentity, PaneBinding and StrandIdentityDir
- `internal/reedengine/serverpanes.go` lines 77-117: ServerPanes.Bindings and Engine.ListServerPanes
- `internal/creelcli/delivery.go` lines 98-143: wireReed and wireShuttle, which the broker's Wire closure reuses
- `internal/creelcli/daemon.go` lines 91-111: daemonOptions, where the Broker field is filled

## Batch 08-loom-broker-runner, attempt 1

Card 8: the hidden `lym loom broker-run` verb is internal/loomcli/brokerrun.go (brokerRunCmd, runBrokered and one runBrokered* helper per kind).
It arms the CLI through c.arm with verb start, step, arbiter or resume, and `*c.spec = armed` as the pre-run does.
The restart checks (refuseRestart, refuseOverUnfinishedMerge) get context.Background(), so their SetExit never changes the verb's exit code.
The worktree check also stats location.AnchorPath(), because lymcwd.NamedWorktree builds a Location without reading the worktree.
The loom-arbiter kind reads the attempt's envelope, report and case-brief paths from loomengine.ReadArbiterAttempt and runs arbiterVerb.
shuttleSpecOf forwards a caller's typed spec.
Parent decision: promptengine_enforcement_test.go (handWrittenForwarder) and shuttleparity's skippedPlaces exempt internal/loomcli/brokerrun.go by name; handWrittenDirectory is unchanged.
The gate's comment fixer rewraps comments after a run: read brokerrun.go, cli.go and doc.go again before editing them.
Result outcomes: "failed" or a shuttle outcome string, "done" for a kind that ran.

Reads:
- `internal/loomcli/arm.go` lines 205-291: arm and armAt, which wire the CLI for a verb
- `internal/loomcli/start.go` lines 82-118: startLLMDriverArm
- `internal/loomcli/resume.go` lines 291-368: resumeCmd's bootstrap lock and refuseRestart use
- `internal/strandbroker/rundir.go`: RunRequest, RunResult and the run directory's three files

## Batch 10-dobby-creel-restart, attempt 1

Card 10: ensureCreelWhileTenting is in internal/beamcli/dobbyprime.go and primeTick joins its error beside ensureSlackRelay's.
creelcli.ErrDaemonNotSpawnedUnderTest is spawnDaemon's refusal under go test; creelengine's connect wraps it with %w, so errors.Is matches.
TestHubDobbyDeps_PrimeTickEnsuresRelay sets shuttle.tenting through configengine.Set at the end, so its earlier ticks run with the switch off.
The gate's cold fixer reworded a doc.go line: the fabric-vocabulary guard flags "host-side" as a fabric-sense phrase.

Reads:
- `internal/beamcli/dobbyprime.go`: hubLogins reads shuttle.tenting through LoadConfig and TentingUnreadable; primeTick joins the tick's errors.
- `internal/beamcli/dobbydeps_integration_test.go` lines 374-447: TestHubDobbyDeps_PrimeTickEnsuresRelay, whose rig the creel assertions extend.
- `internal/beamcli/dobbydeps_integration_test.go` lines 523-562: startCreelDaemon, which runs creel's daemon in process for a hub.
- `internal/creelcli/spawn.go` lines 53-84: spawnDaemon and its refusal under go test.
- `internal/creelcli/goclient.go` lines 74-80: StartHubDaemon, which reaches the daemon and starts one when none answers.
