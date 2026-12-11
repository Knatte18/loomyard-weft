verdict: fixed

## Parent changes

## Fixes

- 52643c367 — `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` failed because `internal/tenting/agentpolicy_test.go` contains `exec.Command`, which runs `go list -m` to find the tenter module's directory, not git. Added a file entry for that test to `allowedNonHermetic` in `cmd/lym/hermeticenv_test.go`, as the repository's other non-git spawns have. The guard passes in tier 2.
- No commit for the second failure, `internal/areacli` `TestArea/AHostAttachRunsItsClientUnderTheArea` (verify-5.log, `area_test.go:1404: the orphans [1565481] of the detach command outlived the attach`). The branch changes no code that test runs: its only non-test change is the package doc comment in `internal/tenting/tenting.go`. Rerunning the subtest alone with `lym gate test --tier 2 ./internal/areacli -- -run 'TestArea/AHostAttachRunsItsClientUnderTheArea'` passed on this machine (`--- PASS ... (5.32s)`). The orphan check matches `sleep 617` against every process on the machine through `running` in `internal/areacli/area_test.go`, so a `sleep 617` from another concurrent run of the same test can trip it. The cause is in that test's isolation, outside this branch, and finalize mode fixes no unrelated test.
