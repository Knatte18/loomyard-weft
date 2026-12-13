# Let the orch take its recommended option under full autonomy

Under `full` autonomy the orch still laid out numbered options and waited for the operator.
The settlement table had no row for choices such as which design a fix for the orch's own finding takes,
and the orch role took any step no row covers as the `operator` cell.
The orch also asked without looking a step's row up, even where a row such as `other-hub` gave it the step.

## What changes

- **New row `orch-choice`:** the orch picks among the options it would put to the operator,
  and takes a step no other row covers.
  It reads `operator` at `off` and `halts`, and `orch, reports` at `full`.
  It never covers a step that needs the operator's terminal or hands (such as `lym tenter approve`),
  the release of a task that runs in the operator's own pane,
  or a choice that widens what an agent may reach, such as a grant or a weaker start guard.
- **New row `feature-note`:** making a task of a `feature` note, or releasing a draft task labelled `feature`,
  is `operator` at every level and closed to overrides.
  At `full`, triage does not cover a feature note, whatever `beam.triage_types` names, the sweep skips it,
  and the autonomy module no longer offers a draft feature task for release.
- **New row `research-note`:** promoting a `research` note whose `depends_on` names no open entry,
  and releasing its task, is `orch, reports` at `full`.
  Triage and the sweep leave `research` notes to the orch where the row gives it the promotion.
- **Orch role:** before putting a step or a choice to the operator, the orch looks its row up and acts on the cell.
  For a choice it takes, the report line names the option and why.
  The line saying the orch sets up another hub only when the operator asks now defers to the `other-hub` row.
- **Research follow-up note:** in a darn run whose profile sets `darn.report_dir`, such as profile `research`,
  the writer of a task labelled `research` files one `feature` note, `<slug>-decisions`.
  It names the report and the findings that ask for a decision, and waits on the task until it lands,
  so a research result does not drown among the run lines.
- The board policy, the triage role, the draft-offer and triage-agent stencils, the README, the overview
  and package docs follow.

## Design decisions

- The fallback for an uncovered step is a table row, not a role rule naming a level,
  so a cell override reaches the orch like any other row's.
- An option that is itself a step another row covers keeps that row's cell,
  so framing a step as a choice does not move it to `orch-choice`.
- The release hold applies to draft tasks, not to a project's own label:
  a project labelled `feature` whose draft members are not features is still offered,
  and a draft feature member holds its project.
- `NoteView` carries the note's cell overrides, so an override of `research-note` back to `operator`
  returns the note to triage.
- The skip for research notes does not test `depends_on`.
  A research note still waiting on an open entry gets no triage or sweep line either,
  and the orch has to find it on its own reads of the board once it is unblocked.

## To check by hand

- `internal/beamcli/doc.go`: the package doc's account of which notes are covered at `full`
  leaves a feature note out while the `feature-note` row keeps it for the operator.
- `docs/overview.md` and `internal/darnengine/doc.go`: the claim about the follow-up note goes no wider
  than the passage in `contracts/stencils/darn/darn-fragment-report.md`, which renders only with `darn.report_dir` set.
  A `research` task run without that key files no note.
- `internal/stopclass/actions.go` and the overview's table: the `orch-choice` row names `lym tenter approve`
  as its example of an operator-hands step.
- `contracts/orchrole/orch-role.md` and the `orch-choice` row text: the row does not take over a step
  whose own row reads `operator`.
- `internal/dobbyengine/triage.go`: the sweep does not take a research note before the orch can promote it.
- No test covers the writer filing the follow-up note; it rests on stencil text.

## Merge danger

**Door:** two-way
**Blast radius:** orch
