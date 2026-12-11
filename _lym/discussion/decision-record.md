## Goal

```markdown
Imported from [issue #435](https://github.com/Knatte18/loomyard/issues/435).

## Seen

A beam project's body could not be corrected while its beam runs.
The project entry (status `running · Beam-Await`) carried a typo in its body: a person's initials written the wrong way round.

- From the beam's orch, `lym board upsert` on the project was refused: the entry is claimed, so it takes no scope edits.
- From the prime's orch, the same upsert was refused too: the project has a project record, so its body takes no edit from anyone while it runs.

No session, the operator's included, can fix a plain typo in a running project's body.

## Workaround

The beam's orch appended the correction to the project record with
`lym loom decision add <project> --by operator`, saying the body's wording is wrong and how to read it.
The body keeps the typo until the beam ends.

## Expected

A project's body can be corrected while its beam runs, at least by the operator or by an orch on the operator's word.
For example, the board could allow an edit to a running project's body that leaves its scope unchanged,
or let `lym board upsert --record-file` (or a sibling verb) update the body and the record together.
Failing that, the refusal should name the decision-record route itself, so the orch does not have to ask another orch to learn it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - orch-role-contract-forbids-body-edit (class consistency, severity MEDIUM, open in rounds 1)
  - replay-waives-record-lock-unchecked-writer (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
