---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/stepnote.go:154
    summary: runMovedOn counts any history growth at the asked row as the run moving on, so a halt, a driver failure or a same-row goto closes the user note done while the operator step is still untaken
    fix: "Count a row visit as ended only by an entry that leaves the row. In internal/relayengine/relayer.go replace RunStatus.HistoryLen with `RowExits int`, documented as the count of the status history's entries whose outcome ends a row visit: done, reroute or skipped. In internal/beamcli/dobbyrelay.go pairRunState, fill RowExits by counting status.History entries whose Outcome is shedengine.Done, shedengine.OutcomeReroute or shedengine.OutcomeSkipped. Those are the exported constants in internal/shedengine/producer.go; HistoryEntry.Outcome is in status.go. In stepnote.go, rename askedStep.HistoryLen to RowExits with the json key `row_exits`. Set it in payStep, and make runMovedOn return `status.Row != asked.Row || status.RowExits != asked.RowExits`. A Halt Stuck or a failure at the same row (run.go appendHistory before persistHalt or persistFailed), or a goto back to the same row, then keeps the note open. Update every comment that says history length to say row exits: settleSteps and runMovedOn in stepnote.go, the Steps paragraph in internal/relayengine/doc.go, the RunStatus field doc, and the pairRunState doc. In answerer_test.go, replace HistoryLen with RowExits. Before the step that sets RowExits to 5, add a tick where status.State is shedengine.StateBlocked with the row and RowExits unchanged, and assert the note's status is still nil. Unverified: that this new assertion fails against the current HistoryLen rule, since the test sets RunStatus directly."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:199
    summary: the orch is told lym files a user note for every operator step an agent's question asks for, but the relay files one only when its answerer escalates with operator_step set, and the unchanged notes rule at line 396 still has the orch file its own, so the orch may skip a needed note or file a duplicate
    fix: "Replace the line `lym files one too for such a step an agent's question asks for, and hands that question to you:` with two lines. First: `When the run relay's answerer hands you an agent's question that asks for such a step, lym files one for it too, and you file none;`. Second: `a question asking for such a step that reaches you with no such note on the board takes one from you, as the notes rule below says.` Then start the next line with `Answer the question once the operator has taken the step, never with an instruction to wait,` so the sentences still read in order."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/stepnote.go:45
    summary: takeUpStep drops the step for good when its record read or first write fails but the hand-on's own write then succeeds, since later ticks take the HandOn branch and never read the verdict again
    fix: "Make takeUpStep return an error for a failed readRecord or a failed first putStep, keeping the noteStep logging. A failure of the note itself still returns nil, since that note stays owed. In answerer.go settleAnswerer's escalate branch, return that error before calling startHandOn, so the next tick reads the verdict again and retries both. Update takeUpStep's doc comment: drop `never holds the question's hand-on back`, and say that a step that could not be recorded leaves the verdict for the next tick."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-run-relay.md:17
    summary: the background still describes the relay's only board write as the user note of a halt of class operator-step, and leaves out the note it now files for an agent's question and the note it closes with lym board set-status
    fix: "Rewrite line 17 as: `on one of class `operator-step` it also files one user note, and it files one too for an agent's question its answerer hands on as asking for such a step, closing that note once the run moves on; a user note is the only board entry the board admits a write of from its name.`"
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/chaseline.go:75
    summary: OperatorStepNote's doc says it builds the note slug of a halt from the halt's key, but the relay now also calls it with question-<id> for a question's note
    fix: "Rename the parameter haltKey to key. Rewrite the doc comment: `OperatorStepNote returns the slug of the user note that puts an operator's step of the run slug on the board.` / `key names what the step belongs to, a halt's key or a question's.` / `It is built from both, folded to the board's slug grammar, so one halt or question of one run names one note.` Keep the last line about the cut and digest, changing `two halts` to `two keys`."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/usernote.go:126
    summary: closeUserNote returns nil when the note no longer stands, so settleSteps records the hub event closed the user note for a close that never ran
    fix: "Make closeUserNote return (closed bool, err error), with closed false when userNoteStands reads no note. In stepnote.go settleSteps, record `closed the user note %s` only when closed is true. Otherwise record `dropped the step of %s: its user note no longer stands` with the same why, then removeStep as now. Update closeUserNote's doc comment to name the closed result."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/relayengine/relayer.go:74
    summary: the Deps.Verb doc says the relay files a user note through it, but the relay now also reads notes and closes them with lym board set-status
    fix: "Replace the line with `The relay reads, files and closes the user notes of operators' steps through it, and nil files none.`"
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/stepnote.go:46
    summary: strings.Trim strips only the backticks at the step's ends, so a step holding an inner code span renders a broken code span in the note body
    fix: "Strip a step of every backtick with strings.ReplaceAll(strings.TrimSpace(step), \"`\", \"\") in place of strings.Trim. The body then always puts it in one well-formed code span."
---

### [MEDIUM] A halt at the asked row closes the step's note while the step is untaken

**Location:** `internal/relayengine/stepnote.go:154`

**Issue:** `runMovedOn` reports the run moved on whenever `HistoryLen` differs from the place it recorded.
Shed appends a history entry for things that leave the run at the same row:
a Halt Stuck (`appendHistory("")` before `persistHalt`), a producer failure (`appendHistory("")` before `persistFailed`) and a goto back to the same row (`goto.go:168`).
`appendOrFold` folds only a repeat into the last entry, so the first halt always grows the length.
A writer that halts at Darn-Write while it waits for `lym tenter approve` therefore gets its user note closed done although nobody took the step.
The record asks that the note close once the step shows done.
The change description stands in "the run moved on" for "done", and a halt at the same row is not moving on.

### [LOW] The orch-role paragraph promises a note lym does not always file

**Location:** `contracts/orchrole/orch-role.md:199`

**Issue:** The relay files a note only on the escalate branch, when the verdict names `operator_step` (`answerer.go` `settleAnswerer`).
Several paths reach the orch with no note: a raddle agent's question (`answererMaySettle`), a late or unreadable verdict, a refused reply, a relay with no answerer, and a stale relay.
The orch rule at line 396 still tells the orch to keep such a step on the board itself.
Read together, the two lines leave the orch either skipping a note that is needed or filing a second one beside lym's.

### [LOW] A failed record read in takeUpStep loses the step for good

**Location:** `internal/relayengine/stepnote.go:45`

**Issue:** When `readRecord` or the first `putStep` fails, `takeUpStep` only logs, and `settleAnswerer` goes on to `startHandOn`.
Once that write stores `HandOn`, later ticks take the `entry.HandOn != ""` branch and never read the verdict again.
So the note is never filed, which contradicts the doc comment's claim that a failure stays owed.

### [LOW] The run-relay background does not describe the relay's new board writes

**Location:** `pattern/PATTERN-run-relay.md:17`

**Issue:** The background names the note of an operator-step halt as the relay's one board write.
The diff adds a note for an agent's question and a `lym board set-status` close of that note.

### [LOW] OperatorStepNote's doc is narrower than its callers now

**Location:** `internal/dobbyengine/chaseline.go:75`

**Issue:** The doc and the parameter name say the key is a halt's.
`askedStepNote` in `stepnote.go` passes `question-<id>`.

### [LOW] A note removed by hand is recorded as closed by the relay

**Location:** `internal/relayengine/usernote.go:126`

**Issue:** `closeUserNote` returns nil without writing when `lym board get` finds no note.
`settleSteps` then records `closed the user note` in the hub events for a close the relay never made.

### [NIT] The Deps.Verb doc names only filing

**Location:** `internal/relayengine/relayer.go:74`

**Issue:** The relay now reads and closes notes through `Verb` as well as filing them.

### [NIT] An inner code span in operator_step breaks the note body

**Location:** `internal/relayengine/stepnote.go:46`

**Issue:** The answerer writes free text, and `strings.Trim` removes backticks only at the ends.
A value such as "`lym tenter approve` in X" yields an unbalanced code span in the note's `The step:` line.

## Rejected

- Lens code-correctness F4, about the "filed no user note … already stands" event after a retry: the event is accurate, since the note does stand. It needs a record write to fail right after a successful one, and no behaviour is wrong.
- Second ask of the record's Idea, a held writer reaching the chase and the knock-off, raised by no one and checked here.
  Existing code covers it. A held wait marker is no live wait (`battencli/wire.go` `readAgentActivity`, `marker.Held()`), so the quiet condition opens an idle stall that is chased and posted like any other.
  A handed-on question the relay holds with a Fallback counts as open (`creelengine` `isOpenQuestion`), so the question stall chases it.
  The change description states this reliance under its design decisions.
- Merge danger: the door `two-way` and the blast radius `relayengine` hold.
  The new `steps` key of the relay record is read only by the relay, under tolerant JSON reads.
  The board writes happen at run time after the landing and are not pushed by the landing itself.
