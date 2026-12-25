## Goal

```markdown
## Operator decision (2026-12-25)

The operator said to start it, with the rest of the work that needs no step of theirs.

## Question

What stops or slows a run in a C# repository between its start and its landing?

## What to run

Five tasks in the sandbox hub `cs`, on the default recipe and models, no repeats:

1. a bug fix in one class, with a test that fails first;
2. a new method used from a second project of the solution;
3. a rename of a public type across projects;
4. a change that adds a NuGet package the hub already has;
5. a change whose first version breaks an existing test.

Write the tasks to fit the code that is there.
Run the first alone and the other four at the same time.
Use the farm for the gates where it is up, and state for each gate where it ran.

## Who runs it

The writer writes the tasks on the board of `cs`, releases them and follows them from its own pane.
It works only against `cs`, and every standing rule and shell guard holds.
When a run stops, it records the state and the text of the stop first, and then takes the way forward lym names.

## Report

For each run: the time and cost of each row, the gate calls and where they ran, each stop with its text, and each time the writer had to act.
Compare with a Go run of about the same size only from records that already exist.
End with the faults that need a fix, the worst first, each with the place in the code that decides it.
Leave `cs` with no run and no draft.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - fault-2-cites-printing-line-not-deciding-code (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
