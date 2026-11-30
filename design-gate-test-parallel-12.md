# Run more tests of a package at once in tier1 and tier2

`gate-test-parallel-12` · Task · enhancement, gate · running · Code-Burler-Review

## Seen

`docs/research/gate-cpu-study.md` (2026-11-30) ran one tier1 package set (`fabricengine`, `loomcli`, `reedcli`, `webstercli`, `pairteardown`) six times.
With `-parallel=12` both runs (74 and 98 s) beat both runs without it (121 and 112 s), about a 26 % cut; the spread within each pair is large.
`GOMAXPROCS=4` since 11-29 also caps how many tests of a package run at once, since `-parallel` defaults to it.
Applied to the 54 slot-hours of tier1 runs holding `fabricengine` over 11-26 to 11-30, that is up to about 14 slot-hours.

## Idea

Add `-parallel=12` to the tier1 and tier2 commands in the hub's gate config.
Check first: flaky tests under more parallelism, tier2 on its own, and the effect on gate runs beside it, since total CPU per run was not measured.
