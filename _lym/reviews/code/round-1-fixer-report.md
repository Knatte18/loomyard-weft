---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed checkRecurChanges compares only the recur field, so a run agent could still rewrite a recurring note's body and have it released. The gate also refuses a non-operator, non-orch change to any field the filed task takes, and taking a recurring note out of done."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Store.Rename does not call checkRecur on a renamed copy: that refusal names the target slug as an existing note and tells the caller to run the rename it is refusing. Rename has its own slug-limit refusal that names the entry and asks for a shorter target."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

Commits `860d621d1` and `ba68af938`.

- **F1:** `checkRecurChanges` in `internal/boardengine/recur.go`, called from the board write beside the park checks.
  Clearing `recur` stays open to every session.
  `judgeIntakeAdd` also refuses `recur`, as proposed.
  The intake strand can no longer fold an issue into a recurring note, since a fold changes its body.
  The session rows are in their own test, `TestRecurIsSetByTheOperatorOrAnOrchAlone`.
- **F2:** `stopclass` row `file-recurring`, lym at every level and when the level does not read, rendered into `docs/overview.md`.
  The dobby asks `Decide` through a new seam, `Deps.FileRecurringLevel`, wired to the prime's level.
- **F3:** the filing copies the note's outsider mark to the task.
- **F4:** `recurDue` passes over a done note.
- **F5:** see the disposition.
- **F6:** `checkRecur` refuses a recurring Sketch.
  The review's premise is narrower than stated: the filing does copy the note's recipe,
  so only a Sketch without recipe `raddle` could never file.
  The refusal covers every Sketch, as proposed.
- **F7:** `beamcli` and `dobbyengine` docs say the triage leaves recurring notes out.

Tests red-checked, each failing with its code broken:

- `TestFileRecurringPassesOverAParkedOrDoneNoteAndATakenSlug/DoneNote`: a task was filed with the done clause removed.
- `TestRecurRuleRefusesWrites/RenamePastTheLimit`: the rename passed with the rename check removed.
- `TestRecurIsSetByTheOperatorOrAnOrchAlone`, the rows that add a note, change the period and change the body:
  each write passed with the gate call removed.
- The same test, `RunAgentReopensADoneNote`: the write passed with the reopen clause forced off.
- `TestDecide_ActionRows/file-recurring`: `Decide` answered orch with the row's halts cell changed.

No test covers the outsider-mark copy, the Sketch refusal or the `recur` entry in `judgeIntakeAdd`.
The dobby's `Decide` branch cannot be red-checked, since every cell of its row reads lym.

## Self-check

- fix-code-correctness, LOW, a run agent could reopen a done recurring note: fixed as proposed.
- fix-code-consistency, MEDIUM, the lists of `outsider_text` setters omitted the filing: fixed as proposed.
- fix-code-consistency, LOW, triage comments still said every open note is read: fixed as proposed.
- fix-code-consistency, LOW, `Board.Rename`'s comment lacked the new refusal: fixed as proposed.
- fix-code-consistency, LOW, `judgeIntakeChange`'s comment overstated what passes: fixed as proposed.
- fix-proposal, LOW, the rename refusal's way forward pointed back at the rename: fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this fixer.
