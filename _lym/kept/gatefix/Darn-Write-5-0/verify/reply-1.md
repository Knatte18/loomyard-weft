Fixed: every failure in the report; `lym gate test --gate darn-write` now passes.

- The `TestGateTest_GreenCarry` steps and the `TestGateTest_CardScope` watch step failed because the scopes fixture's `removeGreen` cleared only the worktree green record.
  The hub green record, new in the last commit, carried passes from one step into the next.
  `removeGreen` now removes the hub record too (`internal/gatecli/scopes_integration_test.go`).
- The watch step's prime call stands on the tree the pair's first call passed, so the hub record rightly carried its guard step.
  The step now calls `removeGreen` before that call, keeping its assertion unchanged.
- `reused_from` listed one pass twice, once from the worktree record and once from the hub record.
  `runsCovering` in `internal/gatecli/green.go` now lists each log once.

Left: nothing.
