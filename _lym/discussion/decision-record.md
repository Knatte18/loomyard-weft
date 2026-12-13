## Goal

```markdown
## Seen

`RecordSessionUsage` (`internal/shedadapters/sessionusage.go`) tallies every fork transcript into its parent session's one usage record, so no record names a fork.
Lens and check forks run as Claude Code Agent forks inside the reviewer or writer session and carry no lym role,
so `lym report cost` cannot show what the lens and check forks cost apart from the reviewer's main session.

## Idea

The session record gains a `forks` list, one entry per subagent transcript with its model, tokens and `cost_usd`,
and a role such as `<session role>-fork` for a fork and `<session role>-subagent` for a fresh subagent.
The session's top-level totals stay forks-included, so existing reports keep their figures,
and `lym report cost` moves the forks' cost from the main session's role to their own; a record without `forks` counts wholly under its role.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-danger-door-two-way-despite-forks-record-key (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
