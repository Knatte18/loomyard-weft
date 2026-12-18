---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: PATTERN.md:5
    summary: "Commit 8e72ea30e cuts binding clauses from four PATTERN entries the task does not declare (PATTERN-code-conventions, PATTERN-fabric-core, PATTERN-run-fsm, PATTERN-hub-events), in PATTERN.md and in each background's opening rule line, to get under the overview's headroom line"
    fix: "Leave the code as it stands and defer to the run's parent, who chooses one of two. (a) Accept the four shortened entry texts. Each dropped clause still stands in its background body: 'pusher' in pattern/PATTERN-run-fsm.md, 'vocabulary' in pattern/PATTERN-fabric-core.md, 'records namespace'/'refs/lym' in pattern/PATTERN-code-conventions.md, 'event_retention_days'/'choke point' in pattern/PATTERN-hub-events.md. (b) Restore the four clauses word for word in PATTERN.md (lines 5, 18, 27, 36 of the diff piece) and in the opening rule line of each of the four background files, then find the bytes the headroom check (HeadroomBytes in internal/pattern/check.go) needs another way that changes no entry's meaning. The declared texts of PATTERN-autonomy-module and PATTERN-run-relay must stay as declared. Unverified: that wording-only cuts without loss of meaning exist that reach the line, since the branch grew PATTERN.md by only 23 bytes over the base after the cut."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/takeover.go#takeOver
    summary: "With no old .lym/autonomy/relay.json the takeover returns before it sets ReadTakenOver, so the AUTONOMY mailbox is never read; D5 asks for it to be read once at the takeover even when the taken-over record holds no entry"
    fix: "In internal/relayengine, add a field to relayRecord (relay.go) such as TookOver bool with JSON key took_over,omitempty, set once by the takeover. At the top of takeOver, after the empty-Dir check and the removal of the old tick record, read the relay's own record and return nil when TookOver is set. When the old relay record is not found, run updateRecord setting own.ReadTakenOver = true and own.TookOver = true, then return. On the found path, set own.TookOver = true in the same updateRecord that sets ReadTakenOver. That way readTakenOverMailbox reads the old mailbox exactly once at the first tick in every case, and a later tick does not set ReadTakenOver again. Add a row or assertion to TestRelay_TakesOverTheOldModulesRecordAndMailbox in internal/relayengine/relayer_test.go: with no old relay.json, a run post waiting in the old mailbox is forwarded as a [relay] run-post at the first tick."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/held.go#holdOperatorHalt
    summary: "On an operator-step halt whose run status does not read, or is not written yet, at the first notice, NoteOwed is set false and the halt is recorded as taken up, so no later notice or retryHeld ever files the user note"
    fix: "In internal/relayengine/held.go#holdOperatorHalt, set halt.NoteOwed = stamp.class == string(stopclass.ClassOperatorStep) && m.deps.Verb != nil, whether or not the step was read. In usernote.go#payNote, when halt.Step is empty, read the step again: halt.Step = m.operatorStep(halt.Slug, haltStamp{class: string(stopclass.ClassOperatorStep), halt: halt.Halt}). If it is still empty, return halt with NoteOwed left true and file nothing, so the next tick's retryHeld tries again. Both files are package relayengine, and haltStamp's fields are package-visible there. Add an assertion to TestRelay_HoldsAHaltOnlyTheOperatorSettles in internal/relayengine/held_test.go: a RunState that errors on the first notice and reads on the next tick still files one user note."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/beamcli/lymchild.go#runLymVerbAs
    summary: "D3 and D6 run the relay's and the module's lym children through selfexec.LymBinary and internal/runproc; the diff registers no child in internal/runproc and gives its own reason in the change description, with no ruling recorded"
    fix: "Defer to the run's parent, who chooses one of two. (a) Accept the change description's reasoning: the children are the dobby's own short waited children, not a run's processes, which PATTERN-child-processes' run-owner rule covers. (b) Register each child runLymVerbAs starts through internal/runproc, for example runproc.ChildRecord under the dobby's owner. Unverified: which owner record and role the dobby's waited children fit, since runproc's API was not read."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/dobbyengine/knockoff_test.go#TestKnockOffs_OperatorVerdictIsPosted
    summary: "The D3 acceptance criterion's tier1 dobbyengine flow test at full is missing. It takes a class operator-step; settle operator halt with the hold in place, checks that the knock-off and the user note name the way forward's commands whole, that the run reads held with the step as reason, that no nudge, piecer start or chase fires, and that a second relay tick files no second note. Only a tier0 knock-off row and a relay-level held_test cover parts of it."
    fix: "Add one tier1 flow test (tiergate.Require(t, 1)) in the external test package of internal/dobbyengine. It drives a dobby pass at full over a run halted with a class operator-step; settle operator halt whose child error carries a way forward naming lym tenter approve, with the run's pause-record hold already in place. Wire KnockOff.Orch through a relayengine.Relay whose Verb records lym board get/upsert, as held_test.go's boardNotes does. Assert the Slack knock-off line and the user note body both carry the whole way forward plus the note-close, lym tender resume and lym loom resume commands. Assert the run reads held with the step as its hold's reason, and that no nudge, piecer start or chase line goes out over it. Assert a second relay tick makes no second upsert. Unverified: that dobbyengine's existing pass harness (passHarness, noticeFake in knockoff_test.go) can host a relayengine.Relay without an import cycle in the external test package. If it cannot, place the test in internal/beamcli, whose wiring builds both."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/takeover.go#sendEscalatedHolds
    summary: "Escalated-round lines are posted before the record merge and the old record's removal, so a failed later post, updateRecord or os.Remove makes the next tick post the same lines to the orch again"
    fix: "In internal/relayengine/takeover.go, record each escalated key sent in the relay's own record before posting it, for example in a TakenOverEscalatedSent []string field on relayRecord, written through updateRecord right after its PostTagged succeeds. Skip a key already listed there on a retried takeover."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/takeover.go#sendEscalatedHolds
    summary: "With no orch strand recorded, one owed escalated halt fails the whole takeover each tick, so no taken-over forward, answerer or wait moves and replies to taken-over forwards go unhandled until an orch strand is recorded"
    fix: "In internal/relayengine/takeover.go#sendEscalatedHolds, when m.deps.Orch() reports no strand, keep that halt out of the lines sent and keep it owed in the relay's own record, for example as a heldHalt carried over with HoldOwed false and a flag the next tick retries. Return no error, so takeOver goes on to merge the forwards, answerers and waits and set ReadTakenOver."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/takeover.go#takeOver
    summary: "The module prunes every file in .lym/autonomy/forwards a week after its last write, including a taken-over question's forward file whose relay entry still stands, and the orch role reads a missing forward file as needing no action"
    fix: "In internal/relayengine/takeover.go#takeOver, before the updateRecord that merges record.Forwards, move each taken-over forward's file (relayEntry.Path under the old ForwardsDir) into m.deps.Paths.ForwardsDir and rewrite entry.Path to the moved path. The relay's own prune then governs it, and the module's pruneForwards never removes a file a standing entry names. A move that fails leaves the entry's path unchanged."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2714
    summary: "The answerer paragraph still says the module starts the answerer and replies signed as the module; it now follows the autonomy-module paragraph, so it reads as the autonomy module's, while the answerer is the run relay's and the reply is signed as the original's holder"
    fix: "In docs/overview.md, change 'The module starts one cold answerer' (line 2714) to 'The run relay starts one cold answerer'. Change 'The module relays an answer to the asker as a reply signed as the module.' (line 2723) to 'The relay relays an answer to the asker as a reply signed as the question's holder.'"
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/cli.go:93
    summary: "The long help of lym beam pr and lym beam describe still names the autonomy module's mail as the instruction that carries the landing step, which now reaches the orch through the run relay"
    fix: "In internal/beamcli/cli.go, change 'autonomy module's mail is the exception' (line 93) to 'run relay's or the autonomy module's mail is the exception'. Change 'orch runs it as the autonomy module's mail says' (line 259) to 'orch runs it as the run relay's or the autonomy module's mail says', matching contracts/orchrole/orch-role.md:330."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/cli_test.go:846
    summary: Test names and comments left naming the autonomy module where the code now uses the run relay
    fix: "Rename the subtest at internal/creelcli/cli_test.go:846 to 'post --parent from a run goes to its dobby's run relay, carries the orch as its fallback and holds the asker'. Change 'autonomy module' to 'run relay' in the doc comment at internal/beamcli/dobbydeps_integration_test.go:296, the comment at :409, and the comment at internal/orchcli/notifyhalt_integration_test.go:91."
  - id: F12
    severity: NIT
    class: consistency
    origin: handler
    location: internal/relayengine/relay.go:222
    summary: "Log messages in relayengine open 'relayengine:' with no space before the text, unlike the package's other log lines, and one still names the module"
    fix: "Insert a space after 'relayengine:' in the log messages at internal/relayengine/relay.go:222, 237, 304; answerer.go:376, 397, 462; prune.go:124; settled.go:24, 59; wait.go:59. In relay.go:222, change 'the module no longer holds' to 'the relay no longer holds'."
---

### [BLOCKING] Undeclared PATTERN entries cut to make headroom

**Location:** `PATTERN.md:5`, and lines 18, 27 and 36 of the diff piece, with the opening lines of `pattern/PATTERN-code-conventions.md`, `pattern/PATTERN-fabric-core.md`, `pattern/PATTERN-run-fsm.md` and `pattern/PATTERN-hub-events.md`.

**Issue:**
- Commit `8e72ea30e`, "fix: bring PATTERN.md back under its headroom line", drops clauses from four entries the directive does not declare:
  - "a branch lym owns in its records namespace is one named constant in fabric";
  - "seams speak fabric's vocabulary";
  - "a background pusher bringing every commit to origin in order";
  - "from each verb's choke point and dobby" and "lines merge by id on replay and drop past `report.event_retention_days`".
- The overview text is each entry's binding text, so the commit changes four of the repository's rules with no declaration, no `Pattern-Departure:` trailer and no licence from the answer key.
- The headroom check forced a cut somewhere, since the declared entries had to land word for word.
  Which rules give up text is the parent's choice, not the writer's.
- The clauses survive in the background bodies, so it is the overview's rule text that changes, not the deeper rule.

### [MEDIUM] The takeover skips the AUTONOMY mailbox when the old module left no relay record

**Location:** `internal/relayengine/takeover.go#takeOver`

**Issue:**
- `if !found { return nil }` runs before `own.ReadTakenOver = true`.
- `readTakenOverMailbox` then returns at once, since `ReadTakenOver` is unset and nothing is taken over.
- So a run post already waiting in the old mailbox of a worktree with no `relay.json` is never handled by the relay, against D5: "It reads the `AUTONOMY` mailbox once at the takeover, even when the taken-over record holds no entry".
- Creel's fallback sweep moves such a post to the orch in the end, so nothing is lost, but the post bypasses the answerer and the hold.

### [MEDIUM] An operator-step halt read before its status loses its user note

**Location:** `internal/relayengine/held.go#holdOperatorHalt`

**Issue:**
- `halt.NoteOwed = step != "" && m.deps.Verb != nil`, and `operatorStep` returns `""` when `RunState` errors or the status is not found.
- The halt key is then recorded, so every later notice returns early, and `retryHeld` pays only a `NoteOwed` note.
- So one transient read failure on the first notice means the operator never gets the user note D3 gives for the halt.

### [MEDIUM] The relay's and the module's lym children are not registered in runproc

**Location:** `internal/beamcli/lymchild.go#runLymVerbAs`

**Issue:**
- D3 says "The run relay runs both verbs as children through `selfexec.LymBinary` and `internal/runproc`", and D6 says the same of the module.
- `runLymVerbAs` uses `selfexec.LymBinary` and `exec.CommandContext`, and registers nothing.
- The change description explains the choice ("They are not registered in `internal/runproc`: they are the dobby's own short children, not a run's processes").
  That is the writer's own call against the answer key, and no ruling records it.

### [MEDIUM] The D3 dobby flow test at full is missing

**Location:** `internal/dobbyengine/knockoff_test.go#TestKnockOffs_OperatorVerdictIsPosted`

**Issue:**
- The acceptance criterion asks for one tier1 `internal/dobbyengine` flow test at `full` over a `class: operator-step; settle: operator` halt. It checks:
  - the knock-off and the user note naming the commands whole;
  - the run held with the step as its reason;
  - no nudge, piecer start or chase;
  - no second note on a second relay tick.
- What the diff has instead:
  - `TestKnockOffs_OperatorVerdictIsPosted` is tier0 and checks only the post's text.
  - `TestRelay_HoldsAHaltOnlyTheOperatorSettles` checks the note and its single filing in the relay alone.
- No test catches the hold, the note and the chain's silence together, which is the case this change exists to fix (the area-trial-sandboxes-round-3 stall).

### [LOW] A retried takeover re-sends escalated-round lines

**Location:** `internal/relayengine/takeover.go#sendEscalatedHolds`

**Issue:** Each line is posted before the merge and before the old record is removed.
A later failure in the same takeover leaves the old record in place, so the next tick posts the same lines again.

### [LOW] No orch strand stalls the whole takeover

**Location:** `internal/relayengine/takeover.go#sendEscalatedHolds`

**Issue:** One owed escalated halt with no orch strand recorded returns an error before `updateRecord`, so the forwards, answerers and waits are not taken over while it lasts.

### [LOW] The module prunes taken-over question forward files

**Location:** `internal/relayengine/takeover.go#takeOver`

**Issue:**
- The module's `pruneForwards` removes every file in `.lym/autonomy/forwards` a week after its last write.
- A taken-over question's `relayEntry.Path` points into that directory.
- The old module never pruned a standing question's forward file by age.

### [LOW] The overview's answerer paragraph still names the module

**Location:** `docs/overview.md:2714`

**Issue:** "The module starts one cold answerer…" and "a reply signed as the module" now follow the autonomy-module paragraph, and both are wrong for the run relay.

### [LOW] The beam pr and describe help still names the module's mail

**Location:** `internal/beamcli/cli.go:93`

**Issue:** Lines 93 and 259 name the autonomy module's mail as the source of the landing instruction, which the run relay now carries.

### [NIT] Stale test names and comments

**Location:** `internal/creelcli/cli_test.go:846`

**Issue:** The subtest name and three comments, in `dobbydeps_integration_test.go:296` and `:409` and `notifyhalt_integration_test.go:91`, still say "autonomy module" over code that now uses the relay.

### [NIT] Log prefixes lack a space

**Location:** `internal/relayengine/relay.go:222`

**Issue:** Ten log messages read `relayengine:a …`, and `relay.go:222` still says "the module no longer holds".

## Rejected

- No fork finding was rejected.
  - The scope lens's PATTERN-trim finding (MEDIUM, scope) and the affected-set lens's (BLOCKING, scope) are merged into F1.
    It is kept at BLOCKING as class `decision`, since the headroom check leaves the fixer no meaning-neutral cut it is known to reach.
  - The scope lens's takeover-mailbox finding is merged into F2.
- The handler checked these and raised nothing:
  - The D3 driver classing (`RefusalOperatorApproval`, `classOf`, `decideDrive`) stands at the base in `internal/shedengine/refusal.go`, `internal/sheddriver/driverules.go` and `internal/shuttleengine/tenter.go`, which this part takes as given.
  - The change description's claim that `agentname.Parse` refuses an upper-case role, so `IsRunAgentSession` never reads a RELAY name as a run agent's, holds: `ValidateRole` is lower-case only.
    The guard in `taskguard.go` is therefore its own check, as the description says.
  - The import pin and the level check hold: `TestModule_ImportsOnlyItsAllowlist` allows `stopclass` and no board, dobby, shuttle, creel-engine or tender package, and the module's only level test is `stopclass.RunsModule`.
