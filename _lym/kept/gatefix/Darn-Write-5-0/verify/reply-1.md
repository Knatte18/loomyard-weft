Fixed every failure the report lists. `lym gate test --gate darn-write` then exited 0, and `lym loom lint-comments` passed.

- `TestCompute_ReadsBattenStatusesOnlyOverEachRunsSpan` (both subtests), fixed in `3b0b07c1c`.
  `Compute` now reads the settle records at a run's batten commit, and the fake repository counted every file read per commit.
  The test now counts reads of the run's status file only, which is the bound its doc comment states; the wanted counts are unchanged.
  The commit carries a `Loosened-Check:` trailer for this.
  Product code is unchanged, since the report's settle tallies need that read.
- `TestCLIForm_EveryCommand` (`lym board upsert` Long over the byte cap), fixed in `78d3c0274`.
  Shortened the `parked` / `triage_skip` help line; `internal/boardcli/doc.go` already describes both fields.
