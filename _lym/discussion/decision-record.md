## Goal

```markdown
## Seen (2026-12-03, board tidy after hub-event-writers' landing)

`hub-event-writers` (`4cbbdb61b`) records config writes as hub events in `_lym/events/hub-events.jsonl` in Bolt,
and its commit says values from the machine and local layers now reach that record.
Bolt is pushed to `Knatte18/loomyard-weft`, a public GitHub repository,
and the local layer is the untracked one, where a value meant to stay on one machine lives.
The record holds no config event yet.

## Idea

Record a config write from the machine or local layer without its value, naming only the module, key and layer,
so nothing the local layer keeps off git reaches a pushed record.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - configcli-doc-promises-values-on-every-layer (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
