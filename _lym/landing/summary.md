# Measure the test-speed changes again, before and after back to back

Adds a research report, `docs/research/speed/test-speed-remeasure-2026-12-07/`, with its data in `calls.tsv`,
and indexes it in `docs/research/README.md`.
No code changes.

The earlier test-speed changes each measured their own before and after on a heavily shared machine,
where two runs of one side differed by more than the two sides did.
This report runs each package's before (`2e995d350`) and after (`741be8244`) back to back,
so both sides meet the same load, to show which packages need further work.

## Findings

- 15 of the 19 package and level rows show a cut wider than the spread within each side.
- `internal/gatecli` still misses its targets: 34.1 and 35.0 s against 20 s at level 1,
  and 38.1 and 51.4 s against 30 s at level 2.
- `internal/loomcli` still misses at level 1: 25.9 and 28.7 s against 15 s, with 25.1 and 25.0 s before.
- `internal/reedcli` rose from 2.2 to 4.4 s at level 1 because a smoke test moved there from level 2.

## Reading the figures

- A level is the number a test passes to `tiergate.Require`.
- Each side has two runs per package and level, so the spread estimate is narrow.
- The after side holds every commit between the two, so a package's change includes work other than test speed.
- `internal/configsync` was measured at level 0, where its tests are.
  `internal/loomcore` has no before side and was not measured.
- Four calls failed and were run again. The report lists each failure and leaves it out of the means.

## To check by hand

- The account of `TestParentPush_PlainRunsOnThePrime` under `internal/loomcli, tier1` in `report.md`
  was corrected after it miscounted the test's steps and misplaced its two slow ones.
  It now says 12 steps, the slow ones being the step that makes the board's origin refuse pushes and the step after it.
  Check it against `internal/loomcli/parentpush_integration_test.go` before basing further work on it.

## Merge danger

**Door:** two-way
**Blast radius:** docs
