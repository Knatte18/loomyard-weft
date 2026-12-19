# Gate fixer reply

## Fixed

- `TestHermeticGitEnv_GitSpawningPackagesHaveTestMain`: `tools/deploy` spawns git without a hermetic git environment.
  The existing `TestMain` in `tools/deploy/testmain_test.go` now calls `gitkit.HermeticGitEnv()`.
  Committed as `fix: run tools/deploy tests under the hermetic git environment`.

## Left

- Nothing.

## Checks

- `lym gate test --gate darn-guards`: passed.
- `lym gate test --gate darn-write`: passed.
- `lym loom lint-comments --base 255c945f48646f30b8c6296984d00b969416bd0a`: `ok`.
