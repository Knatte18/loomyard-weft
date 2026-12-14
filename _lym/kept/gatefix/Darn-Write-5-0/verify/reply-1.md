# Gate fix reply

## Fixed

- `internal/tenting.TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree`:
  the package's `TestMain` did not call `gitkit.HermeticGitEnv()`,
  so building the hub failed on a machine with no git identity.
  It now does, in `internal/tenting/testmain_test.go`, committed as a `fix:` commit.

## Left

Nothing the report lists.

## Checks

- `lym gate test --gate darn-write`: exit 0, no failed tests.
- `lym gate test --tier 1 --host local ./internal/tenting`: all passed, none skipped.
- The repository guards for hermetic git, tmux isolation, tier purity and test-only code passed;
  the gate skips them.
- `lym loom lint-comments`: clean.

## Outside the report

A run of the whole `./cmd/lym` package at tier 1 on the farm was killed by the memory guard (4209 MB, limit 4096 MB).
It is not one of the listed failures, and I did not chase it.
