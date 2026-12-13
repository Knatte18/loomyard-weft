---
round: 1
focus:
  - "The `orch-choice` row in internal/stopclass/actions.go names `lym tender approve`, while the record's `## Idea` names `lym tenter approve`: settle which command exists and needs the operator's hands, and whether the row, docs/overview.md and any other copy name it."
  - "Statements of what triage covers at `full`: the diff drops `feature` in some places; search for those left unchanged (for example internal/beamcli/doc.go, comments, stencils, config key help, docs) and settle whether each still matches internal/dobbyengine/triage.go."
  - "The `feature-note` row is operator at every level and closed to overrides: trace every path by which a `feature` note or a draft labelled `feature` can become a task or be released (triage, sweep, draft offers, darn-from-note, motif-from-note, task-from-note, project rows, intake), and settle which are held by code, which by prose alone, and whether any is held by neither."
  - "The `research-note` row: settle how the orch learns of a research note at `full` and whether the row can be acted on, given that triage and sweep still list such notes to the triage agent (see the sweep case in triageagent_test.go); check the two instructions for agreement, including the `research` profile the board-policy text names."
  - "The follow-up note passage in darn-fragment-report.md: settle whether it reaches every run of a task labelled `research` (empty `darn.report_dir`, recipes other than darn), whether the writer strand is permitted to make the board writes it asks for, and what happens when the slug already exists or no finding asks for a decision."
  - "The wording in contracts/orchrole/orch-role.md and the `orch-choice` row text: settle whether an option that is itself a step with an operator-reading row can be taken as a choice, and whether the record's kept-for-operator list and the unread and `off`/`halts` cases come out as the record asks."
---

Seed for round 1. No findings have been judged yet; each entry is a question to settle against the decision record.
The record is the board entry's text, with no interview, and its `## Idea` section is the answer key.
The diff is two commits: the autonomy rows with the triage change, and the research follow-up note.
