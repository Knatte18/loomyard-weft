## Goal

```markdown
## Seen

Under `full` autonomy the orch still asks the operator many questions.
`contracts/orchrole/orch-role.md` says "A step no row covers is taken as the `operator` cell",
and the autonomy table (`internal/beamcli/autonomytable.go`) has no row for the choices an orch meets most outside a run:
how to fix a finding it made itself (which design, which task to file for it),
and which of the options it would lay before the operator to take.
So at `full` the orch lays out numbered options and waits, even where it already has a recommendation,
and even for steps a row gives it, such as `other-hub`, because it does not look the row up before asking.
Seen in loomyard's orch on 2026-12-13: it asked the operator whether to request a tenter feature from tenter's orch (`other-hub`: orch at full),
which of two designs a credential-guard fix should take, and whether to file it.

## Idea

- A new row, such as `orch-choice`: the orch picks among the options it would put to the operator, such as the design of a fix for a finding of its own or the task to file for it.
  Cells: `operator` at `off` and `halts`, `orch, reports` at `full`.
  Its report line names the option taken and why.
- Steps that stay the operator's at every level are named in the row's text:
  a step that needs the operator's terminal or hands, such as `lym tenter approve`;
  releasing a task that runs in the operator's own pane;
  a choice that widens what an agent may reach, such as a grant or a weaker start guard.
- `orch-role.md`: before putting a choice to the operator, look its row up; at a cell reading `orch` or `orch, reports`, take the step and report it instead of asking.
  At `full`, a step no row covers is taken as `orch, reports` unless it is one of the steps the new row keeps for the operator;
  at `off` and `halts` it stays the `operator` cell.
- `orch-role.md` also says the orch sets up another hub or writes its board "only when the operator asks, as the `other-hub` row says",
  which contradicts that row's `orch, reports` at `full`; it defers to the row alone.
- Which notes the orch makes into tasks and releases at `full`, by type label (operator, 2026-12-13):
  - `bug` and `enhancement` notes: the orch promotes, bundles and releases them itself, as `task-from-note` already gives it.
  - `feature` notes need design and the operator's input: they stay the operator's at every level.
  - `research` notes with no open `depends_on`: the orch promotes and releases them itself.
- A research run's result drowns among the run lines when many runs are going,
  so a landed `research` task files one follow-up note on the board: type `feature`, its body naming the report and the findings that ask for a decision.
  By the rule above that note waits for the operator; the orch never promotes it.
- The table's contract tests take the new row.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - beamcli-doc-feature-note-covered-at-full (class consistency, severity MEDIUM, open in rounds 1)
  - follow-up-note-claim-wider-than-report-dir (class scope, severity MEDIUM, open in rounds 1)
  - orch-choice-row-names-missing-command (class design, severity MEDIUM, open in rounds 1)
  - orch-choice-swallows-operator-rows (class design, severity MEDIUM, open in rounds 1)
  - sweep-takes-research-notes-before-orch (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
