---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/shedcli/cli.go#resolvePersistentPreRun
    origin: handler
    summary: "The tented LLM driver runs `lym shed step <run-id> --until-stop`, which has no broker branch, so the step loop runs inside the tent against reed."
    fix: "In internal/shedcli/cli.go resolvePersistentPreRun, when tenting.Inside(), the verb is `step` and the run's seed names a recipe the table arms through loomcli.ArmAt, run the brokered step instead of arming: export a wrapper in internal/loomcli/tented.go around loomCLI.tentedStep, call clihelp.Abort with its code, and replace cmd.RunE with a no-op as loomcli's pre-run does. In tentedStep accept any run-id argument for which shedrun.ResolveRunID(location, arg) equals location.WorktreeName, not only shedrun.SelfRunID, because the driver stencil (contracts/stencils/shed/shed-template-driver.md) and the arbiter relaunch line carry the resolved id."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/strandbroker/decidestart.go#callerScope.checkSpecRequest
    origin: lens:code-affected-set
    summary: "Every tented `lym shuttle open` is refused: openBrokered sends an ungated start with no prompt, and the broker refuses an ungated start whose prompt is empty."
    fix: "In checkSpecRequest, admit an empty prompt when spec.Unawaited is set. In internal/loomcli/brokerrun.go runBrokeredUngatedStart, serve an empty prompt with c.runner.Open (role, model choice, segment, permission mode, skills), record its strand with strandbroker.WriteRunStrand and return a done result without waiting. Add the empty-prompt unawaited row to TestDecide in internal/strandbroker/decide_test.go. Unverified: whether Runner.StartGated accepts an empty prompt, which is why the fix routes to Open."
  - id: F3
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/brokered.go#Runner.startBrokered
    origin: lens:code-correctness
    summary: A brokered start the host runner failed before any strand existed returns a handle with an empty strand GUID and a nil error.
    fix: "In startBrokered, after the join, when joined.StrandGUID is empty and joined.Result carries an Error, return that error naming the run id. Add the new negative return to auditedNegativeVerdictReturns in completionsignal_enforcement_test.go with its justification, and add a row to TestRunner_Brokered whose listed run holds a failed result and no strand."
  - id: F4
    severity: BLOCKING
    class: design
    location: internal/loomcli/arbiter.go#loomCLI.brokeredArbiter
    origin: lens:code-correctness
    summary: "The tented arbiter always fails: it asks for attempt 0, and the host runner reads that attempt's record, while attempts are numbered from 1 and none is created for a fresh stop."
    fix: "In internal/loomcli/brokerrun.go runBrokeredLoomArbiter, when the attempt is 0, do not call ReadArbiterAttempt: build shedarbiter.Input from the run's own files, taking EnvelopePath from shedrun.LoopEnvelope(location, c.runID), and leave the report path empty. Unverified: that the loop envelope file has the shape Settle parses and still exists at arbiter time; the fixer must read shedarbiter's stopEnvelope parsing and the loop's delivery rename first. The request set carries no envelope path, so the tented --envelope argument cannot be forwarded."
  - id: F5
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/stop.go#Runner.stopRecorded
    origin: lens:code-correctness
    summary: "A tented step stop records the run stopped and then calls BrokerReed.RemoveStrand, which refuses, so no End is sent and the agent keeps running."
    fix: "In stopRecorded, after recordStop, a runner with a broker must end the strand through r.stopBrokeredStrand(guid) instead of removeStrandIfPresent, and only when the broker lists the guid. Add a TestRunner_Brokered row that drives StopStepRuns over a brokered runner and asserts the End request."
  - id: F6
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/brokered.go#Runner.stopBrokeredStrand
    origin: handler
    summary: "A brokered StopStrand of an already removed strand fails where the in-process one is a no-op, so a tented Master's begin-batch and recover-batch refuse to reclaim a finished recovery strand."
    fix: "Declare an exported sentinel error in brokered.go, wrap it in stopBrokeredStrand's unlisted-GUID error, and treat it as already stopped at the callers that rely on the no-op: the prior-strand reclaims in internal/websterengine/beginbatch.go and recoverbatch.go, RemoveRecoveryStrands in strand.go, the stops in internal/gatefixer and the arbiter strand stop in internal/loomcli/circling.go. A removed strand's identity record is deleted (internal/reedengine/strand.go), so the broker no longer lists it. Unverified: that no caller in that set can hold a live strand outside its own listing scope; the fixer must check each before tolerating the sentinel there."
  - id: F7
    severity: BLOCKING
    class: design
    location: internal/creelengine/brokercall.go:44
    origin: lens:code-affected-set
    summary: "The no-daemon reason names the config key `shuttle.tenting` as a string literal, which PATTERN-config-key-names forbids."
    fix: "Reword the message so it names no config key, for example `while tenting is on`; creelengine does not import the package that declares the key constant."
  - id: F8
    severity: MEDIUM
    class: scope
    location: internal/creelcli/smoke_broker_test.go#TestSmokeTentedCallerReachesReedOnlyThroughTheBroker
    origin: lens:code-scope
    summary: "Step 5 runs `lym loom step` without --until-stop, which the tented branch refuses locally, so no gated kind reaches the broker and no recorded failed result is read."
    fix: "Pass --until-stop in step 5 and assert that a new broker run directory holds a loom-step request and a failed result, besides the failed envelope and exit 1. Run that one test through lym gate test on ./internal/creelcli. Unverified: that the assertion fails once the gated path is broken."
  - id: F9
    severity: MEDIUM
    class: design
    location: internal/loomcli/tented.go#loomCLI.tentedStep
    origin: lens:code-correctness
    summary: "A step envelope with ok false exits 0 in a tent, because the host records a done result whatever the step's exit code and tentedStep returns 0 for it."
    fix: "In tentedStep, after printing the recorded answer, decode its `ok` key and return 1 when it is false."
  - id: F10
    severity: MEDIUM
    class: design
    location: internal/loomcli/brokerrun.go#loomCLI.runBrokeredUngatedStart
    origin: lens:code-correctness
    summary: "Replacing Run with StartGated records a not-ready start as `failed` with no run directory, where the run used to record died or timeout with its directory."
    fix: "Have the runner expose the start's not-ready result to this caller (an exported form of Runner.start that returns the run, the result and the error), and on errors.Is(err, shuttleengine.ErrNotStarted) record the result's outcome and run directory with no Error, as RunGated classifies it."
  - id: F11
    severity: MEDIUM
    class: design
    location: internal/loomcli/brokerrun.go#loomCLI.runBrokeredUngatedStart
    origin: handler
    summary: "The host runner waits on an unawaited session, which StartSession never does, so a live agent session is recorded as timed out once the run deadline passes."
    fix: "In runBrokeredUngatedStart, when spec.Unawaited is set, record the strand and return a done result with the run directory without calling handle.Wait."
  - id: F12
    severity: MEDIUM
    class: design
    location: internal/loomcli/brokerrun.go#loomCLI.runBrokeredUngatedStart
    origin: lens:code-correctness
    summary: "A spec with no output file is probed by an empty output set, which matches every other no-output run, so a tented agent start can join another live session."
    fix: "Call c.runner.ProbeGated only when len(spec.OutputFiles) > 0; otherwise start at once."
  - id: F13
    severity: MEDIUM
    class: design
    location: internal/shuttleengine/brokered.go#Runner.brokeredRun
    origin: lens:code-correctness
    summary: "A brokered handle's RunDir is the shuttle runs root the broker's ticket carries, not the run's own directory."
    fix: "In brokeredRun, look up the listed strand whenever run.Result carries no RunDir and run.StrandGUID is set, and let a non-empty strand RunDir replace the ticket's directory."
  - id: F14
    severity: MEDIUM
    class: design
    location: internal/loomcli/tented.go#loomCLI.tentedResume
    origin: lens:code-correctness
    summary: "A tented `lym loom resume --why` drops the reason silently, where the host verb records it as the settlement."
    fix: "Pass `why` to tentedResume and call c.recordSettle(\"resume\", why) after a successful relaunch, as resumeFromRunState does. Unverified: that recordSettle's writes are reachable from a tent; if they are not, refuse --why inside a tent through shuttleengine.NoBrokerRequest."
  - id: F15
    severity: LOW
    class: design
    location: internal/shuttleengine/brokered.go#Runner.join
    origin: lens:code-correctness
    summary: A List failure during a join is returned without the run id.
    fix: "Wrap the List error in join with the run id and `lym shuttle join <id>`."
  - id: F16
    severity: LOW
    class: design
    location: internal/strandbroker/handlerfacts.go#Handler.brokeredRuns
    origin: lens:code-correctness
    summary: A runner that records its result and exits between the result read and the liveness read is listed as ended with no result.
    fix: In brokeredRuns, call h.runnerLive before ReadRunResult and ReadRunStrand.
  - id: F17
    severity: LOW
    class: design
    location: internal/creelcli/cli.go#postCmd
    origin: lens:code-correctness
    summary: A tented `post --parent --wait` that reconnects prints an empty receiver, since the wait-reply response carries none.
    fix: "Keep the receiver from the first response that carries one and assign resp.Receiver only when it is non-empty. Unverified: that CallWatching hands the post's pending response to the progress callback; if it does not, have the daemon's wait-reply answer carry the receiver."
  - id: F18
    severity: LOW
    class: design
    location: internal/shuttleengine/brokered.go#resultOfBrokered
    origin: lens:code-correctness
    summary: "A tented `lym shuttle run` answers empty sessionId and lastAssistantMessage and drops apiError and deathCause."
    fix: "Add those four fields to strandbroker.RunResult and shuttleengine.BrokeredResult, fill them in runBrokeredUngatedStart from the run's Result, map them in strandbroker's resultOf and in resultOfBrokered."
  - id: F19
    severity: LOW
    class: design
    location: internal/creelengine/brokercall.go#Client.Broker
    origin: handler
    summary: "The broker exchange runs with no timer, although card 1 gives the request the client's per-call timeout, so a daemon that accepts and never answers blocks a tented verb past its cap."
    fix: "Pass exchange a timer of retryCap on the client's clock instead of nil, return its timeout naming the request as possibly served, and change the sentence in pattern/PATTERN-strand-broker.md and the Broker doc comment to match."
  - id: F20
    severity: LOW
    class: scope
    location: internal/creelcli/smoke_broker_test.go#TestSmokeTentedCallerReachesReedOnlyThroughTheBroker
    origin: lens:code-scope
    summary: Steps 2 and 8 do not assert the run's reed parent or that the sibling strand's pane is bound again.
    fix: "In step 2 assert the child's parent in the pair's reed.json equals what an in-process start with no parent records; in step 8 assert the sibling's PaneID in reed.json is siblingPane again. Unverified: the parent value an in-process start records, and that either assertion fails once the behaviour breaks."
  - id: F21
    severity: LOW
    class: consistency
    location: pattern/PATTERN-strand-broker.md:56
    origin: lens:code-affected-set
    summary: "The background names an orch verb `remote-control-on`; the verb is `rc-on`."
    fix: Replace `remote-control-on` with `rc-on`.
  - id: F22
    severity: LOW
    class: consistency
    location: internal/orchcli/live.go#OrchLive
    origin: lens:code-affected-set
    summary: "OrchLive's doc comment states only reed's reading, which is false inside a tent."
    fix: "Add that inside a tent it reads no reed server and reports live when the orch state records a strand the worktree's reed state holds."
  - id: F23
    severity: NIT
    class: consistency
    location: internal/loomcli/looparm.go#pairShuttleRunner
    origin: lens:code-affected-set
    summary: Comments on pairShuttleRunner, reedcli's strandEngine and shuttlecli's file header still describe the old wiring.
    fix: "Drop `serves a verb that only stops a strand` from pairShuttleRunner's comment, say in strandEngine's comment that it returns the set strands seam, and reword the header of internal/shuttlecli/cli.go to name the access seam instead of a reed engine."
---

### [BLOCKING] The tented driver's step verb is not routed

**Location:** `internal/shedcli/cli.go#resolvePersistentPreRun`
**Issue:** The driver stencil tells the driver to run `lym shed step {{.run_id}} --until-stop`.
The only tented step branch is in loom's pre-run.
`shedcli` arms the run through `loomcli.ArmAt` and steps in process, where loom's step hook calls `c.reed.Up()` on a socket the tent does not grant.
Every step of a tented LLM driver therefore fails.
`tentedStep` would also refuse the driver's run id, which is the worktree's name and not `self`.

### [BLOCKING] Tented `lym shuttle open` is always refused

**Location:** `internal/strandbroker/decidestart.go#callerScope.checkSpecRequest`
**Issue:** `openBrokered` sends no prompt and `checkSpecRequest` refuses `req.Prompt == ""`.
The `Open` row of `TestRunner_Brokered` uses a fake broker that accepts it.

### [BLOCKING] A failed brokered start reads as success

**Location:** `internal/shuttleengine/brokered.go#Runner.startBrokered`
**Issue:** The join returns on a recorded result, and `brokeredRun` builds a handle with no strand and no error.
`lym shuttle agent` answers `ok` with an empty guid, and the intake agent is recorded with no strand.

### [BLOCKING] The tented arbiter asks for an attempt that does not exist

**Location:** `internal/loomcli/arbiter.go#loomCLI.brokeredArbiter`
**Issue:** It passes attempt 0, and `runBrokeredLoomArbiter` calls `ReadArbiterAttempt` for that number.
`Settle` numbers attempts from 1 and is short-circuited in the tent, so the read fails.

### [BLOCKING] A tented step stop ends nothing

**Location:** `internal/shuttleengine/stop.go#Runner.stopRecorded`
**Issue:** `StopStepRuns` on a brokered runner writes `stopped` into the run record and then removes through `BrokerReed`, which refuses.

### [BLOCKING] A brokered stop of a gone strand fails

**Location:** `internal/shuttleengine/brokered.go#Runner.stopBrokeredStrand`
**Issue:** The in-process `StopStrand` of a removed strand does nothing.
The brokered one errors, and the webster reclaim sites return that error.
Card 2 asks for the error on an unlisted GUID, so the fix lets those callers tell it apart and leaves the card's behaviour in place.

### [BLOCKING] A config key is written as a literal

**Location:** `internal/creelengine/brokercall.go:44`
**Issue:** `PATTERN-config-key-names` requires a key named in a message to be rendered by the key-name helper from named constants.

### [MEDIUM] The tmux test's gated-kind step never reaches the broker

**Location:** `internal/creelcli/smoke_broker_test.go`, step 5
**Issue:** Without `--until-stop` the expected failure is a local refusal.
The acceptance criterion's failed verdict read from `list` is untested end to end, and the test's doc comment claims it.

### [MEDIUM] A failed tented step exits 0

**Location:** `internal/loomcli/tented.go#loomCLI.tentedStep`
**Issue:** `driverStep` discards `RunUntilStop`'s exit code, so the printed `ok:false` envelope comes with exit 0.

### [MEDIUM] A not-ready brokered start loses its outcome

**Location:** `internal/loomcli/brokerrun.go#loomCLI.runBrokeredUngatedStart`
**Issue:** `StartGated` returns only an error for `ErrNotStarted`, where `Run` returned a died or timeout result with the run directory.

### [MEDIUM] The host runner waits on unawaited sessions

**Location:** `internal/loomcli/brokerrun.go#loomCLI.runBrokeredUngatedStart`
**Issue:** `Run.Wait` has no case for `Spec.Unawaited`, so its deadline ends the record as timed out under a live agent session.

### [MEDIUM] A no-output start can join another session

**Location:** `internal/loomcli/brokerrun.go#loomCLI.runBrokeredUngatedStart`
**Issue:** `collectAttachCandidates` compares output sets, and an empty set equals an empty set.

### [MEDIUM] A brokered handle names the runs root

**Location:** `internal/shuttleengine/brokered.go#Runner.brokeredRun`
**Issue:** The broker's ticket carries the runs root, and a non-empty ticket directory skips the strand's own.

### [MEDIUM] `--why` is dropped by a tented resume

**Location:** `internal/loomcli/tented.go#loomCLI.tentedResume`
**Issue:** Neither the tented branch nor the relaunch request carries it.

### [LOW] A join's list failure names no run

**Location:** `internal/shuttleengine/brokered.go#Runner.join`
**Issue:** The error is returned bare, so the caller has no id to join again.

### [LOW] A finished run can read as ended

**Location:** `internal/strandbroker/handlerfacts.go#Handler.brokeredRuns`
**Issue:** Liveness is read after the result, leaving a window in which a successful run fails its join.

### [LOW] A reconnected parent post prints no receiver

**Location:** `internal/creelcli/cli.go#postCmd`
**Issue:** The resumed `wait-reply` answer has no `Receiver`.

### [LOW] Tented run envelopes lose identity fields

**Location:** `internal/shuttleengine/brokered.go#resultOfBrokered`
**Issue:** The recorded result carries none of the session, last message, API error or death cause.

### [LOW] The broker exchange has no timer

**Location:** `internal/creelengine/brokercall.go#Client.Broker`
**Issue:** The retry cap bounds only the retries.

### [LOW] Two planned assertions are missing

**Location:** `internal/creelcli/smoke_broker_test.go`, steps 2 and 8
**Issue:** Card 11 asks for the run's parent and for the sibling's pane to stay bound.

### [LOW] A wrong verb name in the PATTERN background

**Location:** `pattern/PATTERN-strand-broker.md:56`
**Issue:** `remote-control-on` is no verb.

### [LOW] `OrchLive`'s doc comment is stale

**Location:** `internal/orchcli/live.go#OrchLive`
**Issue:** It omits the in-tent reading.

### [NIT] Stale wiring comments

**Location:** `internal/loomcli/looparm.go#pairShuttleRunner`
**Issue:** Three comments describe the in-process wiring as the only one.

## Rejected

- The widened import allowlist, the new tripwire entries and the lowered ratchet entries as loosened checks: cards 2 and 4 require them, each records a new member with its justification, and the members moved out of `run.go` and `wait.go` differ only in comment wrapping.
- Two keep-warm caps in one tented call (code-correctness F10): each join takes its cap from the resolver, and the first ends as soon as the strand is listed, after startup.
- The nested step envelope after a join cap (code-affected-set F5): the record has a capped caller exit naming the run, and calling the step again joins the same run.
- `lym loom run`, `lym area boot-session` and `orchcli.BeamUp` still building in-process reed: the plan defers them to a board note.
- A tented orch stop overwriting its interrupted mark: the host's stop leaves a terminal record alone.
