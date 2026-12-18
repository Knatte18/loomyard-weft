---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/walk.go#carryMovedRunSettings
    summary: "When accountLettersForRename fails, carryMovedRunSettings returns before running the entry carries. The drift-judge-ask-parent-default marker is already committed, so the run_settings drop of judge_ask_parent false is lost for good, while the log claims a retry."
    fix: "In carryMovedRunSettings (internal/hubreconcile/walk.go:565-570), when accountLettersForRename returns an error and len(carries) > 0, keep logging the warning but do not return. Set letters to nil and holdNumbers to true, then run the RewriteEntrySettings pass so the one-shot carries land. RenameEntryAccount then holds every legacy account number and still renames default (its contract at internal/dobbyengine/accountrename.go:75-76). Return skipped true after the write, so a later walk retries the account rename. With no carries, keep today's early return. Also log the existing 'not retried' warning (walk.go:599-602) on any path where carries is non-empty and the carries did not run. Add a row to internal/hubreconcile/carry_test.go that makes the account letter list unreadable, holds a judge_ask_parent false in an entry's run_settings, and asserts the value is dropped. Unverified: that the carry_test harness can make hubAccountLetters fail; if it cannot, name that in the row's place and leave the test out."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/driftengine/askparentcarry.go
    summary: "D10's per-worktree carry of a tracked drift.yaml, with its tracked marker named in internal/fabriclayout and written by internal/fabricengine, is not built, though the Goal's Delivers and Exports ask for it. The change description drops it because drift is hub-wide."
    fix: "Leave the code as it is and defer to the run's parent, who chooses one of two. (a) Accept the gap: drift is HubWide in internal/configreg/configreg.go, and configengine.LayerFile (internal/configengine/layers.go:195) gives a hub-wide module no worktree layer once Board is set, so no tracked worktree drift.yaml exists to carry. The parent records a ruling that voids the per-worktree drift bullet of D10, its mid-merge, new-worktree and forked-pair cases, and the fabriclayout marker export. (b) Build it: the per-worktree carry with a tracked marker in each worktree's records, its name in internal/fabriclayout and written by internal/fabricengine's weftwiring.go and forkrecords.go."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/beammodes.go#intakeText
    summary: "The board's Intake row asks the intake row with no cell overrides. Since intake@full now takes an operator override, the board shows automatic intake while the dobby lists nothing."
    fix: "In intakeText (internal/boardengine/beammodes.go:384-390), decide the automatic case from b.modes.RootCells when RootCells.Read holds: stopclass.Decide(stopclass.ActionIntake, b.modes.RootCells) == stopclass.VerdictModule. RootCells is the prime's reading with its overrides, filled at internal/hubgeom/beammodes.go:79. Keep the root.Unread case first. Reword the function's doc comment to say intake runs on its own while the intake row, under the root's cell overrides, gives the autonomy module the step. Add a row to TestRenderToDisk_ShowsTheHubSettingsRows in internal/boardengine/beammodes_test.go: autonomy full with RootCells holding an intake@full operator override, wanting the manual text."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbyintake.go#autonomyCellsReader
    summary: "autonomyCellsReader drops reading.Read. When its read of the chain fails while the level read in the same tick succeeded, intake and the tidy removal answer the shipped module verdict, not the narrowest one, and ignore an operator override that did not read."
    fix: "In autonomyCellsReader (internal/beamcli/dobbyintake.go), when reading.Read is false, return dobbyengine.AutonomyCells with Unread set to one stopclass.UnreadPlace naming the worktree's autonomy chain (the prime for the empty slug) and a way forward to fix the beam.yaml the lym log names. Decide then answers the narrowest verdict an override may give the cell, which is operator for intake@full and tidy-remove-note@full. Keep the read case as it is."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/autonomyfold.go#planCellFold
    summary: "A folded-row cell whose verdict is outside operator, orch and module, such as darn-from-triage@full: lym, ranks as strictest and is written as note-to-task@full: lym. CheckAutonomyCells then refuses it, so a leftover that was skipped harmlessly now blocks config writes."
    fix: "In planCellFold's folded-row case (internal/dobbyengine/autonomyfold.go, the slices.Contains(foldedNoteRows, ...) branch), when the value is not in verdictStrictness, unset the source and add a line saying it goes, since its row is gone. Do not merge it into the note-to-task target. Add a row to TestReinterpretAutonomyTwoLevels in internal/dobbyengine/autonomyfold_test.go: a darn-from-triage@full: lym entry beside task-from-note@full: operator, wanting note-to-task@full: operator alone."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/autonomyfold.go#operatorStepLine
    summary: "D10 asks the notice to name the hold and the user note on an operator-only step. operatorStepLine names the hold and a Slack post and no user note, since no code in the tree writes one."
    fix: "Leave the line as it is and defer to the run's parent, who chooses one of two. (a) The notice names the user note now, though no code writes it yet. (b) The part that builds D3's user note amends this notice line, and the parent records that this part's notice names only what this build does."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/driftengine/template.yaml:11
    summary: "The judge_ask_parent comment's per-run example sets true, which is now the default. The run_settings value that changes behaviour is false."
    fix: "In the judge_ask_parent comment of internal/driftengine/template.yaml, change the example from {\"drift\": {\"judge_ask_parent\": true}} to {\"drift\": {\"judge_ask_parent\": false}}."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-template-triage-agent.md:1
    summary: "The triage agent stencil's header comment, and docs/overview.md:1132 on the intake agent, still say the dobby starts the agent under full autonomy. The note-to-task and intake rows, under their cell overrides, now decide that."
    fix: "In the header comment of contracts/stencils/beam/beam-template-triage-agent.md, replace 'under full autonomy' with 'where the settlement table's note-to-task row gives the autonomy module the line's notes'. In docs/overview.md:1132, replace 'under full autonomy' with 'where the settlement table's intake row gives the autonomy module the step'."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/stallchain_test.go:18
    summary: "TestStallChain_AtHaltsAStallGoesFromItsNudgeAndPiecerToAKnockOff still names halts, though wirePiecer no longer takes a level and the test sets none."
    fix: "Rename the test in internal/dobbyengine/stallchain_test.go to TestStallChain_AStallGoesFromItsNudgeAndPiecerToAKnockOff."
---

### [MEDIUM] The entries' judge_ask_parent carry is lost when the account letter list does not read

**Location:** `internal/hubreconcile/walk.go#carryMovedRunSettings`

**Issue:** `applyReinterpretations` returns the entry carry of each change it applies, and the hub-wide Bolt write commits that change's marker. `carryMovedRunSettings` then runs the carries inside its `RewriteEntrySettings` pass. Its first step, `accountLettersForRename` (`internal/hubreconcile/accountletters.go:60-69`), can fail on an unreadable letter list or on a failed uncommitted-file check. The function then logs that "the next verb that loads a reconciled config retries the carry" and returns `true` (`walk.go:565-570`) before the carries run. No later walk reruns them, since the marker is committed. A board entry keeps `drift.judge_ask_parent: false`, which now stops the Drift judge from asking the parent at every level. D10 exists to drop that value. The "not retried" warning added at `walk.go:599-602` covers only the later `RewriteEntrySettings` failure.

### [MEDIUM] D10's per-worktree drift.yaml carry and its tracked marker are not built

**Location:** `internal/driftengine/askparentcarry.go`

**Issue:** The Goal's Delivers line asks for "D10 whole, the drift carry with its markers included". Its Exports line asks for "the tracked marker's name in internal/fabriclayout, written by internal/fabricengine and read by the carry in this part". D10's fourth drift bullet describes a per-worktree carry of a tracked drift.yaml, with a tracked marker, mid-merge retry, forked-pair inheritance and a marker in new worktrees' records. The diff builds the hub file, profile, run_settings and local-layer carries, and none of the per-worktree one; `internal/fabricengine` and `internal/fabriclayout` are untouched. The change description's first design decision explains why: `drift` is hub-wide, and `configengine.LayerFile` (`internal/configengine/layers.go:195`) gives a hub-wide module no worktree layer when the board is set. I read that line, and the explanation holds. Still, the amended entry asks for the carry, and no ruling voids it, so the parent decides.

### [LOW] The board's Intake row ignores the root's cell overrides

**Location:** `internal/boardengine/beammodes.go#intakeText`

**Issue:** `intakeText` asks `stopclass.Decide(stopclass.ActionIntake, stopclass.Reading{Level: ..., Read: true})` with no overrides (`beammodes.go:387-388`). Before this diff the intake row was closed to overrides, so that was exact. Now `AllowedOverrides` gives the module cell `intake@full` the operator (`internal/stopclass/cells.go:150`), and the dobby honours such an override (`internal/dobbyengine/intake.go:85`). A root at `full` with `intake@full: operator` renders "automatic, since the root's autonomy is full" while no listing runs. `BeamModes.RootCells` already carries the root's reading with its overrides.

### [LOW] The intake and tidy cell reads drop an unread chain

**Location:** `internal/beamcli/dobbyintake.go#autonomyCellsReader`

**Issue:** `autonomyCellsReader` reads `hubgeom.AutonomyWithRefusal` a second time in the tick and returns only its overrides, refusals and unread places. A reading whose level did not read holds none of them, so a failure of this second read, after `Level` read the level in the same tick, leaves `intakeStep` (`intake.go:85`) and `tidyRemovesNotes` (`tidy.go:351`) on the shipped `module` verdict. The function's own doc comment says a place that does not read answers the narrowest verdict.

### [LOW] The cell fold writes a folded verdict the cell refuses

**Location:** `internal/dobbyengine/autonomyfold.go#planCellFold`

**Issue:** `stricterVerdict` ranks a verdict outside `verdictStrictness` as strictest. The drop test after the loop skips any value outside that ranking. So `{darn-from-triage@full: lym}` folds to a written `note-to-task@full: lym`. Left unfolded, `retiredAutonomyCell` would skip the leftover as a removed row's, and it would block nothing. Once folded, `CheckAutonomyCells` refuses it and blocks config writes. That contradicts D10's "a cell whose ... verdict D4 no longer allows, goes". Only a hand-edited file holds such a value, since the old check refused overrides on closed rows, hence LOW.

### [LOW] The notice names no user note on an operator-only step

**Location:** `internal/dobbyengine/autonomyfold.go#operatorStepLine`

**Issue:** D10's notice list includes "the hold and the user note on an operator-only step, which both levels get (D3)". `operatorStepLine` names the hold and a Slack post only. The change description says no code here writes a user note, and `internal/boardengine/userstep.go` defines only the note type. Whether the notice should name a step this build does not take is the parent's call, since D3 is not in this part's Delivers.

### [NIT] The judge_ask_parent template example sets the default

**Location:** `internal/driftengine/template.yaml:11`

**Issue:** The comment now says `true` is the default, yet its run_settings example still sets `true`, which changes nothing.

### [NIT] Two texts still tie the triage and intake agents to full autonomy

**Location:** `contracts/stencils/beam/beam-template-triage-agent.md:1`

**Issue:** The stencil's header comment says the dobby starts the triage agent "under full autonomy", and `docs/overview.md:1132` says the prime's dobby starts the intake agent on its timer "under full autonomy". Both now start where their rows, under cell overrides, give the autonomy module the step. An operator override at `full` stops them. `contracts/specs/beam-triage-spec.md` was updated the same way and these were not.

### [NIT] A stall-chain test name names a level it no longer sets

**Location:** `internal/dobbyengine/stallchain_test.go:18`

**Issue:** `wirePiecer` lost its level parameter, and the batched report reads no level. The test's name still opens `AtHalts`.

## Rejected

- affected-set finding 4's `internal/heddleengine/glossary.md:13,16,17` lines: the Goal moves the rest of D12's glossary work to `autonomy-board-module` beyond the lines that name the levels, and those three name no level list.
- correctness note on a closed folded row that sorts before `note-to-task`: the old check refused overrides on those rows, so no hub holds one, as the lens itself found.
- the `PATTERN-cli-cobra` and `PATTERN-bolt-squash` overview rewording: the overview headroom check (`internal/pattern/headroom.go`) forced it after the declared `PATTERN-autonomy-table` text grew, and the meaning is unchanged.

## Focus departures

- "Operator-only steps and knock-off (D2/D3 additions): at both levels is a run waiting on an operator-only step held, with Slack and user note, and left alone by stall watch, nudge, piecer and chase; does knock-off post to Slack at every level and also go to the orch when the Slack button is off or unread?" Not driven past D10's notice (F6). The hold, the stall-chain exemptions and the knock-off post belong to run-machinery-core and D3 work, which the Goal marks as landed or not in this part, and this diff does not touch them.
- "Module behaviour at full (D4/D8 and the later records): ... does the module mail through an in-process creel client named via internal/agentname?" The creel-client clause was not driven. This diff does not change the module's sender, which the Goal gives to run-relay-split. The rest of the entry was driven.
