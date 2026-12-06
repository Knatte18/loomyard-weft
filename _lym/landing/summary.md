# Measure test time again, tier2 included, and rank packages to rewrite

Adds `docs/research/speed/test-time-remeasure-2026-12-06/`, a new measure of test time for every package under `internal/`, `cmd/` and `tools/` that holds tests.
It follows the method of `test-time-measure-2026-11-27`, which is out of date and left tier2 out.
The change is documents only: a report, two data files and one entry in `docs/research/README.md`.
No code changes.

## What the report holds

- Per package and tier: test time, wall time, slot wait, build share, the three slowest top-level tests,
  the top-level test count and the fixture builder calls, counted as `fabric-engine-redesign-2026-12` counts them.
  `internal/fabricengine` comes out at 24 tests and 64 builder calls, the figures that report gives, so the counting matches.
- The 1-minute load average at the start of each call, since other runs share the machine.
- The gate's fixed cost of a call, split by step with no test run.
  The median of wall less test time at tier1 is 0.79 s now, against 11.8 s on 2026-11-27.
  Building the `lym` binary adds about 3.1 s for packages whose tests use it.
- Why folding `internal/gatecli`'s and `internal/loomcli`'s slow tests (`fae477c70`) showed no gain.
  The report sets rig time against check time, and each package alone against beside other gate runs.
  Load from other work costs more: rigs are at most about a third of those tests' time even in their quickest runs,
  while the time added between a test's quickest and slowest run is 9 times that for `internal/gatecli` and 6 times for `internal/loomcli`.
- A ranked list of the packages worth a fabricengine-style rewrite, each with its time now and a target,
  then a separate list of what in the gate's fixed cost could be cut.

`calls.tsv` holds the data of every call and `packages.tsv` every package's row.

## Design decisions

- One call per package and tier, `lym gate test --wait --no-carry --host local --tier <n> ./<pkg> -- -count=1 -v`.
  `--host local` is added to the earlier method so tier2 calls stay on this machine rather than going to the farm.
- The ten packages with the largest summed wall time ran a second time at every tier they have; no other call repeated.
- The calls ran without `lym gate test`'s `--gate` flag, so tests marked `//lym:only` ran too,
  `internal/gatecli`'s dotnet farm test among them, which a run with `--gate` skips.
  The report names the rank entries that a run with `--gate` does not pay.
- "tier0", "tier1" and "tier2" are the repository's test levels, selected by `lym gate test --tier <n>`;
  "the gate's fixed cost" is what one `lym gate test` call costs beyond the package's own tests.
- The machine was shared throughout, at a 1-minute load average from 3 to 60.
  The report records the load per call and states that it predicts a call's time poorly;
  the same test ran 3.3 s in one run and 78.4 s in another.
  The rewrite targets are estimates, not measurements.

## To check by hand

- `internal/loomcli`'s quickest tier1 run: the report's tables give 25.2 s alone and 28.6 s beside other runs;
  check that every place that states its quickest tier1 run agrees with `calls.tsv`.
- The report ends with the rewrite list and then the fixed-cost cut list as its last section;
  check that every package in the rewrite table has a bullet below it,
  and that each cut-list item matches a step in the fixed-cost table.
- Rerun a few calls from the method, for example `lym gate test --wait --no-carry --host local --tier 1 ./internal/fabricengine -- -count=1 -v`,
  and compare against `calls.tsv`; times shift with the machine's load.

## Merge danger

**Door:** two-way
**Blast radius:** docs
