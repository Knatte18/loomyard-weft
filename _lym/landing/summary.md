# Let the orch take its recommended option under full autonomy

Under `full` autonomy the orch still laid out numbered options and waited for the operator.
The settlement table had no row for the choices it meets most outside a run, such as which design a fix for its own finding takes or which task to file for it,
and the orch role took any step no row covers as the `operator` cell.
The orch also did not look a step's row up before asking, so it asked even where a row such as `other-hub` gave it the step.

## What changes

- **New row `orch-choice`** (`internal/stopclass/actions.go`): the orch picks among the options it would put to the operator, and takes a step no other row covers.
  Cells: `operator` at `off` and `halts`, `orch, reports` at `full`; open to overrides.
  Its text names the steps it never covers: a step that needs the operator's terminal or hands (`lym tender approve`), releasing a task that runs in the operator's own pane, and a choice that widens what an agent may reach, such as a grant or a weaker start guard.
- **New row `feature-note`**: making a task of a `feature` note, or releasing a draft labelled `feature`, is `operator` at every level and closed to overrides.
  `dobbyengine`'s triage asks it: at `full`, triage no longer adds `feature` to the covered type labels, and the sweep line skips a feature note.
  The draft-offer instruction treats a `feature` draft as an operator hold, and the triage-agent prompt no longer says feature notes are covered.
- **New row `research-note`**: promoting a `research` note whose `depends_on` names no open entry, and releasing its task, is `orch, reports` at `full`.
- `task-from-note` and `release-draft` now name the `feature` exception in their text.
- **Orch role** (`contracts/orchrole/orch-role.md`): before putting a step or a choice to the operator, the orch looks its row up and acts on the cell.
  A choice among options, and a step no other row covers, are the `orch-choice` row's: where the cell gives it to the orch, the orch takes the option it recommends and reports the option taken and why.
  A step the row's text excludes stays the operator's.
  The line saying the orch sets up another hub only when the operator asks now defers to the `other-hub` row.
- **Board policy and triage role**: rules for `feature` notes (propose, never bundle) and `research` notes (promote with profile `research` and release, as the row gives).
- **Research follow-up note** (`contracts/stencils/darn/darn-fragment-report.md`): the writer of a task labelled `research` files one `feature` note, `<slug>-decisions`.
  The note names the report's path and each finding that asks for a decision, and depends on the task, so it waits until the report lands.
  By the `feature-note` row the note then waits for the operator.
- Docs: the overview's autonomy table and triage passages, the README's triage paragraph, and the package docs of `dobbyengine` and `darnengine`.

## Design decisions

- The fallback for an uncovered step is a row, `orch-choice`, rather than a role rule saying "at `full`, take it as `orch, reports`".
  The orch role names rows and never levels, so an override of the row's cells reaches the orch through `lym beam autonomy` like any other cell.
- `feature-note` is closed to overrides, since the decision keeps feature work with the operator at every level.
  Go asks the row through `stopclass.Decide` rather than testing the label alone, so the triage exclusion follows the table.
- The research follow-up note is filed by the run's writer, not by landing code: only the writer can judge which findings ask for a decision.
  The note's `depends_on` on the task stands in for "files it once the task lands".
  Its slug, derived from the task's, lets a re-spawned writer rewrite the same note.
- The heddle-rendered copy of the board-policy skill under `.claude/skills/` is not edited by hand; it re-renders from `internal/heddleengine/board-policy.md`.

## Tests

- `TestDecide_ActionRows` (`internal/stopclass`) pins the three new rows' cells, overrides and unread verdicts.
- The `dobbyengine` triage test at `full` now asserts that a feature note stays out of the triage line, and the sweep-line test that a feature note stays out of the sweep.
- The overview's autonomy table block carries the new rows, which `TestOverviewAutonomyTable_MatchesTheRenderer` keeps equal to the renderer.

## Merge danger

**Door:** two-way
**Blast radius:** orch
