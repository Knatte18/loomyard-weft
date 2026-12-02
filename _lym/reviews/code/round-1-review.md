---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-tests
    location: internal/dobbyengine/intake_test.go#daemonOver
    summary: "The new dobby tests stand in for other repository modules, which PATTERN-test-stand-ins forbids. The List, Notes, EntriesCreated, Level and Post seams are fed hand-written values in place of beamcli, hubissues, boardengine, hubgeom and orchcli. The acceptance row asks for recorded GitHub answers, and no test reaches beamcli's unrecordedOpenIssues or bugNotes, where the trust verdict and the bug-note filter live."
    fix: "Two choices for the parent, since the recordings the acceptance row names do not exist. Choice one: accept the seam stand-ins for this test and record that acceptance. Choice two: build what is missing. That means GitHub issue-read recordings: internal/testkit/ghrec holds only testdata/pull-request-edit.json, and its Recorder runs against real GitHub. Then add a tier test in internal/beamcli that runs unrecordedOpenIssues over a replay of those recordings, and bugNotes over a board written through boardengine's own writer. That test asserts that an issue with an outsider's comment comes back Untrusted and that only open, labelled, non-Sketch notes are returned. Rewrite the dobbyengine harness so these seams take values the real functions produce. Unverified: whether hubgeom.TaskSettingChainFromBoard needs a real prime worktree, which would move the beamcli test to tier1 under hubforge. Also unverified: whether a creel kit can carry Post through orchcli.NotifyFromScoped. The one precedent, internal/boardcli/intake_test.go, uses a hand-written httptest server, which is itself a stand-in."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/dobbyintake.go:24
    summary: "The diff declares a new bugLabel constant with the value bug, although internal/gateslot/redfirst.go:24 already exports BugLabel for the same board label. PATTERN-code-conventions requires one named constant, declared once and referenced everywhere, and says a change never adds another."
    fix: "Delete the bugLabel constant in internal/beamcli/dobbyintake.go. Use gateslot.BugLabel at its two uses in bugNotes: the slices.Contains filter and the DeleteFunc that strips the type label. Add the import github.com/Knatte18/loomyard/internal/gateslot to dobbyintake.go. Package beamcli already imports it in dobbydeps.go:39."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/intake.go#intakeStep
    summary: "LastTick.End is taken when intakeStep returns, not when the tick ends. Whatever the tick does afterwards counts toward the next tick's gap: landBeam, the prime's Tick hook with its pushers, hibernate carrier and Slack relay, and the loop's post-tick reads. D6 says the gap runs from a tick's end, so a slow tick under full holds nothing filed while it ran. Here, a slow tail can hold a note filed under full for good."
    fix: "Change intakeStep to return the TriageTick it would record, with Start, BugNotes and Level, instead of writing LastTick itself. In tick (internal/dobbyengine/loop.go), write that tick to State.Triage.LastTick with End set to d.deps.Now(), through UpdateState, in a deferred call set right after intakeStep returns a tick. The deferred write then also runs on the error returns of landBeam and the Tick hook. A tick whose intakeStep returned an error records nothing, as now. Update the intakeStep doc comment to match."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/intake.go#readIntakeOutcomes
    summary: "The outcome word is compared untrimmed (switch words[1]), while slugs are trimmed of quotes and punctuation. The intake stencil writes closed and failed in backticks, so an agent copying that form writes a failed line that does not read as failed. The issue then never enters State.Intake.Failed and is taken in again at every interval, against D3. A backticked closed line is likewise left off the intake line."
    fix: "In readIntakeOutcomes, switch on the outcome word trimmed with the same cutset the slug loop uses: set outcome := strings.Trim(words[1], the cutset of the slug Trim call). Then switch on outcome. Add a row with a backticked failed line to the done report a test drives (see F8), asserting the issue lands in State.Intake.Failed."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/dobbyengine/triage.go#advanceTriage
    summary: "The hold for a note created before the last tick that was no bug note on it (chainBelow) runs at every level. D6 puts that rule under 'On a triage tick', and F21 extends only the gap rule to every recording tick. So the code holds notes the amended entry would list. The change description presents this as the writer's own design choice, and no added entry licenses it."
    fix: "In advanceTriage, gate the rule on the triage tick: chainBelow := triage && last != nil && note.Created.Before(last.Start) && !slices.Contains(last.BugNotes, note.Slug). Change the advanceTriage doc comment so only the gap rule runs at every level. In internal/dobbyengine/doc.go, change the held-set bullet so the gap rule applies at every tick and the not-a-bug-note-at-the-last-tick rule applies at a triage. Drop the design-decision bullet in _lym/landing/summary.md that calls the rule stricter and run at every level."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/intake_test.go#TestIntakeStep_HoldsWhatFullCannotVouchFor
    summary: "No test fails if F21's gap rule breaks. In OutageBelowFull, while-down (minute 10) is also held by the full-left and full-since rule (full-left minute 1, full-since minute 31), so the subtest passes with the gap term deleted. The gap rule is what keeps notes filed during an outage from coming up for triage unvetted."
    fix: "Add a subtest OutageAtFull to TestIntakeStep_HoldsWhatFullCannotVouchFor. Use newIntakeHarness(t, 5) with h.level = AutonomyFull and tick at minute(0) as a probe tick and at minute(1). Then set h.notes to one bugNoteAt('while-down', 'B1', minute(10)), call h.restart() and tick at minute(30). Assert h.state().Triage.Held equals the slice holding while-down, and that no triage line was posted. The prime never leaves full, so only the gap rule holds the note."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/intake_test.go#TestIntakeStep_UnderFull
    summary: "No test drives a failed post. D4 requires a failed intake notice to leave the record standing and be retried on the next tick. D6 requires a note to enter the seen set only once the post succeeds. A reorder in concludeIntake or postTriage would lose a notice, or mark a note seen that was never listed, and every test would still pass."
    fix: "Give intakeHarness a field failPosts int. The harness Post returns an error and records nothing while it is above zero, decrementing it each time. In TestIntakeStep_UnderFull, set h.failPosts = 1 before the tick at intakeStart plus one minute. Assert that after that tick the intake record still stands and h.state().Triage.Seen is empty. Then tick at intakeStart plus 90 seconds and keep the existing assertions on one intake line and one triage line listing new-bug against that tick. Adjust the later counts that depend on the tick times."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/intake_test.go#TestReadIntakeOutcomes
    summary: "TestReadIntakeOutcomes is a narrow test of the unexported helper readIntakeOutcomes. TestIntakeStep_UnderFull already drives that helper through the done report, so it could hold these cases. PATTERN-test-speed's test economy tests a helper through the surface that uses it."
    fix: "Delete TestReadIntakeOutcomes. In TestIntakeStep_UnderFull, set h.entries['older-entry'] to a time before intakeStart. Write a done report holding '#1 new-bug bug board', '#3 closed already fixed', '#4 failed close refused', '#5 older-entry dobby', a line with no issue number, and done. Assert that the intake line holds 'folded into: `older-entry`', 'issues closed: #3' and 'failed: #4 failed close refused'. Assert that h.state().Intake.Failed equals the slice holding 4. Add {Number: 4} to the issues listed at the 25h tick. The existing assertion that PrepareCalls stays 1 then also pins that the failed issue stays out of the listing."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbyintake.go#bugNotes
    summary: "One failed read of a note's chain gives the note AutonomyOff for that tick, so it drops out of LastTick.BugNotes. On the next tick, the rule for a note created before the last tick and not a bug note on it holds it permanently. The note is never listed and never comes due, and nobody is told."
    fix: "Add a field LevelUnread bool to NoteView in internal/dobbyengine/triage.go, and set it in bugNotes when the chain or LookupAutonomy fails. In intakeStep, when recording LastTick.BugNotes, also keep the slug of every LevelUnread note that the previous LastTick.BugNotes held. bugNote() stays false for an unread note, so it is neither listed nor newly held."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/intake.go#readIntakeOutcomes
    summary: "Every word after the issue number is matched against board slugs, the label words included. The stencil's line is the number, then the new or folded-into slug or closed or failed, then labels or reason, then split-note slugs. A label that equals an older entry's slug is reported as folded into."
    fix: "In readIntakeOutcomes, classify only words[1] as filed or folded by its creation time. For each later word, count a slug only when its entry was created at or after the start, as a filed note split from a comment, and never as folded."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/intakestart.go:3
    summary: "The file header still says the file says which shuttle the agent runs through. The builder moved to battencli.IntakeShuttle, and this file only calls it."
    fix: "Delete the header line 'It also says which shuttle the agent runs through.' from internal/boardcli/intakestart.go."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/dobbyengine/loop.go:871
    summary: "The tick logs every intakeStep error as 'read the intake and triage inputs'. intakeStep also returns failed writes of the state record, so those failures are logged under the wrong step name."
    fix: "In tick, change the step text passed to stepFailed for d.intakeStep from 'read the intake and triage inputs' to 'run the intake and triage step'. Keep the comment on the daemon's intakeReads field in step: it names the episode as covering the step's reads, so widen it to say the episode also covers the step's state writes."
---

### [BLOCKING] Dobby intake tests stand in for repository modules

**Location:** `internal/dobbyengine/intake_test.go#daemonOver`
**Issue:** The harness fills `Deps.Intake.List`, `Notes`, `EntriesCreated`, `Level` and `Post` with hand-written values.
In production, other modules fill those seams: beamcli over hubissues, boardengine, hubgeom and orchcli.
PATTERN-test-stand-ins forbids such a stand-in, and the acceptance row asks for "recorded GitHub answers", which this test does not use.
The beamcli functions holding the trust mapping and the bug-note filter have no test at all.
The GitHub issue recordings the fix needs do not exist in `internal/testkit/ghrec`, so the choice goes to the parent.

### [BLOCKING] Second declaration of the bug label

**Location:** `internal/beamcli/dobbyintake.go:24`
**Issue:** `bugLabel = "bug"` repeats `gateslot.BugLabel`.
The repository's named-constant rule forbids a change that adds another copy.

### [MEDIUM] Gap measured from the intake step's end, not the tick's

**Location:** `internal/dobbyengine/intake.go#intakeStep`
**Issue:** `LastTick.End` is set mid-tick, so `landBeam`, the Tick hook and the loop's post-tick work count toward the gap.
This goes against D6's "the gap runs from a tick's end".

### [MEDIUM] Backticked outcome words are not read

**Location:** `internal/dobbyengine/intake.go#readIntakeOutcomes`
**Issue:** The outcome word is compared untrimmed, while the stencil shows `closed` and `failed` in backticks.
A failed issue written that way is retried forever, and a closed one is left off the line.

### [MEDIUM] Chain-below hold runs at every level, past the record

**Location:** `internal/dobbyengine/triage.go#advanceTriage`
**Issue:** D6 applies this rule on a triage tick, and F21 widens only the gap rule.
The diff applies it at every level and names that as its own design choice.

### [MEDIUM] Gap rule has no test that fails when it breaks

**Location:** `internal/dobbyengine/intake_test.go#TestIntakeStep_HoldsWhatFullCannotVouchFor`
**Issue:** The full-left and full-since rule holds OutageBelowFull's note too.
No case isolates the gap rule.

### [MEDIUM] No test of a failed post

**Location:** `internal/dobbyengine/intake_test.go#TestIntakeStep_UnderFull`
**Issue:** The harness Post never fails, so neither the notice-before-clear ordering nor the seen-after-post ordering is pinned.

### [LOW] Narrow test of an unexported helper

**Location:** `internal/dobbyengine/intake_test.go#TestReadIntakeOutcomes`
**Issue:** TestIntakeStep_UnderFull's done report can carry these cases, and that also pins the Failed state record.

### [LOW] A transient chain-read failure holds a note for good

**Location:** `internal/beamcli/dobbyintake.go#bugNotes`
**Issue:** A note missing from one tick's BugNotes because its level did not read is held at the next tick.

### [LOW] Label words matched as slugs

**Location:** `internal/dobbyengine/intake.go#readIntakeOutcomes`
**Issue:** A label equal to an older slug reads as a fold.

### [LOW] Stale file header

**Location:** `internal/boardcli/intakestart.go:3`
**Issue:** The header names the shuttle wiring, which moved to battencli.

### [LOW] Misnamed failure step

**Location:** `internal/dobbyengine/loop.go:871`
**Issue:** A state-write failure is logged as a read failure.

## Rejected

- code-correctness F5 (a duplicate intake line when Conclude fails after the post, and the post on a passed deadline before the strand stops): D4 orders the notice before the record clears, so a repeat after a failed clear is the retry the record asks for. A not-done line names no outcomes the agent could still change.
- code-affected-set finding 3 (intakeStartVerb repeats the boardcli literals): the boardcli literals predate the diff, and the diff touches none of those lines. The diff's own use is a single named constant.
- code-tests F2 (beamcli unrecordedOpenIssues and bugNotes untested): merged into F1, whose fix covers it.

## Focus verdicts

- Held set against D6 and F21: the full-since and full-left times, the stamp and the gap rule match. The gap bound is `triageGapFactor * max(idleCeiling, probe)`. Defects: F3, F5, F6.
- Seen set and listed due only after a successful post, and the intake line before the clear: correct in code (`postTriage` and `concludeIntake`). Untested: F7.
- Timer only in the prime's dobby on the owner machine under full, with state across re-exec and a fresh trust read per listing: correct. `Deps.Intake` is wired only for the prime, the dobby runs only on its owner machine, `ListedAt` and `Failed` live in the state record, and `List` calls `ReadOpenIssues` each time.
- Conclusion at every level, and a report without done naming the start time and the verb: correct. When the model or shuttle does not resolve, the intake is left off whole, which the wiring logs.
- Config keys validated at load the way beam.halt_chase_min is: correct, with table rows.
- README row under full and under true: correct, and pinned by `TestRenderToDisk_ShowsTheIntakeRow`.
- intakeagent and boardcli changes: forced by D4 and by sharing the shuttle with the dobby. No widened scope beyond F5.
- Test economy: F6, F7 and F8.
- F22 and D9: F22 amends D9, which this entry does not deliver. The catch-up and fabric changes belong to the hub-event-record work, so no change is missing here.
