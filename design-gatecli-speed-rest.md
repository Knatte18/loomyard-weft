# Cut internal/gatecli tier1 and tier2 test time to their targets

`gatecli-speed-rest` · Task · enhancement, gate, farm, testkit · running · Code-Burler-Review

## What was seen

`docs/research/speed/test-speed-remeasure-2026-12-07/report.md` measured `internal/gatecli`
at 34.1 and 35.0 s at tier1 against a target of 20 s, and 38.1 and 51.4 s at tier2 against 30 s,
after three cuts (`84d4f84c1`, `e7e532502`, `741be8244`).
Those calls ran without `--gate`, so upkeep-only tests such as `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` ran too.

## Work

- Find where `internal/gatecli`'s tier1 and tier2 tests spend their time, per test, with and without `--gate`,
  and say which of the time is upkeep-only tests that a run's gate never runs.
- Cut the rest: move decisions still driven through live hubs or a local live farm into `gatecore` or `farmcore` tier0 rows,
  share rigs and built binaries across tests, and keep only a few broad tests for what a live rig alone shows.
- Use no remote gate farm: every call runs with `--host local`, and the tests' own local farms stay as they are.
- Measure on the final commit with `lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`,
  for tiers 1 and 2, two runs against the base and two after, back to back, and give both in the change description.
