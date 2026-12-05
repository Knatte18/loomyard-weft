## Goal

```markdown
## Seen (operator, 2026-12-05)

Under full autonomy the orch posts every release line to Slack, opening `[operator] released`, and the relay forwards every orch reply that opens `[operator]`.
The operator's phone gets far too much: Slack is to carry only what asks the operator to act.

## Decision

- Slack gets a severe halt (a knock-off), a held run, a split ready and a merge ready, and nothing else.
- The released line, and any other status line, is reported in the orch's pane only: it never opens `[operator]` and is never posted to `<shortname>:SLACK`.
- Change the orch's autonomy and triage texts (Releasing notes, Reaching Slack, the full-stamped triage steps) and any stencil or doc that tells the orch to post a released line, and keep the relay's `[operator]` filter for the action lines.
- Remove the matching section of the loomyard hub's orch rules (heddle `orch-rules`) once this lands.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - reaching-slack-pane-only-covers-every-line (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
