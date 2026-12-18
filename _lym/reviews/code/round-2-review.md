---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: decision
    location: internal/driftengine/askparentcarry.go
    summary: D10's per-worktree carry of a tracked drift.yaml, with its tracked marker named in internal/fabriclayout and written by internal/fabricengine, is not built, though the Goal's Delivers and Exports ask for it. The arbiter ruled the gap accepted, but no added entry settles this held finding.
    fix: "Leave the code as it is; the finding is the run's parent's. The arbiter's ruling arbiter-r1-6cca84 already chose choice (a): \"Accept the gap. Drift is hub-wide, so no hub worktree has a tracked drift.yaml layer to carry.\" Its premise holds in the code: internal/configreg/configreg.go registers the drift module with HubWide true. The two choices stay: (a) accept the gap, as that ruling does, recorded as an added entry in the decision record so this held finding closes; or (b) build the per-worktree carry with a tracked marker in each worktree's records, its name in internal/fabriclayout and written by internal/fabricengine's weftwiring.go and forkrecords.go."
  - id: F2
    carries: F3
    severity: LOW
    class: design
    location: internal/boardengine/beammodes.go#intakeText
    summary: "The board's Intake row still decides intake with no cell overrides when the root's level reads but its cell reading does not (the third switch case). Since F4's fix, the dobby narrows intake@full to the operator in that case, so the board shows automatic intake while the dobby lists nothing."
    fix: "In intakeText (internal/boardengine/beammodes.go), change the third switch case so that a root level that reads while b.modes.RootCells.Read is false is decided as the dobby decides it. Ask stopclass.Decide(stopclass.ActionIntake, stopclass.Reading{Level: stopclass.Level(root.Value), Read: true, Unread: []stopclass.UnreadPlace{{Place: \"the root's beam.autonomy chain\", WayForward: \"fix the beam.yaml the lym log names\"}}}) and keep its slices.Contains(stopclass.Levels(), ...) guard. Decide then answers the narrowest verdict the cell allows, operator at full, as autonomyCellsReader in internal/beamcli/dobbyintake.go makes the dobby do. boardengine already imports stopclass, and stopclass.UnreadPlace with its Place and WayForward fields is exported. Extend the function's doc comment: a root whose cell overrides did not read answers the narrowest verdict, as the dobby does. In TestRenderToDisk_ShowsTheHubSettingsRows (internal/boardengine/beammodes_test.go), the IntakeUnderFull row sets no cells, so it then wants the manual text. Give that row cells: stopclass.Reading{Level: stopclass.LevelFull, Read: true} so it still pins the automatic text. Add a row IntakeUnderFullWithUnreadCells at autonomy full with no cells, wanting the text \"| Intake | every `60` min, triage wait `24` h; on the operator's word |\". Unverified: that the IntakeUnderFull row still fails once the RootCells case is broken."
  - id: F3
    carries: F6
    severity: LOW
    class: decision
    location: internal/dobbyengine/autonomyfold.go#operatorStepLine
    summary: D10 asks the notice to name the hold and the user note on an operator-only step. operatorStepLine names the hold and a Slack post and no user note. The arbiter ruled the gap accepted, but no added entry settles this held finding.
    fix: "Leave the line as it is; the finding is the run's parent's. The arbiter's ruling arbiter-r1-a5f6b1 already chose choice (b): \"This part's reconcile notice names only the hold and the Slack post on an operator-only step, which this build makes.\" The ruling also names the follow-up board note autonomy-two-lev-followup-a5f6b1. Its premise holds: D3 is outside this part's Delivers, and operatorStepLine in internal/dobbyengine/autonomyfold.go names the hold and Slack alone. The two choices stay: (a) the notice names the user note now, though no code writes it yet; or (b) the part that builds D3's user note amends this notice line, recorded as an added entry in the decision record so this held finding closes."
prior:
  - id: F1
    status: resolved
    answer: carryMovedRunSettings now runs the entry carries when accountLettersForRename fails, with letters nil and holdNumbers true, and returns skipped true so a later walk retries the account rename. The no-retry warning is logged when RewriteEntrySettings fails with carries present. TestCarryMovedRunSettings_EntryCarriesRunWhenTheAccountLetterListDoesNotRead pins the drop.
  - id: F2
    status: open
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: autonomyCellsReader returns one unread place when reading.Read is false, so Decide narrows intake@full and tidy-remove-note@full to the operator.
  - id: F5
    status: resolved
    answer: planCellFold's folded-row case unsets a value outside verdictStrictness with a line saying its row is gone, and the darn-from-triage@full lym row in autonomyfold_test.go pins it.
  - id: F6
    status: open
  - id: F7
    status: resolved
    answer: "The judge_ask_parent comment in internal/driftengine/template.yaml now shows {\"drift\": {\"judge_ask_parent\": false}}."
  - id: F8
    status: resolved
    answer: The triage agent stencil's header, its Go doc in contracts/stencils/stencils.go and docs/overview.md no longer say full autonomy.
  - id: F9
    status: resolved
    answer: The test is now TestStallChain_AStallGoesFromItsNudgeAndPiecerToAKnockOff.
---

### [MEDIUM] Per-worktree drift.yaml carry left out (carried, held by the parent)

**Location:** internal/driftengine/askparentcarry.go

**Issue:** The Goal's Delivers and Exports ask for D10's per-worktree drift carry and its fabriclayout marker; the diff builds neither.
The arbiter's ruling arbiter-r1-6cca84 accepts the gap, and the code bears out its premise: drift is registered hub-wide.
The finding is held by the parent, and no added entry in the record settles it, so it is carried with its class.

### [LOW] Board Intake row ignores an unread cell reading (carried)

**Location:** internal/boardengine/beammodes.go#intakeText

**Issue:** F3's fix added the `RootCells.Read` case, so an operator override at full now shows the manual text, matching the dobby.
The fallback case still asks `Decide` with the level alone.
`hubgeom.BeamModes` reads `RootCells` through `AutonomyWithRefusal` and the root's level through a separate `readTaskSettings` chain read.
When the first read fails and the second succeeds at `full`, the row shows automatic intake.
In the same case, after F4's fix, `autonomyCellsReader` hands the dobby an unread place.
`Decide` then answers `allowed[0]`, the operator, for `intake@full` and `tidy-remove-note@full`, so the dobby lists nothing.
The board and the dobby now disagree on exactly the path the focus names.

### [LOW] Reconcile notice names no user note (carried, held by the parent)

**Location:** internal/dobbyengine/autonomyfold.go#operatorStepLine

**Issue:** `operatorStepLine` names the hold and the Slack post on an operator-only step, not the user note D10 lists.
The arbiter's ruling arbiter-r1-a5f6b1 accepts this, and its premise holds.
The finding is held by the parent, and no added entry settles it, so it is carried with its class.

## Focus answers

- `carryMovedRunSettings`: on every path the retry claims match what happens.
  With no carries and an unread letter list, it returns skipped and a later walk retries the whole pass.
  With carries, the carries run in the same `RewriteEntrySettings` write and the account numbers are held.
  `held || lettersUnread` reports skipped, so a later walk renames the numbers, and since its markers are committed it runs no carry again.
  A failed `RewriteEntrySettings` logs both the retry of the moves and the no-retry of the carries.
  The carries reach `carryMovedRunSettings` only once the hub-wide commit lands: `reconcileHubWide` returns them only on that path, and `walkHub` calls the carry right after.
- `intakeText` and `autonomyCellsReader`: under an operator override at full with every read clean, both answer the operator. After a failed second chain read they disagree, as the carried finding states.
- `planCellFold`: a folded-row cell with a verdict outside `verdictStrictness`, such as `darn-from-triage@full: lym`, is unset and logged, never written to `note-to-task`.
  A kept row's `lym` value is left for the check, as before: at the base, `AllowedOverrides` gave no override on any row with a `lym` verdict, so no valid hub holds one.

## Rejected

- The no-retry warning's way forward in `carryMovedRunSettings` tells the operator to set "the values its notice names" with `lym board upsert`.
  The drift reinterpretation's notice names only the hub file's value, not the entries whose `run_settings` hold `false`, and the warning names no entry either.
  This is below the incremental round's bar for a new finding, so it is not raised.
- `go vet` on `internal/hubreconcile`, `internal/boardengine`, `internal/beamcli` and `internal/dobbyengine` passes.
