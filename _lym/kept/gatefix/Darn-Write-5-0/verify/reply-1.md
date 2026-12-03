Fixed every failure; none left. `lym gate test --gate darn-write` exits 0 and the worktree is clean.

- Wrapped and over-long comment lines listed in the report: rewrapped at sentence and clause boundaries (commit `8db89a48e`; the lines in `placeaccount_integration_test.go` are in `8bd54c20b`).
- `TestSetPlaceAccount_PrimeMovesTheOrchAndKeepsTheTasksAccount` (surfaced by the re-run, once tests ran): the config write's sync tried to fork the detached push, which a test binary refuses.
  The test now sets `FABRIC_SKIP_PUSH=1`; its assertions are unchanged (commit `8bd54c20b`).
