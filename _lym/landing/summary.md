# Measure the test-speed changes again, before and after back to back

Adds a research report, `docs/research/speed/test-speed-remeasure-2026-12-07/report.md`, with its data in `calls.tsv` beside it and an entry in `docs/research/README.md`.
No code changes.

Each test-speed change measured its own before and after while other work shared the machine,
and the spread between two runs of one side was wider than the difference between the sides.
This report measures every package those changes touched again, with the two sides run back to back so both meet the same load.

## What the report holds

- Before is `2e995d350`, the commit just before the first test-speed landing (`12bd72102`); after is `741be8244`.
- Two pairs of calls per package at the first integration level, and two more at the second for the five packages whose change measured it.
  `internal/configsync` has only unit-level tests, so its pairs ran there.
  `internal/loomcore` is new in the window and has no before side, so it was not measured.
- One row per call: package, side, level, pair, test time, wall time and the 1-minute load before the call.
- Per package and level, the change of the mean against the spread within each side, and whether the package meets the target the 2026-12-06 study set it.

## Findings

- The load was 2.9 to 14.0 over all 80 calls, and the two calls of a pair met loads at most 3.4 apart.
- 15 of the 19 package and level rows show a cut wider than the spread within each side.
  `internal/configsync` went from 7.9 and 8.8 s to 0.7 and 0.7 s, `internal/hubreconcile` from 9.1 and 8.5 s to 1.7 and 1.8 s,
  `internal/fabriccli` from 20.5 and 20.0 s to 11.1 and 11.0 s,
  `internal/reedengine` and `internal/reedcli` at the second level from 17.8 to 19.4 s to 5.8 to 6.8 s.
- Still above target:
  `internal/gatecli`, 34.1 and 35.0 s against 20 s at the first level (45.1 and 44.3 s before) and 38.1 and 51.4 s against 30 s at the second (63.7 and 57.6 s before);
  `internal/loomcli` at the first level, 25.9 and 28.7 s against 15 s, no change from 25.1 and 25.0 s before.
- What those two spend their time on, as the base for a follow-up:
  for `internal/gatecli`, its farm tests, with `TestFarmFlowsOnOneLiveFarm` alone at 29 to 51 s;
  for `internal/loomcli`, `TestParentPush_PlainRunsOnThePrime` at 20 to 21 s,
  14 to 15 s of it in two steps that run after the board's origin is made to refuse pushes.
- `internal/reedcli`'s first-level time rose from 2.2 to 4.4 s because one test moved there from the second level.
- The targets are judged at this low load; under the loads of the 2026-12-06 study, up to 60,
  the packages that meet theirs by a small margin may miss them.

## Design decisions

- The calls ran without a gate key, so tests that only the upkeep run holds, such as `internal/gatecli`'s .NET farm test, ran on both sides.
  Both sides ran under the same installed binary, so the call's own steps were the same for both.
- Pairs alternated their order, before then after and then after then before, so a drift in load falls on both sides.
- Four calls failed: three in `internal/gatecli`'s .NET tests on both sides, and one temporary-directory cleanup in `internal/reedcli`.
  Each was run once more, and the report lists the failed calls but leaves them out of the means.
- The after side holds every commit in the window, including ones that are not test-speed changes, so a change is the package's whole change between the two commits.

## Merge danger

**Door:** two-way
**Blast radius:** docs
