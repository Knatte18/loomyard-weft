---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/loomcli/brokerrun.go#runBrokered
    origin: handler
    summary: "No kind of the host runner ever records a gate verdict: RunResult.GateVerdict is declared and round-tripped in TestRunFiles but written by no producer, though D5 and card 8 require the result to hold the gate verdict where the kind judges one."
    fix: "In internal/loomcli/brokerrun.go set RunResult.GateVerdict in the result each gated kind returns (runBrokeredWebster and runBrokeredLoomStep, plus the arbiter kind where its envelope carries one), from the verdict that kind's own result or envelope reports. Which field of websterengine.RunResult and of the step envelope holds the verdict is unverified, since the fixer must read websterengine's RunResult and the loom step envelope to pick it. When a kind's envelope already carries the verdict and a separate field adds nothing, drop GateVerdict from RunResult and TestRunFiles instead and keep the verdict in Answer. Either way add the verdict to the assertion of one broker-run test that reaches a kind, so the field is no longer pinned only by a round trip."
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/loomcli/brokerrun.go#requireTentedRelaunch
    origin: lens:code-correctness
    summary: "Every ungated start, replay and account relaunch goes through c.arm(..., start), which sets loomPath and runs refuseUnservedRecipe on the target worktree's seed recipe, so a worktree whose seed names a non-loom recipe is refused with run recipe is not a loom recipe and a way forward about lym shed verbs that fits none of these kinds."
    fix: "In internal/loomcli/brokerrun.go make requireTentedRelaunch (through armFor) wire the runner and reed engine for the target without the loom-recipe service check, for example by arming with loomPath left false or by calling the wiring step armAt performs after its refusals (c.wire(location, location.AnchorPath()) then c.loadRouting only where the runner needs it). Read internal/loomcli/arm.go armAt first, since the refusals sit inside it and the fix must keep the seed-less default recipe. Add one row to TestBrokerRunCmd_RecordsAResultForEveryEnd or the integration test that starts an ungated spec in a pair seeded with a non-loom recipe and expects the run to reach the tenter check and not the recipe refusal. Unverified: which shed recipes a task pair is seeded with in practice, which decides how often this refusal is reachable."
  - id: F3
    severity: MEDIUM
    class: decision
    location: internal/shuttleengine/promptengine_enforcement_test.go#promptEngineViolations
    origin: handler
    summary: "The diff widens two guards that exist at the review base, the prompt-engine rule (handWrittenForwarder) and the launch-spec parity scan (skippedPlaces gains internal/loomcli/brokerrun.go), in commit 912fed772 with no Loosened-Check trailer on any commit of the range; only the removeStrandAllowlist widening carries one."
    fix: "Leave both exemptions in place and defer this finding to the run's parent. The parent's Added after Discussion entry on guards exempting the broker's spec forwarder by file asks for both edits and gives the cause (the file copies a caller's spec and produces none), but it gives no measured cause and no commit carries a trailer. The parent decides between accepting that record as the cause and having a later commit of the range carry a Loosened-Check trailer naming internal/shuttleengine/promptengine_enforcement_test.go and internal/shuttleparity/producers_test.go. The other widened site is internal/shuttleparity/producers_test.go#skippedPlaces."
  - id: F4
    severity: LOW
    class: design
    location: internal/strandbroker/handlerfacts.go#brokeredRuns
    origin: lens:code-correctness
    summary: "One unreadable result.json in any run directory of the hub makes brokeredRuns return an error, which aborts facts() and so fails every broker verb for every caller until the file is removed by hand; run directories are also never pruned, so each request rescans every run ever started."
    fix: "In internal/strandbroker/handlerfacts.go brokeredRuns, treat a ReadRunResult error like the unreadable-request case: log it at Warn through logger and continue with that run left out of the list, instead of returning the error. Pruning of old run directories is left to the run's parent and is not part of this fix."
  - id: F5
    severity: LOW
    class: design
    location: internal/strandbroker/handlereffects.go#spawnRunner
    origin: lens:code-correctness
    summary: "spawnRunner reads the shuttle run root after the runner has started and registered, so a failure there returns an error to the caller while the run is live, and a retry then starts a duplicate."
    fix: "In internal/strandbroker/handlereffects.go spawnRunner call h.shuttleRunRoot(action.Worktree) before cmd.Start and keep its result for the Answer, so every step that can fail without side effects runs ahead of the spawn."
  - id: F6
    severity: LOW
    class: design
    location: internal/strandbroker/handler.go#runDirOf
    origin: lens:code-correctness
    summary: "A runDirOf error for one strand, a worktree that does not resolve or a FindRun failure other than ErrNoRunRecord, aborts the whole list, so one broken strand fails the verb for every strand in scope."
    fix: "In internal/strandbroker/handler.go list, log a runDirOf error at Warn naming the strand and leave that strand's RunDir empty, then continue with the next strand."
  - id: F7
    severity: LOW
    class: scope
    location: internal/strandbroker/decidestart.go#checkSpecRequest
    origin: lens:code-scope
    summary: "D5 limits Display to the target worktree's session, but checkSpecRequest never checks Spec.DisplayAnchor, so any string reaches render.Display in shuttleSpecOf; the target's own engine keeps the strand in its session, yet an invalid anchor is not refused at the boundary."
    fix: "In internal/strandbroker/decidestart.go checkSpecRequest refuse a non-empty DisplayAnchor that is not one of own-window, overview or hidden, with RuleSpecField and a way forward naming the three. These are the values of render.Anchor in internal/reedengine/render/types.go. Add the refusal as one row of TestDecide. Unverified: whether reed already rejects an unknown anchor later in the launch."
  - id: F8
    severity: LOW
    class: decision
    location: pattern/PATTERN-lym-files.md#Machine-wide state
    origin: lens:code-affected-set
    summary: "Commits 80e9816a and 628974f1 carry Pattern-Departure trailers naming PATTERN-lym-files, whose text at the review base already places the broker run directory and the identity directory under the per-user state directory, so the entry does not forbid the change the trailers explain."
    fix: "Leave the trailers in place and defer this finding to the run's parent. The decision record's Constraints asked for the trailer on the text it then read, and a trailer on a commit that is already in the range cannot be removed without a rewrite that the run refuses. The parent decides between accepting the trailers as harmless and noting that pattern-lym-files-confined-state had landed before this change."
  - id: F9
    severity: LOW
    class: consistency
    location: internal/strandbroker/doc.go#strandbroker
    origin: lens:code-affected-set
    summary: "The package doc and the docs/overview.md line say strandbroker does no I/O beyond its run directory, but handler.go, handlerfacts.go and handlereffects.go in the same package read reed, fabric and shuttle config and spawn and register processes."
    fix: "In internal/strandbroker/doc.go reword the opening paragraph so the no-I/O claim covers the rules (Decide and Place) alone and the Handler is named as the shell that does the I/O. Make the same change to the internal/strandbroker line of docs/overview.md."
  - id: F10
    severity: LOW
    class: consistency
    location: internal/webstercli/run.go#RunAndSync
    origin: lens:code-affected-set
    summary: "RunAndSync repeats the run, sync and error-composition body of the run verb's RunE, so the busy skip, the run outcome or run ERROR label and the two failure messages exist twice and can drift apart."
    fix: "In internal/webstercli/run.go make the run verb's RunE call RunAndSync, or move the shared body into one helper both call, keeping the verb's output and exit behaviour unchanged. Read runCmd's RunE first, since its result printing and exit handling stay in the verb."
---

### [MEDIUM] The runner never records a gate verdict

**Location:** internal/loomcli/brokerrun.go#runBrokered
**Issue:** D5 and card 8 have the runner record the outcome, the gate verdict where the kind judges one, and the kind's answer. Every kind returns `Outcome`, `Answer` and `ShuttleRunDir` only, and `GateVerdict` has no writer. The one test that touches the field, `TestRunFiles`, writes a value into a result and reads it back.

### [MEDIUM] Plain start and relaunch go through the loom recipe check

**Location:** internal/loomcli/brokerrun.go#requireTentedRelaunch
**Issue:** The ungated start, the replay and the account relaunch arm the loom CLI with the `start` verb only to obtain a runner and a reed engine. `arm` sets `loomPath`, so `refuseUnservedRecipe` refuses a worktree whose seed names a non-loom recipe. The refusal's way forward names the `lym shed` verbs and fits none of these kinds. No test reaches this path.

### [MEDIUM] Two guard widenings carry no Loosened-Check trailer

**Location:** internal/shuttleengine/promptengine_enforcement_test.go#promptEngineViolations
**Issue:** The prompt-engine rule now lets `internal/loomcli/brokerrun.go` set `HandWrittenPrompt`, and the launch-spec parity scan skips that file. Both guards exist at the review base, and commit 912fed772 carries no trailer. The parent's amendment asks for both edits and gives a cause, which is why the finding is a decision for the parent.

### [LOW] An unreadable result file fails every broker verb

**Location:** internal/strandbroker/handlerfacts.go#brokeredRuns
**Issue:** `brokeredRuns` returns the `ReadRunResult` error, and `facts()` returns it to every verb. An unreadable request file is skipped, so the two cases disagree. Run directories are not pruned, so the scan grows with every run.

### [LOW] A failure after the runner starts reports a live run as failed

**Location:** internal/strandbroker/handlereffects.go#spawnRunner
**Issue:** `shuttleRunRoot` runs after `cmd.Start` and `runproc.Register`. Its failure returns an error for a run that is live, and a retry starts a second runner.

### [LOW] One broken strand fails the whole list

**Location:** internal/strandbroker/handler.go#runDirOf
**Issue:** `list` returns the first `runDirOf` error, so a worktree that does not resolve, or a run search that fails for one strand, fails the verb for every strand in scope.

### [LOW] DisplayAnchor is not checked at the boundary

**Location:** internal/strandbroker/decidestart.go#checkSpecRequest
**Issue:** The decision record limits `Display` to the target worktree's session. The target's own engine keeps the strand there, but `DisplayAnchor` is copied into `render.Display` unchecked, and `render.Anchor` keeps any string as written.

### [LOW] The Pattern-Departure trailers name an entry that does not forbid the change

**Location:** pattern/PATTERN-lym-files.md#Machine-wide state
**Issue:** The entry at the review base already names the broker run directory and the identity directory as state under the per-user directory. The two trailers in the range explain a difference the entry does not forbid.

### [LOW] The package doc claims more purity than the package has

**Location:** internal/strandbroker/doc.go#strandbroker
**Issue:** The opening of the package doc and the overview line say no I/O beyond the run directory. The handler files of the same package do I/O and spawn processes, and the doc's own Handler section says so.

### [LOW] RunAndSync repeats the run verb's body

**Location:** internal/webstercli/run.go#RunAndSync
**Issue:** The run, sync and error-composition logic exists in the verb's `RunE` and again in `RunAndSync`, so their messages and the busy skip can drift.

## Rejected

- Lens code-scope finding on the refused `driver` role in `checkSpecRequest`: a tightening that follows D4's reason, since only the gated loom-driver start may mint the driver strand, and it breaks no request the record admits.
- Lens code-scope finding on the extra callers of `restoreRecordBindingsLocked` and the own-window keep in `planReconcile`: card 1 names `AddStrandUnless`, `reclaimDeadNameLocked` and Resume as guarded paths, so the cards license them.
- Lens code-scope finding that webstercli exports `RunAndSync` and not its run deps: card 5 names `RunAndSync` as the export, so the diff builds the card.
- Lens code-correctness NIT that `facts()` runs before the platform check, so a non-Linux daemon answers a plain error and not `RulePlatform`: no behaviour on the supported platform depends on it.
- Lens code-correctness note on a gated run joined only while its runner is live with no result: a narrow race the lens accepted, and the failure is a second run, not lost data.
