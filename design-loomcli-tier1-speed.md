# Cut internal/loomcli tier1 test time to its 15 s target

`loomcli-tier1-speed` · Task · enhancement, loom, testkit · running · Code-Burler-Review

## What was seen

`docs/research/speed/test-speed-remeasure-2026-12-07/report.md` measured `internal/loomcli` at tier1
at 25.1 and 25.0 s before the test-speed changes and 25.9 and 28.7 s after, against a target of 15 s:
the earlier cut (`7a25dac71`) lowered its tier2 time but not its tier1 time.

## Work

- Find where `internal/loomcli`'s tier1 tests spend their time: per test, rig setup against the run itself.
- Cut it as `internal/fabricengine` was cut: move the decisions tier1 tests drive through live rigs into I/O-free code tested as tier0 rows,
  share one rig across the tests that need one, and keep only a few broad tests for what a live rig alone shows.
- Measure on the final commit with `lym gate test --wait --no-carry --host local --tier 1 ./internal/loomcli -- -count=1 -v`,
  two runs against the base and two after, back to back, and give both in the change description.
