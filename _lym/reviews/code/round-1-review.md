---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/orchrole/role-intake.md:27
    summary: "The new operator-only step, vetting an outsider's issue, has no row in the settlement table, and the role text states the levels it holds at, which PATTERN-autonomy-table forbids; at full the table's orch-choice row gives the orch the step the text denies it."
    fix: "1) In internal/stopclass/actions.go add a constant `ActionVetIssue Action = \"vet-issue\"` with a doc comment beside `ActionIntakeByOrch`, list it in `actionOrder` directly after `ActionIntakeByOrch`, and add its `actionTable` row: text \"vet an issue an account other than the hub's own wrote to, which lets intake import it\", off, halts, full and unread all `VerdictOperator`, `noOverride: true`, `enforcedBy: enforcedByRoleIntake` (the `ActionFeatureNote` row is the precedent). 2) In internal/stopclass/stopclass_test.go add the row `{stopclass.ActionVetIssue, operator, operator, operator, operator, closedCells, false}` after the `ActionIntakeByOrch` row. 3) In docs/overview.md add the rendered row after `intake-by-orch`, as `stopclass.RenderActions` prints it, so `TestOverviewAutonomyTable_MatchesTheRenderer` passes. 4) In contracts/orchrole/role-intake.md drop \"at every autonomy level\" and have the waiting-issue bullet say that vetting is the `vet-issue` row's step in `lym beam autonomy`; keep that the orch tells the operator the number and imports with `\"vetted\":true` once the operator says it is vetted. 5) Name the `vet-issue` row the same way in plugins/ly/skills/board/SKILL.md's waiting-issue bullet and in contracts/stencils/autonomy/autonomy-kind-intake.md."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:48
    summary: "The role index sends the orch to role-intake.md only for starting an intake, so a [dobby intake] line naming a waiting issue reaches the orch at full without the rules for it, inside a forward frame that says it gives no step unless the role text does."
    fix: "In contracts/orchrole/orch-role.md extend the `role-intake.md` index entry to read: when the operator asks for intake or says an issue is vetted, on a `[dobby intake]` line, and before you start one where the autonomy table gives it to you. In contracts/stencils/autonomy/autonomy-kind-intake.md end the waiting-issue sentence by naming `role-intake.md` as the role text that gives the step, since internal/autonomyengine/item.go's `rowOf` has no case for `KindIntake` and the fragment always renders in autonomy-verdict-info.md."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/boardcli/intake.go#intakeImport
    summary: "\"vetted\":true vouches for whatever the import's own fresh read finds, so an outsider's comment added after the operator read the issue lands unvetted in an ordinary note that triage may turn into a task, with no mark left to stop it."
    fix: "A choice for the run's parent, since the change description accepts this gap and the board entry asks that only vetted text reach the board. Either accept the gap as described, or bind the vetting to what was read: let the import payload carry the number of comments the operator vetted, and have `intakeImport` refuse when the fresh read's `len(read.Comments)` differs, naming the new comments as the way forward. The second choice leaves an edit of the issue body or of an existing comment unseen, since `hubissues.Issue` and `hubissues.IssueComment` carry no update time."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/intake.go#concludeIntake
    summary: "The conclusion line can name an issue as waiting and off the board when the board already records it, for example one the operator vetted and the orch imported while the agent still ran."
    fix: "Leave issues the board records out of the waiting list. Add a seam to `IntakeDeps` in internal/dobbyengine/intake.go that returns the recorded issue numbers, fill it in `hubIntakeDeps` in internal/beamcli/dobbyintake.go from a loaded `boardengine.NewStore(boardDir)` and its `RecordedIssues()` (as `unrecordedOpenIssuesOf` does), and in `concludeIntake` filter `record.Waiting()` by it once. Pass the filtered numbers to `intakeLine` and to the `State.Intake.Waiting` update. A failed read ends the tick as a failed `EntriesCreated` read does. Give the harness in internal/dobbyengine/intake_test.go the seam, and extend `TestIntakeStep_UnderFull` with a recorded untrusted issue the line must not name; that the assertion fails without the filter is unverified."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/intake.go#listIntake
    summary: "When a listing holds both trusted and new waiting issues and the agent fails to start, no line names the waiting ones, and this repeats at each interval for as long as the start fails."
    fix: "In `listIntake`, in the branch where `d.startIntake(now, listing)` returns an error, also call `d.reportWaiting(ctx, now, waiting, level)` and pass `errors.Join(err, reportErr)` to `failed(\"start the intake agent\", ...)`. `reportWaiting` posts nothing for an empty list and records the named issues, so the next listing does not repeat them. Update `listIntake`'s doc comment to say so."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/intake.go#importIssue
    summary: "An entry an older build marked outsider_text stays skipped by triage and the sweep, and a vetted import of its issue reports success as already recorded while the mark stays, so the goal that no entry is silently skipped holds for new imports only."
    fix: "A choice for the run's parent. Either accept the gap for older entries, which the change description discloses, or build a way to clear the mark. A clear in `importIssue` alone does not hold: internal/boardengine/replay.go merges the mark as sticky, so a replay onto origin's marked entry sets it again, and an entry merged from several issues would need each one vetted. This hub's live board holds two marked entries, both tasks in a run and no note."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/intake.go#reportWaiting
    summary: "A [dobby intake] line posted with no agent records no hub event, while the same line from a concluded agent records one, so the event record misses a listing where every new issue waits."
    fix: "In `reportWaiting`, after the post succeeds and beside `d.logLine(now, line)`, call `d.recordEvent(hubevents.KindIntakeConclusion, \"\", eventText(line))`, and widen that kind's doc comment in internal/hubevents/event.go to cover an intake that ended with no agent started."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1085
    summary: "The dobby paragraph ties the [dobby intake] line to concluding an agent, though the line now also goes out when a listing finds only issues that wait for vetting."
    fix: "Extend the sentence at docs/overview.md:1085 to say that the prime's dobby also posts that line when a listing finds only issues that wait for the operator's vetting."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: internal/dobbyengine/doc.go:850
    summary: "The condensed intake bullet says the dobby \"posts a failed line again next tick\", right after using \"failed line\" for a failed issue in the agent's report, so it reads as reposting those issues."
    fix: "In the intake section of internal/dobbyengine/doc.go replace \"posts a failed line again next tick\" with wording that names the post, such as \"retries a post that failed on the next tick\". The package doc has a size cap whose limit was not read, so keep the new text no longer than needed."
---

The diff does what the entry asks on its main path.
An outsider's issue stays open on GitHub, nothing from it reaches the board, and the agent's report and the `[dobby intake]` line both name it as waiting.
A vetted import makes an ordinary, unmarked note.
One BLOCKING finding stands: the step the change leaves to the operator is missing from the autonomy table.

No test was run in this review; the findings rest on reading the code.

### [BLOCKING] Vetting an issue has no settlement-table row

**Location:** `contracts/orchrole/role-intake.md:27`, with `internal/stopclass/actions.go` unchanged

**Issue:** `PATTERN-autonomy-table` says a role or skill rule that leaves a step to the operator "names the row by id and points at `lym beam autonomy`, never the levels it holds at".
It also says a site whose action the table lacks "gets a row with today's behaviour in the same change".
The diff adds such a step and writes "at every autonomy level, until the operator vets it" and "never vet it yourself", with no row.
`orch-role.md` gives "a step no other row covers" to the `orch-choice` row, which reads `orch, reports` at full.
So the table the orch is told to follow hands it the vetting, and only the prose denies it.

### [MEDIUM] The orch is not sent to the role text for a waiting issue

**Location:** `contracts/orchrole/orch-role.md:48`

**Issue:** The index names `role-intake.md` "when the operator asks for intake, and before you start one where the autonomy table gives it to you".
At full the dobby starts the intake, so neither trigger fires when a line names a waiting issue.
The line then arrives in the information frame, which says it "gives you no step" and to act "only where your own role text gives you a step for such a line".
The orch is never pointed at that text, so it may treat the line as needing nothing, which is the silence the entry sets out to end.

### [MEDIUM] A vetting covers text the operator never read

**Location:** `internal/boardcli/intake.go`, `intakeImport`

**Issue:** The import reads the issue afresh and passes `Vetted` for all of it.
An outsider's comment posted between the operator's reading and the import is carried into the note.
Before this change that text was marked and kept out of triage; now nothing marks it, and at full autonomy triage can make a task from it.
The change description names the gap under its design decisions, so the parent has a choice to make rather than an oversight to fix.

### [LOW] The conclusion line can name an imported issue as waiting

**Location:** `internal/dobbyengine/intake.go`, `concludeIntake`

**Issue:** `intake start` prints the waiting issues while the agent works on the rest.
If the operator vets one and the orch imports it before the agent ends, the record's verdict still stands, since a set verdict is never cleared.
The line then says the issue is "left open on GitHub and off the board", which is false.
The same happens to an issue the agent imported but failed to close, once an outsider comments on it and the agent lists again.

### [LOW] A failed agent start hides the waiting issues

**Location:** `internal/dobbyengine/intake.go`, `listIntake`

**Issue:** `reportWaiting` runs only when the listing has no trusted issue to work.
With a mixed listing and a failed `startIntake`, the error is logged and no line names the waiting issues.

### [LOW] Entries already marked stay skipped

**Location:** `internal/boardengine/intake.go`, `importIssue`

**Issue:** The recorded check returns before `Vetted` is read, so importing a marked note's issue again as vetted prints `recorded` and changes nothing.
`covered` and `sweepCandidates` in `internal/dobbyengine/triage.go` still skip the note.
The entry's last line says the board then holds no entry triage silently skips for outsider text.

### [LOW] The line with no agent writes no hub event

**Location:** `internal/dobbyengine/intake.go`, `reportWaiting`

**Issue:** `concludeIntake` records its line as an event and `startIntake` records its start.
`reportWaiting` only writes the dobby's log.

### [NIT] The overview ties the line to an agent's end

**Location:** `docs/overview.md:1085`

**Issue:** `role-intake.md` says the line also goes out when a listing finds only waiting issues; this paragraph does not.

### [NIT] "A failed line" has two meanings in one bullet

**Location:** `internal/dobbyengine/doc.go:850`

**Issue:** The bullet uses "each failed line" for the report's failed issues and then "a failed line" for a post that failed.

## Rejected

- `lens:code-affected-set` F4, rules cut from the `import` help: the rule on files under `.lym/` still stands in the board skill, and the entry's own import note says what reached the board. An import whose read fails says "nothing is written" in its error. The cut made room for the new text under the help's size cap.
- `lens:code-correctness` F4, a strand passing `"vetted":true` for a trusted issue: no stencil offers the intake agent that key, and the refusal writes nothing, so this is misuse of an internal verb with no harm.
- `lens:code-correctness` F1, the fold case: a vetted issue folded into a marked note rightly leaves the mark, since that note still holds other text nobody vetted. The recorded-issue case is kept in F6.
- `lens:code-affected-set` F3 as a finding of its own: the information frame defers to the role text, so it is the same defect as the missing index trigger and is merged into F2.
