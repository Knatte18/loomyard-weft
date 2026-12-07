## Goal

```markdown
Imported from [issue #416](https://github.com/Knatte18/loomyard/issues/416).

## What happened

An agent ran a long `lym gate test` call and got `done: false`.
While the detached runner was still working, the agent edited a tracked file and ran the same command again to poll.
The gate took the changed tree for a new request, abandoned the running call and started the package over.
The superseded run was far into a long step, and the new run had to be stopped by hand.

## Why it is abnormal

The `done: false` answer tells the agent to run the same command again, and `lym gate test --help` says the same command "then prints the result".
Neither says that an edit to a tracked file turns that poll into a new run and discards the one in progress.

## What to do

State in the `done: false` answer and in the help that a tree change makes the next call a new run.
Better, have the poll after a tree change report or join the running call, and abandon it only on an explicit request.

Provenance: task `area-outside-needs-survey`, note `Darn-Write.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - ended-run-replayed-over-changed-tree (class design, severity MEDIUM, open in rounds 1)
  - green-pass-recorded-after-uncommitted-edit (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
