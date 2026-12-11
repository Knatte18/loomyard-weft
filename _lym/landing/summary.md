# Rank where darn and arras runs still lose time

Adds the study `docs/research/run-time-savings-study.md` and lists it in the research index under speed.
The study reads one week of landed darn runs (334 runs, 2026-12-05 to 2026-12-11) and two weeks of arras runs (10 runs).
Its sources are the timing, cost and fixer reports, the archived run records, the per-run test records and the code.
No run, trial or bench was made.

## What it finds

A landed darn run takes a median of 34 minutes of active time, 41 on average.
The study ranks each place by minutes saved per run, counted over 48 landings a day:

1. **Finalize fails on repository-wide guard tests the writer's check never runs.**
   Finalize's first test call failed for 150 of 281 runs.
   In 79 runs the only failures were in `cmd/lym` and `internal/pattern`, led by `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
   Those guards are held for `parent-align` and `finalize`, and the writer's keys test only the changed packages.
   Running them in the writer's keys saves about 1.8 minutes a run.
2. **Finalize runs its integration and tmux tests over the whole tree on every call.**
   511 of 565 calls did, at 2.0 calls a run.
   Narrowing them to the diff and its dependents, as the unit tests already are, saves 0.4 to 3.3 minutes a run.
   The figure depends on whether the run reaches the farm machine.
3. **A full second Code-Review round follows each continued BLOCKING escalation.**
   This happened in 106 runs.
   A targeted check of the fix would save up to 1.5 minutes a run.
   31 of those second rounds raised a BLOCKING finding, so they should be read first.
4. **Describe runs alone before Finalize.**
   Running it beside Finalize's unlocked merge and pre-check saves about 1.0 minute a run.
5. **Recurring flaky failures in the landing test run**, led by `TestArea` and `TestRunnerMode`, cost 0.5 to 1 minute a run.
   This estimate is rough.

Ranks 6 to 8 are too small to act on alone, or are already covered by an earlier study.
Idle time between rows, agent start-up and the lock queue each hold seconds a run.
The arras plan rounds keep catching BLOCKING findings, and arras now lands under one run a day.
The study files no arras proposal.

## Design decisions

- The report sits at the default path, since none was named, and its preamble is `open`.
- Each proposal ranked worth doing, ranks 1 to 5, is filed as its own follow-up note:
  `writer-gate-runs-guards`, `finalize-narrow-tiers`, `code-round2-verify-fix`, `describe-beside-finalize` and
  `finalize-recurring-flakes`.
- Savings are estimates from medians in the records, not measured before-and-after figures.
  Each one states its basis and whether it is rough.

## Merge danger

**Door:** two-way
**Blast radius:** docs
