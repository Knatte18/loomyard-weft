## Goal

```markdown
## Seen

On run `loomcli-core-landing-wiring` (2026-12-18), Code-Burler-Fix stopped at 12:04:32Z because its verify call's only failure was a cost baseline:
`internal/landingshed` went from 2194 to 2845 git calls, since the run added two rules test files to that package.
The row says no rerun or fixer mends such a stop, yet the run went on through Code-Bouncer and another Code-Burler-Review,
and each later Fix pass on round 1 ended in either `round 1 has no accepted review` or an exhausted bounce budget.
None of those halts named the cost baseline or `lym gate baseline raise`, the step that settles it.
The way forward they named, `lym loom goto`, is refused for a batten run; `lym shed goto <slug> --to Code-Burler-Review` works.
The orch found the cause in the run's shed history and settled it with `lym gate baseline raise`.

## Idea

When a verify call fails only on a cost baseline, halt at once with the package, its measured and allowed counts,
and `lym gate baseline raise` as the way forward for the run's parent, instead of rerunning review and fix rounds.
Make every halt's way forward name the verb that serves the run's recipe.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - halt-drops-full-log-path (class design, severity MEDIUM, open in rounds 1)
  - kept-round-report-skipped-gate (class design, severity MEDIUM, open in rounds 1)
  - no-work-skip-spawns-fixer-on-terminal (class scope, severity MEDIUM, open in rounds 1)
  - unjudged-halt-contradictory-resume (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
