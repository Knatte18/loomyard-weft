verdict: fixed

## Parent changes

## Fixes

- `bf6728333` fixes `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` in `cmd/lym`. The new `internal/areaengine/restrict_linux_test.go` starts its own test binary through `exec.Command`, and the guard counts that token as a git spawn. The commit adds a file-level `allowedNonHermetic` entry for that file, as the existing `internal/creelengine/peer_linux_test.go` entry does for the same pattern. The test passes in tier2.
