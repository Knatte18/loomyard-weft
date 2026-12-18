---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/module.go#moduleTick
    summary: The module's intake timer runs lym board intake start over an unconcluded intake record whose strand ended, and the verb replaces it, so the concluded agent's line is lost.
    fix: "In moduleTick in internal/dobbyengine/module.go, before setting in.IntakeInterval, read the intake record with `_, found, err := intakeagent.ReadRecord(d.geom.IntakeRecord)` (dobbyengine already imports internal/intakeagent in intake.go), and leave in.IntakeInterval zero when found is true or err is non-nil, joining err into the error stepFailed logs. This restores the guard the removed listIntake had (no listing while any intake record stands), so a record the dobby has not yet concluded, as after a failed hand or post, is never replaced by intakeagent.Start's replace-an-ended-record path (internal/intakeagent/agent.go:66-90). Add a row to TestModuleTick in internal/dobbyengine/intake_test.go: a probe tick of the prime that schedules while a record stands (h.startAgent(intakeStart)) gives the module tick IntakeInterval zero. Unverified: that the new row fails with the guard removed."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/beamcli/dobbyautonomy.go#dobbyAutonomyModule
    summary: While the module runs, triage, sweep and triage-conclusion lines are mailed to the nearest live orch up the beam chain, which no goal point asks for, while docs/overview.md:1168 and internal/beamcli/doc.go:39 still say a triage line never walks up to an ancestor orch.
    fix: "The parent picks one. (a) Keep the triage lines with the worktree's own orch: add a Deps field to internal/autonomyengine (such as `LineOrch func() (string, bool)`), use it in mailOutcome for the triage, sweep and triage-conclusion kinds, and wire it in dobbyAutonomyModule to ownLiveOrchStrand(worktree), which already has that signature (internal/beamcli/dobbyrelay.go). (b) Accept the nearest-orch routing: rewrite docs/overview.md:1168 and internal/beamcli/doc.go:39-40 to say that while the autonomy module runs a triage line goes to the nearest live orch up the beam chain, and only the run relay's post fails while the dobby's own orch is not live."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/autonomyengine/handover.go#handTriage
    summary: On a worktree-level refusal the module mails the line with the operator verdict, but the quoted line still asks the orch to bundle the notes into tasks and release them, and no test pins this path any more, since the dobby test's proposal assertion was replaced by a release-ask assertion with no Loosened-Check trailer.
    fix: "Add a field to autonomyengine.Line, such as `OperatorText string`, the line worded for the operator. In postTriage in internal/dobbyengine/triage.go, set it on the handed triage line to triageLine(false, atLevel, levelFresh, levelDue, now). In handTriage, when started.Refusal == refusalWorktreeLevel and line.OperatorText is not empty, use line.OperatorText in place of line.Text before appending the refusal. Add a triage reply to the flow test in internal/autonomyengine/handover_test.go with refusal worktree-level, and assert that its mail's header reads `kind: triage; verdict: operator` and that the quote holds the proposal wording. In TestTriageAgent's OfTheWorktreesOwnLevelMailsTheLineWithTheRefusal row (internal/dobbyengine/triageagent_test.go), assert that the handed line carries the proposal wording in OperatorText. Unverified: that either test fails once the rewording is removed."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-intake.md:23
    summary: The intake role text still says the dobby's [dobby intake] line is the one report, including when a listing finds only waiting issues, but at full that listing is now the autonomy module's [autonomy] mail and the conclusion arrives as module mail too.
    fix: "Rewrite contracts/orchrole/role-intake.md:23-24 to say the intake report reaches you as the dobby's `[dobby intake]` line through the run relay, or at full as the autonomy module's `[autonomy]` mail: once the agent is concluded, and, from the module's intake timer, when a listing finds only issues that wait for the operator's vetting."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/doc.go:41
    summary: The beamcli package doc still says the triage seams start the triage agent and run lym board triage start as a child, but the diff removed TriageAgentDeps.Start and the autonomy module now starts the agent.
    fix: "Rewrite internal/beamcli/doc.go:41-42 to say the triage seams conclude the triage agent, which the autonomy module starts with `lym board triage start` run as a child in the dobby's worktree under `<shortname>:AUTONOMY`."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/intake.go#runIntake
    summary: When the intake verb lists trusted issues but fails to start the agent, runIntake returns at !listing.OK, so the untrusted issues waiting for vetting are never named to the orch while the start keeps failing; the removed listIntake still posted them.
    fix: "site not found — the verb's error envelope (outputError in internal/boardcli/intakestart.go) carries no waiting list, so runIntake cannot name the waiting issues from it. Have intakeStart print the waiting and left_out lists with its refusal when the agent's start fails after the listing, and in runIntake, on !listing.OK with a non-empty listing.Waiting, mail the waiting line as the no-agent path does before returning the error. Unverified: that output.Error-style envelopes in boardcli can carry extra fields; read internal/output before choosing the envelope."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/tidy.go#handTidy
    summary: Once a tidy line is mailed the module deletes the report's memory, so a report the dobby hands again after failing to clear State.Tidy is re-checked from scratch and mailed as if every removed note were skipped as no open note.
    fix: "In handTidy, keep the report's memory after a successful mail, marked mailed (add a `Mailed bool` to tidyMemory), and answer OutcomeMailed at once without a second mail when the memory reads mailed. Drop such entries on a later Tick once their report path no longer exists on disk, or after the forward-file retention, so the cache does not grow."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-template-intake.md:1
    summary: The intake prompt's header comment still says the cold session is started by lym board intake start or the dobby, but the dobby no longer starts the intake agent.
    fix: "In the header comment of contracts/stencils/beam/beam-template-intake.md, replace `` `lym board intake start` or the dobby starts `` with `` `lym board intake start` starts, run by the orch or the autonomy module's intake timer, ``."
---

### [MEDIUM] The intake timer can replace an unconcluded intake record

**Location:** internal/dobbyengine/module.go#moduleTick

**Issue:** The removed `listIntake` listed nothing while any intake record stood. `runIntake` has no such guard, and `intakeagent.Start` replaces a record whose strand has ended (internal/intakeagent/agent.go:66-90). When the dobby's conclusion fails across an interval, as with no orch recorded or a hand not sent, the next timed listing overwrites the record and the concluded agent's line, its filed notes, closed, failed and waiting issues, is never sent. The dobby concludes before it ticks the module, so the window is a conclusion that keeps failing, not a race. The module cannot read the intake record itself, since its import set admits no intakeagent, so the guard belongs on the dobby's side of the tick.

### [MEDIUM] Triage lines walk up to an ancestor orch while the module runs

**Location:** internal/beamcli/dobbyautonomy.go#dobbyAutonomyModule

**Issue:** The module's `Orch` seam is `nearestLiveOrch`, and `mailOutcome` uses it for every handed line. The run relay's triage post goes to the worktree's own orch alone (`ownLiveOrchStrand`) and fails while it is not live, keeping the notes fresh. The change description names the new routing as behaviour to know about, but no goal point asks for it, and docs/overview.md:1168 and internal/beamcli/doc.go:39 still state the old rule. Whether a beam's notes may reach the root orch while the beam's own orch is down is a call for the parent.

### [MEDIUM] A worktree-level refusal puts a bundle-and-release line to the operator

**Location:** internal/autonomyengine/handover.go#handTriage

**Issue:** The removed dobby code rebuilt the line as a proposal line on this refusal, because the refusal's way forward is the operator. The module cannot rebuild the text, so it quotes the line the dobby built with `triageLine(module=true)`, which asks the orch to bundle the notes into darn tasks and release them, under an instruction to put the item to the operator. The dobby test's case was rewritten to assert the release ask, and neither it nor the module's flow test checks the operator verdict on this refusal.

### [MEDIUM] The intake role text names only the dobby's line

**Location:** contracts/orchrole/role-intake.md:23

**Issue:** At `full`, the waiting-only listing is the module's `[autonomy]` mail ("the intake timer started no agent; …"), and the conclusion reaches the orch as module mail. The role text still promises one `[dobby intake]` line for both. D11 asks the role files to name the module's mail beside the run relay's.

### [LOW] The beamcli package doc still has the dobby start the triage agent

**Location:** internal/beamcli/doc.go:41

**Issue:** `TriageAgentDeps.Start` is gone, and `dobbyTriageAgentDeps` wires only the shuttle. Lines 41-42 still say the triage seams start the agent and run the verb.

### [LOW] Waiting issues go unnamed while the intake agent's start fails

**Location:** internal/autonomyengine/intake.go#runIntake

**Issue:** The verb answers an error envelope when the agent fails to start after a listing that held trusted issues, and that envelope carries no waiting list. The removed `listIntake` posted the waiting line on a failed start as well. The orch now hears of untrusted issues only once a start succeeds or the trusted issues go.

### [LOW] A tidy report handed again is mailed with a misleading skip list

**Location:** internal/autonomyengine/tidy.go#handTidy

**Issue:** The memory goes once the mail is out, which D8 asks for. The dobby clears `State.Tidy` only after the hand returns. When that write fails, the next tick hands the same report: every note already removed reads as "it is no open note", and the orch gets a second mail saying the module removed nothing.

### [LOW] The intake prompt's header still names the dobby as a starter

**Location:** contracts/stencils/beam/beam-template-intake.md:1

**Issue:** `startIntake` was removed from internal/dobbyengine/intake.go. The header comment still names the dobby as one of the agent's starters.

## Rejected

- Affected-set finding 5, `KindIntakeStart` and `intakeagent.StarterDobby` left with no writer: both are values an older build wrote into the event record and the intake record, and `internal/hubevents/importance.go:22` still classifies the kind for those stored events, so keeping them declared is correct.
- Glossary core lacking `halts`, `full autonomy`, `settlement table` and `answerer` lines: the core holds one-clause lines only for terms in everyday use, and its `autonomy` line already folds in both levels, so D12's matching lines are those it carries.
- A triage line dropped because the start left out every note now keeps its notes fresh where it used to mark them listed: D7 asks for exactly that.
- `checkModuleWrite` admitting the removal of a done entry: the run relay's guard admits the same, since a write prunes done entries, and the module's verbs remove only notes.
