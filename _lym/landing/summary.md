# battencli tests: seed their own Claude account under a test home

On a machine that registers no Claude account, 13 `internal/battencli` tests that create a worktree on `auto` failed in `CreateWorktree` with `no account number is registered on this machine`.
The test binary left `HOME` at the machine's real home, so those tests read the real account directories and registry.
They passed only where the operator had registered an account.

The `internal/battencli` test binary now runs on a home of its own that holds Claude account 1 with a login.
A worktree made on `auto` runs on account 1 whatever the machine registers.
No production code changes.

## What changes

- `internal/testkit/accountkit` is new.
  `SeedLoggedInAccount(home)` makes `.claude-account1` under `home` and writes a credentials file there, which is all the account pick reads.
  `AccountDirName` and `CredentialsFileName` name the directory and the file.
- `internal/battencli/testmain_integration_test.go`: `TestMain` seeds a home under the process run directory and sets `HOME` to it, before any test reads an account.
  It exits with status 1 and removes the run directory when the seed fails.
  `tmuxkit.Main` already points the per-user state directory (`XDG_STATE_HOME`, or `LOCALAPPDATA` on Windows) at that run directory.
  The account registry there starts empty and seeds itself from `HOME` on its first read.
- Other test sites that built the same account directory and login by hand now use `accountkit`:
  `internal/battencli/accountpick_integration_test.go`, `internal/loomcli/smoke_helpers_test.go`,
  `internal/shuttleparity/seats_test.go` and `tools/tokencount/reads_test.go`.
  The `seats_test.go` diff is largely `gofmt` realigning the fixture map.

## Design decisions

- The fix lives in the test binary's setup, so no test can fail before the change and pass after it:
  on a machine with a login every test passes both before and after the change.
  The check is the package passing on a machine that registers no account, listed under "To check by hand".
- `accountkit` sits under `internal/testkit` with the other test helpers and is imported by test files only.

## To check by hand

- Run the `internal/battencli` tests on a machine or user that registers no Claude account, and confirm the 13 worktree-on-`auto` tests pass.
  This was not run here.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
