---
round: 2
focus:
  - "Where the logged-in Claude account is seeded for tests (`internal/battencli/testmain_integration_test.go` `seedAccountHome`, `internal/loomcli/smoke_helpers_test.go` `loggedInAccountEnv`): is the directory and credentials file creation done in one place under `internal/testkit/`, and does either package still carry its own copy?"
  - "The names `.claude-account1` and `.credentials.json` across `internal/battencli` and `internal/loomcli` test files: does any literal of either remain outside one named constant declaration?"
  - "`TestMain` in `internal/battencli/testmain_integration_test.go`: on every early-exit path after `gitkit.HermeticGitEnv` has made the process run directory, is the directory removed before `os.Exit`, and is the failure reported?"
  - "Any new kit package under `internal/testkit/`: does it satisfy the repository's scans over testkit packages, such as import-set and doc rules in `internal/testkit/enforcement_test.go`?"
---

Focus names where to look; it does not cap severity.
