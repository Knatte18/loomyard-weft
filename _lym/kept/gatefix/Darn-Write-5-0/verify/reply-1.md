# Gate fix reply

Fixed, in one `fix:` commit:

- `TestSeamMarkers_ReflectiveTestsAreMarked` (envkit): added the `GoalApprovalDeps` and `GoalApprovalEnv` `//lym:seam` markers
  to the tests in `envkit_test.go`, `wire_seams_test.go` and `wiring_darn_test.go` that it named.
- `TestDobbyRunCells_ReadsTheRunsFromDisk`, `TestDobbyRunCells_ResolvesTheChildPairAgainInEachRunShedSpell`
  and the `TestOverviewRunCells` cases (`internal/battencli/overview_test.go`):
  moved the expected stage numbers up by one, since the Goal-Approval row takes a number ahead of them.
  The expected values stay exact, so no check is loosened.

Left: nothing from the report.

`lym gate test --gate darn-write` then reported no failed test.
It noted that it does not run `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (`cmd/lym`), which the report does not list,
and I did not run it.
