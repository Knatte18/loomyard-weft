## Goal

```markdown
## Goal

`lym gate report` lists the slowest tests per tier, each with its package, elapsed seconds and the host it ran on,
read from the go-json output the gate's tier runs already record, newest whole-tree run per package.
A run cutting test time then starts from that list, as the fabricengine cut started from its slowest tests.

It also lists each tier run's own figures, its tier, host, wall seconds and CPU seconds,
so a whole-tree timing such as `docs/research/bench-tier-times-neve-septim.md` reads tier 1 and tier 2 per host from the verb alone
(finding 1 of that report: the report today gives no tier, wall or CPU seconds per run, and reading the run records in place of the verb is ruled out since `98be4f72a`).

## Limits

- Read only what the tier runs record now; add no new measuring run.
  Where a run record lacks a figure, record it at the tier run and say so in the change description.
- Fold the proof into an existing gate report test as rows; add no test function.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - slowest-tests-tool-skipped-package-counted-whole (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
