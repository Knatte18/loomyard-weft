# Run up to 12 tests of a package at once in tier1 and tier2

tier1 and tier2 test runs now pass `-parallel=12` to `go test`, through `GOFLAGS` in the hub's test config.
With `GOMAXPROCS=4`, `-parallel` defaults to 4, which caps how many parallel tests of one package run at once.
`internal/fabricengine` sets tier1's wall time, and its parallel tests are what gain.

The diff holds only the measurements behind the change, `docs/research/speed/gate-test-parallel-2026-11-30.md`,
and its line in `docs/research/README.md`.
The config edit is already applied and is not in this diff, so reverting the landing commit does not undo it:

- tier1: `-trimpath -p={parallel} -timeout=20m -parallel=12`
- tier2: `-trimpath -p={parallel} -parallel=12`

## Measurements

Seven runs at `d193c1ae0`, one at a time, all passed with no failed test.

- tier1 over `fabricengine`, `loomcli`, `reedcli`, `webstercli` and `pairteardown` with the flag took 64, 82 and 83 s.
  The same set took 121 and 112 s without it in `docs/research/gate-cpu-study.md`.
  `fabricengine` took 60 to 78 s, against 105 and 115 s there.
- No tier1 run here went without the flag, so the gain is not measured on one tree.
  The study's two runs without it were at an earlier tree,
  with 2 081 tests passed and 565 skipped against 2 088 and 569 here.
  They passed `-debug-actiongraph=<file>`.
- Load differed on both sides, which limits the comparison.
  Of the tier1 runs here only the 64 s run was alone;
  the 82 s run had tier0 runs beside it for 35 and 3 s, and the 83 s run a tier0 run for 47 s and a tier1 run for 36 s.
  The study's 121 s run had a tier1 run beside it for 120 s,
  and its 112 s run a tier1 run for 56 s and a tier0 run for 52 s.
  Every tier2 run here had other test runs beside it.
- tier2 over every package with tier2 tests took 88 and 84 s with the flag and 80 and 89 s without it.
  `loomcli`'s smoke tests set its wall time either way.

## Design decisions

- **A tier takes the flag unless a run shows a failure the flag causes.**
  tier2 therefore takes it without a measured gain in its wall time, though `reedengine` and `reedcli` ran faster.
- **A rare flake is not ruled out.**
  Only five of the seven runs had the flag, and a flake rarer than one in five runs would likely not show in them.
- **Total CPU per run was not measured.**
  The cost to a run in the other slot is unknown, and two tier1 runs of `fabricengine` side by side is the case to watch.

## To check by hand

- tier2's flag was once withheld although no run with it failed.
  Check that tier2's `GOFLAGS` in the hub's test config matches `## Change` in
  `docs/research/speed/gate-test-parallel-2026-11-30.md`.
- The measured runs passed `-parallel=12` as a `go test` argument; none took it from `GOFLAGS` as the config now does.
- tier1 was measured over the five packages above, not over all its packages.

## Merge danger

**Door:** two-way
**Blast radius:** docs
