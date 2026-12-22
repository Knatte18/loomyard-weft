verdict: fixed

## Parent changes

## Fixes

- a4e620be6 — `internal/gitrepo/gogit_test.go`: the idle-store step called `newStandaloneRepo`, which the rig's `NewRigRepoHandle` replaced, so the test package did not compile; the step now calls the rig.
- 91a940abc — `internal/gitrepo/gogit_test.go`: the merged tests held 391 fixture builder calls against the cap of 390; the stale-index step now takes its commit from `CommitFile` instead of a redundant `RevParse`. The cap is unchanged.
- e4fdb6f9e — `internal/fabriccli/pushsyncstatus_integration_test.go`: the merged tests held 293 fixture builder calls against the cap of 292; the bypass push step now takes its records commit from `CommitFile` instead of a redundant `RevParse`. The cap is unchanged.
