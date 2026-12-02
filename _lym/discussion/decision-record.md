## Goal

```markdown
## Seen (2026-12-02)

`lym board list --text` shows a task's account only as a setting number, such as `account 1 (inherited)`,
and adds `runs on 2` only when the worktree's row differs from it.
A task that runs on the account it inherits shows no account it runs on, and no view shows the hub letter.
A letter's number is the machine's map and can change, so a bare number does not say which account a task uses.
`account-task-account` adds the resolved setting and the latest session's letter, such as `auto → B`, to the README, board.html and `--text`.

## Idea

Every board view shows, for every running task, always, the account its sessions run on and nothing else:
the number from the worktree's row, the pick record written at launch, with the letter the hub's map gives that number now,
such as `account A [1]`, or `account [1]` when no hub letter maps to it.
The setting and the letter recorded at launch stay out of the board views;
`lym claude account show` in the worktree shows them for backtracking a pick.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - config-layers-background-stale-account-lookup (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
