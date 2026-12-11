verdict: fixed

## Parent changes

## Fixes

- `531bf3eae` fixes `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain`: `internal/parentlock/processalive_linux_test.go` spawns `sleep` through `exec.Command`, which the guard counted as a git spawn. The file now has a file-level `allowedNonHermetic` entry saying it spawns a non-git process, following the `internal/creelengine/peer_linux_test.go` entry. The test passes in tier2.
