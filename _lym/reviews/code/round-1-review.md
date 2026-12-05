---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/piecer.go:531
    summary: A stop a piecer handed on is dropped after three failed sends, but piecerStep runs every scheduling tick, which it keeps fast through d.busy, so a few seconds of creel or orch outage lose the stop for good; a run notice's key is already kept and is never sent again.
    fix: "In internal/dobbyengine/piecer.go, make sendOwedLine count an attempt only on a probe tick, as deliverRunNotice's runNoticeMaxAttempts does: in piecerStep (or settlePiecer), skip the call to sendOwedLine for a piecer whose OwedLine is set while d.probeDue is false, so the piecerPostAttempts bound spans probe ticks. handOnPiecerStop's first send may stay on the hand-on tick, but when it fails it must not count unless d.probeDue holds. Update sendOwedLine's doc comment to say the attempts are counted on probe ticks."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/piecer_test.go#TestPiecer_ChaseOfAnUnsettledHalt
    summary: No test fails if a halt handed to the orch or an agent's open question goes to a piecer; TestSevereHalts_StallChase drives both chases at full but wires no PiecerDeps, so offerPiecer returns false before piecerTakesStall is asked, and the exclusion that keeps a piecer off a stop the arbiter could not settle is unpinned.
    fix: "Turn TestPiecer_ChaseOfAnUnsettledHalt in internal/dobbyengine/piecer_test.go into a table over the severe harness with wirePiecer(t, h, AutonomyFull). Keep the present unsettled-halt sequence as one row, and add two rows: a halt with settle: orch at Code-Review, and an open question from a running child with a live driver, built as TestSevereHalts_StallChase in internal/dobbyengine/severe_test.go builds them (its haltChase and asked setups). Each new row asserts that p.shuttle.started stays empty and that s.orch holds the chase line once the chase is due. Unverified: that the severe harness's halt setup produces a stall of kind halt, and that the new rows fail once piecerStallKinds gains stallKindHalt or stallKindQuestion."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-autonomy.md:150
    summary: The Chases paragraph says each listed stall but a halt handed to the orch and an agent's question goes to a piecer first, but the list includes a halt at a run's own batten rows, which piecerTakesStall keeps with the orch.
    fix: "In contracts/orchrole/role-autonomy.md line 150, name the batten exclusion too, for example: At `full` the chase of each stall in this list but a halt handed to you, an agent's question and a halt at one of a run's own batten rows goes to a piecer first,"
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/finalize.go:962
    summary: unnamedBeamKeys lists the worktree-wide beam keys a child's change never carries to its parent, among them beam.orch_wake_batched and beam.report_batch_min, but not the new worktree-wide beam.piecer and beam.piecer_timeout_min, so Finalize's config-change notice names a task's change to either as meant for the parent.
    fix: "In internal/landingshed/finalize.go, append beamsetting.PiecerKey and beamsetting.PiecerTimeoutMinKey to the unnamedBeamKeys literal at line 962, and add beam.piecer and beam.piecer_timeout_min to the doc comment's sentence that lists the keys never named (the line opening beam.autonomy, the four beam.triage_ keys)."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/piecer.go:467
    summary: recordPiecerSettle records the settle event with delivery wake even when the [dobby piecer] line failed to send, so the record says the orch was woken when it was not, and the batched report never lists the settle.
    fix: "In recordPiecerSettle in internal/dobbyengine/piecer.go, when sendPiecerLine returns an error, record the draft with Delivery hubevents.DeliveryBatched instead of DeliveryWake, so the next batched report lists the call; record DeliveryWake only when the line was sent. Update the doc comment's last sentence to match."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/piecer.go:406
    summary: settlePiecer records a settled verdict before it drops the piecer, so when dropPiecer's state write fails every later tick reads the same verdict and appends another lym-settle event, and may send the line again.
    fix: "In settlePiecer's settled case in internal/dobbyengine/piecer.go, remove the piecer from the state record first and record the settle only when that write succeeded: make dropPiecer return its error, call it before recordPiecerSettle, and on an error log it and return, so the next tick retries the drop with no event written yet. Update dropPiecer's doc comment and its other callers to the returned error."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/piecer.go:406
    summary: settlePiecer reads the verdict file every tick and hands the stop on at once when it does not read, so a file caught while the piecer is still writing it ends the piecer and escalates a stop it was about to settle.
    fix: "In settlePiecer in internal/dobbyengine/piecer.go, treat a verdict that is written but does not read as not yet final while the deadline from agentDeadline has not passed: leave the piecer running and return; once the deadline passes, hand the stop on with the reason naming the read error, as the present written case does. Update the doc comment's last line accordingly. The TestPiecer_RunNotice row AVerbTheTableDidNotOpenHandsTheStopOn then needs the clock advanced past the deadline before its settling tick; unverified that the row still fails once readPiecerVerdict stops refusing the verb."
  - id: F8
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/template.yaml:22
    summary: The Goal's default of Haiku 5.5 under 100k context is built only as the haiku alias; no model-spec parameter or config bounds the piecer's context, and only the stencil's advice to read a few files stands for the bound.
    fix: "Two choices for the run's parent: accept the haiku default with the stencil's reading limit as the context bound, as the change description states; or build a context cap for the piecer's launch, which no model-spec parameter offers today (internal/modelspec resolves haiku with no context parameter) and which widens this task's scope."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: contracts/stencils/beam/beam-template-piecer.md:54
    summary: The escalation section says to escalate at once without running a verb, but its first condition is that a verb you ran did not move the run, so the two lines contradict each other.
    fix: "In contracts/stencils/beam/beam-template-piecer.md line 54, drop the words without running a verb, so the line reads: Escalate at once when any of these holds:"
---

## Review

The diff builds what the amended board entry asks for.
At `full`, each run notice and each operational chase goes to its own cold piecer, through `offerPiecer` in `runNotice` and `chaseStall`.
`piecer-start` and one settlement-table row per verb decide what the piecer may do, through `stopclass.Decide`.
Outside `internal/stopclass`, the only level checks are `Decide` and `lymActs`.
A settled verdict records a `settle` event with actor `piecer` and class `lym-settle`, and a failed append never fails the tick.
The model is `beam.piecer`, `haiku` by default, read at each start.
The stencil forbids content, scope and design calls and stops the arbiter or the tackler could not settle, and it escalates on doubt and on cross-run stops.
`role-autonomy.md` seats the calls as the later D9 entry gives them, model keys included.

### [MEDIUM] A handed-on stop is lost after three fast ticks

**Location:** `internal/dobbyengine/piecer.go:531`

**Issue:** `piecerStep` runs on every scheduling tick and sets `d.busy`.
`sendOwedLine`'s three attempts therefore span seconds, where `deliverRunNotice` counts its three over probe ticks.
The run notice's key is already kept, so a stop dropped here never reaches the orch.

### [MEDIUM] No test pins that halt and question chases stay with the orch

**Location:** `internal/dobbyengine/piecer_test.go#TestPiecer_ChaseOfAnUnsettledHalt`

**Issue:** `piecerTakesStall` guards D1's rule that a stop the arbiter could not settle never goes to a piecer.
Neither `TestSevereHalts_StallChase`, which wires no piecer, nor the piecer tests would fail if `piecerStallKinds` gained the halt or question kind.

### [LOW] The Chases paragraph omits the batten exclusion

**Location:** `contracts/orchrole/role-autonomy.md:150`

**Issue:** The orch is told that a batten-row halt goes to a piecer first, which the code never does; `docs/overview.md` states the exclusion correctly.

### [LOW] The new worktree-wide keys are named in Finalize's config-change notice

**Location:** `internal/landingshed/finalize.go:962`

**Issue:** `beam.piecer` and `beam.piecer_timeout_min` are worktree-wide like `beam.report_batch_min`, which `unnamedBeamKeys` lists, but they are left out of it.

### [LOW] A settle line that failed is recorded as a wake

**Location:** `internal/dobbyengine/piecer.go:467`

**Issue:** The event's delivery claims the orch was woken after a send that failed, and the batched report skips the event, so the orch never sees the call.

### [LOW] A failed drop records the settle again on every tick

**Location:** `internal/dobbyengine/piecer.go:406`

**Issue:** The event is appended before the state write that removes the piecer, so a failing write repeats the append and the line on every tick.

### [LOW] A verdict caught mid-write escalates the stop

**Location:** `internal/dobbyengine/piecer.go:406`

**Issue:** A verdict that does not read is final at once, so a partial file read during the piecer's write stops the piecer and hands the stop to the orch.

### [LOW] The context bound of the default model is not built

**Location:** `internal/dobbyengine/template.yaml:22`

**Issue:** No setting bounds the piecer's context; the change description says no model-spec parameter can pin it.
The choice is the parent's: accept the stencil's reading limit, or widen scope to build a cap.

### [NIT] The escalation section contradicts itself

**Location:** `contracts/stencils/beam/beam-template-piecer.md:54`

**Issue:** "without running a verb" conflicts with the condition "a verb you ran did not move the run" two lines below.

## Focus verdicts

- Stale stop and one piecer per stop: `offerPiecer` checks `stopMovedOn` before `startPiecer`, and `handOnPiecerStop` checks it again before the line goes on.
  Each stop has its own record in `State.Piecers`, keyed by slug and key, with no shared wait.
  The check before the start compares against a child read in the same tick, so it rarely fires; the record asks for no more. Not a defect.
- Settlement rows: each verb's row decides through `piecerVerbsAt`, and `piecer-start` gates the start; no level comparison was added outside `internal/stopclass`. Not a defect.
- Event recording: actor `piecer`, class `lym-settle`, with the run, the stop's class and key, the verb and the why. Every append's error is dropped or answered by a fallback line. F5 and F6 cover the delivery and duplicate edges.
- Stencil limits: present; F9 is wording only.
- Config key: `beam.piecer` is read through `LoadConfig` at each start, default `haiku`, and setting `sonnet` alone upgrades it.
  The one Go message naming a piecer key goes through `keyName`. F8 covers the context bound.
- `role-autonomy.md` against D9: every row matches the later entry.
  The row says "severe halt classification" where that entry says knock-off classification.
  The knock-off rename is its own entry, outside this part's Takes line.
  The glossary and the rest of the role file still say severe halt, so the row keeps the file's current term. Not a defect.
  Triage stays the orch's "until a triage agent takes it", which avoids naming a board task in a repository doc.
- Run notices and chases below `full`: `piecer-start` answers none at `off` and `halts`, so `offerPiecer` returns false and the old paths run unchanged.
  The `dobbydeps.go` change is the piecer's wiring line, plus moving the describer's wiring out under the file-length ratchet. Within scope.
- Tests: no loosened assertion, no tautological expectation, and no narrow test to merge. F2 is the one coverage gap.

## Rejected

- The code-affected-set lens's NIT that `orch-role.md`'s list of dobby line prefixes lacks `[dobby piecer]`: that list already leaves out `[dobby report]`, and the on-demand `role-autonomy.md` carries both lines, so the new line follows the file's existing split.
