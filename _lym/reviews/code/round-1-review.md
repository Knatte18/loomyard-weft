---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/boardengine/recur.go#checkRecur
    summary: Any session may set recur, so a run agent that checkTaskCreation forbids to make a task, or the intake strand writing outsider text, can get a released task filed and run every period with no operator act
    fix: "In internal/boardengine/recur.go add checkRecurChanges(strandName string, loaded, after []Task) error, modelled on checkParkChanges in park.go: unless isOperatorOrOrchSession(strandName), refuse any entry of after whose Recur differs from the entry loaded holds under its slug, and any new entry of after carrying a non-empty Recur; clearing recur to \"\" may stay open to every session. The refusal names the way forward (only the operator, or an orch on the operator's word, sets recur; leave the field as it stands and name the change to the operator). Call it in boardCriticalSectionRollingBack in internal/boardengine/board.go next to the checkParkChanges call, with b.strandName, loaded and store.Tasks(). Add recur to judgeIntakeAdd's refused-field list in internal/boardengine/intakeguard.go:129-131 and its message. Add rows to TestRecurRuleRefusesWrites in internal/boardengine/recur_test.go for a run-agent session setting recur and for an orch passing, building the board with the strand name the existing park-change tests use (unverified: the exact Config field or helper those tests set the strand name through; find it beside the park tests in internal/boardengine)."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/dobbyengine/recur.go#fileRecurring
    summary: The filing creates and releases a task with no operator act at every autonomy level, an action stopclass's settlement table has no row for, against PATTERN-autonomy-table
    fix: "Add a row for the recurring filing (such as ActionFileRecurring) to internal/stopclass/actions.go beside ActionReleaseDraft (actions.go:47-51 and its table entry at :319), with today's behaviour, lym files, at every level, and list it where actions.go:244 lists the actions. Have the dobby step ask stopclass.Decide for that row at the dobby's level and file only on a verdict that gives lym the action. Unverified: the shape of a row and of Decide's verdict, and which Deps seam of the prime's dobby reads its autonomy level; read internal/stopclass/actions.go and the dobby's existing Decide callers first."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/boardengine/recur.go#fileRecurringTask
    summary: A filed task copies a note's body but not its outsider_text mark, so text an outsider wrote reaches a released task unmarked, past the guard judgeTriageCreate holds
    fix: "In fileRecurringTask, after store.UpsertTask succeeds, set the new entry's OutsiderText to note.OutsiderText through its store index, as Store.MergeTasks does at internal/boardengine/store.go:1124. Add the outsider mark to the fields the doc lines in internal/boardengine/recur.go (recurringTaskFields) and internal/boardengine/doc.go's Recurring notes section say the task takes. Note that OutsiderText is no upsert payload key, so it cannot go through recurringTaskFields."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/boardengine/recur.go#recurDue
    summary: A recurring note marked done keeps filing a released task every period until a prune removes it
    fix: "In recurDue return \"\", false when isDone(note), next to the kind check, and add that clause to its doc comment. Extend the ParkedNote row's shape in TestFileRecurringPassesOverAParkedNoteAndATakenSlug with a row whose note carries \"status\": \"done\" and expects no task filed and no stamp."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/rename.go#Store.Rename
    summary: Rename never runs checkRecur, so a recurring note renamed past 23 characters is accepted and then its filing is refused every minute forever, and checkRecur's own way forward points at that rename
    fix: "In Store.Rename, after the validateSlugLength(to) check at internal/boardengine/rename.go:80, copy current, set its Slug to to, and return checkRecur of that copy when it fails. Add a row to TestRecurRuleRefusesWrites renaming a recurring note to a 24-character slug through Board.Rename and expecting the \"holds at most 23 characters\" refusal."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/recur.go#checkRecur
    summary: A recurring Sketch note is accepted, but each filed task copies the sketch type label without the raddle recipe, which checkSketchLabel refuses, so it never files
    fix: "In checkRecur refuse recur on a note for which IsSketch(t.Kind, t.Labels) holds, with a way forward naming the sketch label to drop or recur to clear; add the clause to checkRecur's doc comment and the refusal list in internal/boardengine/doc.go's Recurring notes section."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/doc.go:22
    summary: The beamcli and dobbyengine package docs say the triage reads the board's open notes and list what it leaves out, but neither says it now leaves out a recurring note
    fix: "In internal/beamcli/doc.go, after line 31, the line saying a note with a triage_skip reason is not covered, add one line saying a recurring note, one carrying recur, is not listed. Make the same addition to the triage section of internal/dobbyengine/doc.go, which sits at the 1000-line cap, so join or trim one line of that section to keep the file at 1000 lines."
---

### [BLOCKING] Any session may set recur, turning a note into unattended released tasks

**Location:** `internal/boardengine/recur.go#checkRecur`, wired in `internal/boardengine/board.go` beside `checkParkChanges`.

**Issue:** `checkTaskCreation` (`taskguard.go:59`) stops a run agent from making a task, with the message that only the operator decides what becomes a task.
A run agent can still upsert a note with `recur`, since no gate checks who sets it.
The prime's dobby then files the task in its own write and releases it in the same write, so the guard never sees the agent.
The intake strand has the same hole: `judgeIntakeAdd` (`intakeguard.go:129-131`) refuses many fields on a new note, but `recur` is not one of them.
An outsider's issue can therefore become a released task each period.
`parked` is gated to the operator and orch sessions by `checkParkChanges`, and `recur` is a stronger act: it both files and releases.

### [BLOCKING] The recurring filing has no settlement-table row

**Location:** `internal/dobbyengine/recur.go#fileRecurring`

**Issue:** The PATTERN-autonomy-table background (`pattern/PATTERN-autonomy-table.md:19`) says: "A site whose action the table lacks gets a row with today's behaviour in the same change."
The filing releases a task without the operator at every level, and the change description states this as a design choice.
`stopclass` has no row for the action; `ActionReleaseDraft` is the nearest row.
No `stopclass.Decide` call is made.

### [MEDIUM] The outsider mark is dropped on the filed task

**Location:** `internal/boardengine/recur.go#fileRecurringTask`

**Issue:** `recurringTaskFields` copies the title, brief, body and labels, but `OutsiderText` is not copied.
That field is no payload key, so it cannot be copied through the upsert fields.
`judgeTriageCreate` (`triageguard.go:202`) refuses to make a task from an outsider note, and the board-tidy stencil keeps such entries.
The recurring filing launders the text into an unmarked task that is already released.

### [MEDIUM] A done recurring note keeps filing

**Location:** `internal/boardengine/recur.go#recurDue`

**Issue:** `recurDue` checks the kind, the period and the park, but not the done status.
A note can be done: `triageNotes` (`dobbytriage.go:81`) skips done notes, and `Store.SetStatus` accepts the status.
A done recurring note therefore files a released task each period until a prune removes it.

### [MEDIUM] Rename skips the recurring slug limit

**Location:** `internal/boardengine/rename.go#Store.Rename`

**Issue:** `Store.Rename` checks the target only against `MaxSlugLength` (`rename.go:80`), and never calls `validateWrite`, where `checkRecur` runs.
A recurring note renamed to between 24 and 32 characters is accepted.
Every filing after that fails when its task's slug passes the limit, and the dobby retries it every minute.
`checkRecur`'s own refusal sends the user to `lym board rename`.

### [LOW] A recurring Sketch note can never file

**Location:** `internal/boardengine/recur.go#checkRecur`

**Issue:** The filed task copies the sketch type label as a new task without the raddle recipe.
`checkSketchLabel` (`labels.go:72-79`) refuses such a task, so the note is owed forever.

### [LOW] The triage package docs omit the recurring-note exclusion

**Location:** `internal/beamcli/doc.go:22`

**Issue:** `beamcli/doc.go:22-31` and the triage section of `dobbyengine/doc.go` describe what the triage reads and what it leaves out.
Neither names recurring notes, which `triageNotes` now skips.

## Rejected

- The upsert help in `cli.go` lost its `owner_machine` and `beam` lines (focus 7). `cmd/lym/clitree_test.go:280` tells a Long past the cap to move into the package doc, and `boardcli/doc.go` now carries both lines, so no help a user needs is lost.
- The unrelated rewraps in `internal/dobbyengine/doc.go` are forced: the file sits at the 1000-line cap, and the new paragraph's five lines are offset by exactly five joins.
- `**Door:** one-way` with `**Blast radius:** board` fits the diff, which adds two board.json fields that other binaries read.
- Untested replay merge, prime-only wiring, joined errors and triage exclusion (focus 6): none broke before or guards data loss or a corrupted record, so a missing test is no finding. The tests that exist each cover a distinct behaviour, and none is redundant.
- Restart, two machines and taken slug (focus 4): the period is re-judged under the lock and stamped in the same write that files the task. A slug the board already holds is stamped with nothing filed, and `releasedFiling` skips the draft rule as the raddle filing does. Correct.
