## Goal

```markdown
## Source

`docs/research/one-instruction-per-job.md` lists the jobs lym's agent texts state more than once and gives one shared text for each.
This is its task 1 of five that change `contracts/stencils`, which run in series.

## Operator decisions (2026-12-17)

- The rule on a whole tmux-tier run may stand in two places, one for the stencils and one for the orch.
- Weaver reports `OK` over a batch gate failure its cards did not cause, as Webster does, and lists each such failure.
- The orch files a lym bug in LoomYard's own hub on the board, never with `lym selfreport create`.
- The 72-character title cap holds for every change description, stated in the spec and checked by `lym loom validate-description`.
- The scan against new copies starts from a list of today's repeats that may only shrink.

## What to build

Settle the plain disagreements: fix rows 1, 2, 3, 7 and 11 of the report's first table in place, by the decisions above where they apply.
Add the PATTERN entry and the repeated-line check with its shrinking list.
Add the phrase table, with the edit rule as its first row.
It comes first so that no new copy lands while the other tasks run.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - repeated-line-list-growth-bound-unstated (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
