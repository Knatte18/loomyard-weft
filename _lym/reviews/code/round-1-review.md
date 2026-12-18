---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/beamcli/lymchild.go:33
    summary: runLymVerb waits on its lym child but logs only the spawn, never the child's end, which PATTERN-child-processes requires wherever a starter waits
    fix: "In internal/beamcli/lymchild.go runLymVerb, right after `runErr := command.Run()`, log the child's end through internal/logger at Info, naming the verb, the dir, the exit code (`command.ProcessState.ExitCode()` when ProcessState is non-nil, else -1) and runErr, for example `logger.Info(\"beamcli: a lym child ended\", \"dir\", worktree.AnchorPath(), \"verb\", verb, \"exit\", code, \"error\", runErr)`. Keep the spawn log as it is."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/triageagent/record.go:85
    summary: Write decodes the file it replaces, so an older build's kept agent beside an undecodable triage record is never carried over and holds every module triage line forever
    fix: "In internal/triageagent/record.go, make Write call `state.WriteJSON(path, lockPath(path), record)` in place of `state.UpdateJSON(...)`. state.WriteJSON (internal/state/state.go:30) writes under the same lock without decoding the current file, and EncodeOver drops a replaced file that does not parse. Add a row to the `AnOlderBuildsRecords` table in internal/dobbyengine/triageagent_test.go with `record: \"{\\\"strand\\\":\"` and a kept agent, asserting the kept agent is concluded with one settle line and no record or state entry is left. That the new row fails against the current Write is unverified."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triage.go:345
    summary: a sweep line whose start the verb refuses for a lasting reason, such as a prime at halts holding full notes, runs the verb as a child on every tick indefinitely, since only no-note and left-out notes are marked swept
    fix: "In sweepStep, when startTriageAgent returns an error and started.Refusal is not triageagent.RefusalAgentLive, record every slug of the line as swept at now (set `swept = slugs` before the UpdateState call that runs markSwept), so the sweep lists those notes again only after beam.triage_wait_h. Keep the stepFailed log for every refusal but agent-live and no-note. Update the sweepStep doc comment to say so."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/beamcli/lymchild.go:22
    summary: runLymVerb has no time bound, and readReleaseOffers calls it with context.Background(), so a hung lym child stalls the autonomy module's tick and the dobby's triage step for good
    fix: "In internal/beamcli/lymchild.go, add a named constant for the child's time bound (for example `lymChildTimeout = 2 * time.Minute`) and have runLymVerb derive `ctx, cancel := context.WithTimeout(ctx, lymChildTimeout)` with `defer cancel()` before exec.CommandContext, so both callers, dobbyTriageAgentDeps.Start and readReleaseOffers, are bounded. The chosen bound's value is unverified against the verbs' measured run time."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/triageagent/agent_test.go#TestStart
    summary: "the review base's dobbyengine subtest AStateWriteThatFailsAfterTheStartStopsTheAgentAndPostsTheLine is removed and no test now checks that a start whose record write fails after the launch stops the strand again, with no Loosened-Check trailer"
    fix: "Add to TestStart in internal/triageagent/agent_test.go a subtest whose shuttle fake, inside StartNamed, replaces request.RecordPath with a directory (os.Mkdir on the path, as the removed test did to the state record), then calls triageagent.Start and asserts it returns an error, that shuttle.stopped equals [\"strand-1\"] and that no record reads. Give shuttleFake an optional afterStart hook for it. Unverified: that the atomic write in state.UpdateJSON fails over a directory at the path, which makes Start stop the strand."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/boardcli/triagestart.go:288
    summary: triageWorktree refuses a worktree that is neither the prime nor a beam, a refusal D8's bound does not list; the change description names it as the writer's own design decision
    fix: "Leave the code in place and defer to the run's parent, who chooses: accept the extra refusal, since no dobby concludes an agent outside the prime or a beam, or drop it and let the verb start an agent there."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triage.go:583
    summary: when the start verb refuses, the posted line keeps the module's ask to bundle the notes into tasks and also quotes the refusal, whose way forward may be to put the notes to the operator, so the orch gets two contradictory instructions
    fix: "In postTriage's refusal branch, before appending `; the triage agent did not start: ...`, rebuild the line as `triageLine(false, atLevel, levelFresh, levelDue, now)`, the orch's line with no module ask, and append the refusal to that."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/triagestart.go:185
    summary: a payload listing one slug twice takes the note twice, so the record's listing holds it twice and its second item waits on the task made from itself
    fix: "In triageStart, refuse a payload whose notes repeat a slug, before the board read, with the way forward to list each note once, for example `the payload lists the note %q twice; way forward: list each note once`."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-template-triage-agent.md:6
    summary: "the stencil's header comment still says it is filled through internal/dobbyengine's TriageAgentPrompt, which the diff moved to internal/triageagent's Prompt"
    fix: "In contracts/stencils/beam/beam-template-triage-agent.md line 6, replace `(internal/dobbyengine's TriageAgentPrompt)` with `(internal/triageagent's Prompt)`."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/autonomyengine/relay.go:63
    summary: the Offered and Pending doc comments still describe each value as the fingerprint of the offer's entries, mailed again once any entry changes, while the diff makes it the revised key
    fix: "In internal/autonomyengine/relay.go, reword the Offered comment to: Offered maps the slug of each draft offer the orch was mailed to the revised key of its entries then, so an offer goes out again only once one of its entries is revised. Reword the Pending comment to: Pending maps the slug of each draft offer that waits to be mailed to its revised key and the start of its wait."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "the Merge danger blast radius names triage alone, but the diff also changes the autonomy module's draft offers and the format of their relay record"
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the `**Blast radius:**` line to `**Blast radius:** dobby`, since the triage step and the offer step both run in the dobby."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: the change description says that any refusal but agent-live and no-note posts the line to the orch with the refusal quoted, but sweepStep only logs such a refusal and posts nothing
    fix: "In _lym/landing/summary.md under `## The dobby`, reword the bullet `Any other refusal posts the line to the orch with the refusal quoted.` to say that the triage step posts the line to the orch with the refusal quoted, while the sweep step logs the refusal (and, once F3 is fixed, records the line's notes as swept)."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: internal/triageagent/agent_test.go:102
    summary: "the subtest ASecondStartIsRefusedWhileTheRecordStands covers the same behaviour, no second launch while a record stands, as TestTriageStart's AStartWhileTheRecordStandsIsRefused in internal/boardcli, which reaches it through triageagent.Start"
    fix: "Delete the ASecondStartIsRefusedWhileTheRecordStands subtest from internal/triageagent/agent_test.go. internal/boardcli/triagestart_integration_test.go's AStartWhileTheRecordStandsIsRefused keeps the refusal and the single start."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/triage.go:427
    summary: two doc comments, at triage.go:427 and :640, still name triageReleases, which the diff renamed TriageReleases
    fix: "In internal/dobbyengine/triage.go, replace `triageReleases` with `TriageReleases` in the comments at lines 427 and 640."
  - id: F15
    severity: NIT
    class: consistency
    origin: handler
    location: internal/boardcli/triagestart.go:204
    summary: the no-note refusal's way forward says an orch puts the notes to the operator, but not that it does so through the channel for the notes' level, as D8 words it
    fix: "In triageStart's no-note refusal message, change `and an orch puts them to the operator` to `and an orch puts them to the operator through the channel the notes' level gives`."
---

### [BLOCKING] The lym child's end is never logged

**Location:** internal/beamcli/lymchild.go:33

**Issue:** `runLymVerb` resolves the binary through `selfexec.LymBinary`, logs the spawn and waits on `command.Run()`, but it logs nothing when the child ends.
`PATTERN-child-processes` (Spawn observability) requires a starter to log the spawn "and logs its teardown wherever it waits for one".
Both new child paths go through this helper: the dobby's triage start and the autonomy module's release-offers read.
It is a violation of a listed constraint, so it blocks.

### [MEDIUM] Write cannot replace an undecodable triage record

**Location:** internal/triageagent/record.go:85

**Issue:** `Write` goes through `state.UpdateJSON`, which reads the current file and returns `ErrDecode` before its mutate runs (internal/state/state.go:177-180).
`standingTriageAgent` calls `Write` to carry an older build's state entry onto the record.
When the bare record beside that entry does not decode, the carry-over fails on every tick and the failure is logged once per episode.
Meanwhile `triageAgentStands` answers true on `ErrDecode`, so no triage line starts again.
`Write`'s own doc comment promises to write "in place of whatever stands there".

### [MEDIUM] A lasting refusal makes the sweep run the verb on every tick

**Location:** internal/dobbyengine/triage.go:345

**Issue:** `sweepStep` records notes as swept only for a no-note refusal and for left-out notes.
Some refusals do not clear: the worktree-level refusal, as for a prime at `halts` whose candidates sit at `full`, or a model that does not resolve.
On such a refusal the step logs once per episode and returns, so the same candidates come back on the next tick.
Each tick then starts a fresh `lym board triage start` child that reads the whole board.
The old in-process start had no worktree-level refusal, so this loop is new.

### [MEDIUM] The lym child has no time bound

**Location:** internal/beamcli/lymchild.go:22

**Issue:** `runLymVerb` uses `exec.CommandContext` with the caller's context and adds no deadline.
`readReleaseOffers` (internal/beamcli/dobbyautonomy.go:142) passes `context.Background()`.
The triage start passes the tick's context, which ends only at shutdown.
Both reads used to run in process; now a child that hangs, for example on a board lock, stalls the module's offer step or the dobby's triage step with no way out.

### [MEDIUM] The stop on a failed record write after a launch lost its test

**Location:** internal/triageagent/agent_test.go#TestStart

**Issue:** At the review base, `AStateWriteThatFailsAfterTheStartStopsTheAgentAndPostsTheLine` in internal/dobbyengine/triageagent_test.go asserted that a start whose recording failed after the launch stopped the strand.
The diff removes it, and no commit carries a `Loosened-Check:` trailer.
The behaviour still exists: `triageagent.Start` stops the strand when the record write fails after `StartNamed`.
No test in the diff reaches that branch: `TestStart`, `TestTriageStart` and the dobby's `AStartRefusal` table cover only a launch failure and refusals.

### [LOW] An unlisted refusal for a worktree that is neither prime nor beam

**Location:** internal/boardcli/triagestart.go:288

**Issue:** D8's bound lists these refusals: an unconcluded record, a machine other than the owner, a run agent's session, a worktree level that does not run the module, and no note left.
`triageWorktree` adds a refusal for a worktree that is neither the prime nor a beam.
The change description gives the reason, that no dobby there concludes the agent, but no decision licenses the refusal, so the call is the parent's.

### [LOW] The refused line carries two contradictory asks

**Location:** internal/dobbyengine/triage.go:583

**Issue:** The line was built with `triageLine(group.module, ...)`, which asks for the notes to be bundled into darn tasks.
On a refusal it is posted with the refusal appended.
When the refusal is the worktree-level one, its way forward is to put the notes to the operator, which contradicts the bundling ask in the same line.

### [LOW] Duplicate slugs pass the payload check

**Location:** internal/boardcli/triagestart.go:185

**Issue:** The note loop takes each payload note it finds on the board, with no check for repeats.
A slug listed twice lands twice in the record's `Listing` and the prompt.
`releaseWaits` then words the second copy as waiting on the task made from itself.

### [LOW] The stencil header names the removed prompt function

**Location:** contracts/stencils/beam/beam-template-triage-agent.md:6

**Issue:** The header comment says the stencil is filled through "internal/dobbyengine's TriageAgentPrompt", which the diff removed in favour of `triageagent.Prompt`.

### [LOW] The relay record's comments still describe a fingerprint

**Location:** internal/autonomyengine/relay.go:63

**Issue:** `Offered` and `Pending` are documented as holding the fingerprint of an offer's entries, re-offered once any entry changes.
The diff stores the revised key (`revisedKey`) and re-offers only once an entry's `revised` changes.

### [LOW] The blast radius names too little

**Location:** _lym/landing/summary.md

**Issue:** `**Blast radius:** triage` leaves out the autonomy module's draft offers.
The diff rewrites how those offers are planned and what their relay record stores.

### [LOW] The description overstates how the sweep handles a refusal

**Location:** _lym/landing/summary.md

**Issue:** The bullet list under "How the dobby acts on the verb's result" covers both the triage and the sweep steps.
It says any other refusal posts the line to the orch with the refusal quoted.
`sweepStep` posts nothing on a refusal; it only logs one.

### [LOW] A redundant refusal subtest

**Location:** internal/triageagent/agent_test.go:102

**Issue:** `ASecondStartIsRefusedWhileTheRecordStands` pins the same behaviour as `AStartWhileTheRecordStandsIsRefused` in internal/boardcli/triagestart_integration_test.go: a start is refused while a record stands, and no second launch happens.
The boardcli test reaches that behaviour through `triageagent.Start`, and it also pins the refusal kinds.
The test-economy rule admits one test per behaviour.

### [NIT] Comments still name triageReleases

**Location:** internal/dobbyengine/triage.go:427

**Issue:** The comments at lines 427 and 640 name `triageReleases`, which is now `TriageReleases`, so a search for the new name misses them.

### [NIT] The no-note way forward omits the channel

**Location:** internal/boardcli/triagestart.go:204

**Issue:** D8 says that, when no note is left, an orch puts the notes to the operator through the channel D6 names for the notes' level.
The message says only that an orch puts them to the operator.

## Rejected

- code-scope F2: no change builds the Added entry on operator-only steps. Rejected: this part's Goal delivers D8's triage and release bullets alone. The record is shared by the discussion's parts, as the F13 entry about D2's arbiter clause shows, and the operator-step entry is about tenter approvals and run holds, which no goal point of this part names.
- code-correctness F5: the child inherits a run agent's strand name. Rejected: the only caller of `dobbyengine.EnsureLive` is internal/orchcli/start.go:400, so a dobby inherits an orch's or the operator's environment, never a run agent's. At worst the record names that orch as its starter, which is accurate.
- Acceptance criterion asks for a tier1 dobbyengine test, and the test runs at tier0. Not raised: PATTERN-test-speed requires the lowest tier that fits, the constraint wins over the record, and the test starts no process.
