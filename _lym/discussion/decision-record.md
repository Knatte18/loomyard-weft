## Goal

```markdown
## Seen (2026-12-03)

The board README in Bolt is pushed to `Knatte18/loomyard-weft`, a public GitHub repository.
Its hub settings table shows the farm's listen address and port (`on, listening at 0.0.0.0:45027`),
the machine name, and each account's usage with its reset times.
`hubgeom.farmText` writes the farm line.

## Idea

Render only what a reader of the repository needs: the farm as on or off, without its address.
Weigh each other row of the settings table, such as the account usage and the machine name,
and keep a row that describes one machine out of the rendered README when the Bolt remote can be public.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - accounts-reference-stale-account-rows (class consistency, severity MEDIUM, open in rounds 1)
  - overview-stale-account-rows (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
