# Verify fix 1

Commit `1b49a381e`. Both listed failures are fixed, and one more that the report did not list.

- `cmd/lym.TestCLIForm_EveryCommand`: the `lym gate farm start` Long text is shortened.
  The package doc (`internal/gatecli/farmdoc.go`) already held the start script's detail and now also holds the repin facts.
- `internal/farmserve` (memory guard kill): the test helper `buildOf` read the whole `lym` binary into memory in each parallel test.
  It now streams the copy and appends to it.
  The cause is inferred from the code; no peak was measured.
  The package's tier1 run passes without a guard kill.
- Not listed: `cmd/lym.TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` failed on `internal/lymrelease`, whose new contract test uses `exec.Command`.
  The verify gate skips this guard. The package's `TestMain` now calls `gitkit.HermeticGitEnv()`.

Checked with `lym gate test --tier 1` over `internal/farmserve`, `cmd/lym`, `internal/lymrelease` and `internal/gatecli`: 0 failed, and comment lint is clean.
Some tests skipped on the farm ran on this machine; `TestNextestJUnitContract` did not run anywhere, since cargo is not on PATH.
