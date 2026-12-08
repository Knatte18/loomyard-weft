## Goal

```markdown
Imported from [issue #410](https://github.com/Knatte18/loomyard/issues/410).

Seen: a Sketch for splitting one C# project into eight, whose record requires every move to be mechanical (git mv plus a mapping-table tool), was split by raddle into five serial tasks: tool and settings, base projects, upper projects, tests part 1, tests part 2. Each task runs alone, so the project pays five full run overheads (Discussion or Plan, reviews, drift, PR review, landing) for work that one tool run per phase does. The operator merged them down by hand to three; this is the usual outcome with raddle, which consistently files too many and too small tasks.

Idea: raddle should prefer fewer, larger tasks, as the board policy already says (fewer and larger tasks; bundle work on the same packages). In particular: (1) serial parts that must each run alone and touch the same packages are merged unless a part is too large for one run; (2) mechanical or scripted work is never split by step count; (3) the proposal states the run count and the per-run overhead so the approver sees the cost; (4) a default upper bound on parts, raised only with a stated reason.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - stencil-package-cut-unranked-against-mechanical-work (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
