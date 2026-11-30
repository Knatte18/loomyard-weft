# Run up to 12 tests of a package at once in tier1

tier1 test runs now pass `-parallel=12` to `go test`, through `GOFLAGS` in the hub's gate config:
`-trimpath -p={parallel} -timeout=20m -parallel=12`.
With `GOMAXPROCS=4`, `-parallel` defaulted to 4, which capped how many parallel tests of one package ran at once.
`internal/fabricengine` sets tier1's wall, and its parallel tests are what gain.

This branch adds the measurements behind the change as `docs/research/speed/gate-test-parallel-2026-11-30.md`.
The config edit itself is in the hub's config store, not in this diff.

## Measurements

Seven runs at `d193c1ae0`, one at a time, all passing with no failed test:

- tier1 over `fabricengine`, `loomcli`, `reedcli`, `webstercli` and `pairteardown` with the flag took 64, 82 and 83 s.
  The same set took 121 and 112 s without it in `docs/research/gate-cpu-study.md`.
  `fabricengine` took 60 to 78 s, against 105 and 115 s there.
- tier2 over its packages took 88 and 84 s with the flag and 80 and 89 s without it.
  `loomcli`'s smoke tests set its wall either way.

## Design decisions

- **tier2 keeps its flags.**
  The flag sped up `reedengine` and `reedcli` but not tier2's wall,
  so it would add CPU and flake risk to tier2 for no gain.
  The report says when to measure it again.
- **Total CPU per run was not measured.**
  The report states it as an open risk, with a second tier1 run beside it in the other slot as the case to watch.

## Merge danger

**Door:** two-way
**Blast radius:** docs
