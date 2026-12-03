# battencli tests run on a home of their own with one Claude login

The `internal/battencli` tests that create a worktree on `auto` failed on a machine with no Claude login.
`CreateWorktree` refused with `no account number is registered on this machine`.
They passed only where the machine's real home held a `.claude-account<n>` directory with a login.

The test binary left `HOME` at the machine's real home.
`tmuxkit.Main` already points `XDG_STATE_HOME` at the process run directory,
so the account registry there starts empty and seeds itself from the account directories under `HOME` on its first read.
The registry therefore held the machine's own accounts, and the auto pick checked the machine's own logins.

`TestMain` in `internal/battencli/testmain_integration_test.go` now creates a home under the process run directory before any test runs, and points `HOME` at it.
That home holds `.claude-account1` with a credentials file.
The registry seeds account 1 from it, and a worktree made on `auto` runs on account 1 whatever the machine registers.
The home is removed with the run directory when the binary exits.

## Design decisions

- The home is seeded once for the whole test binary, not per test.
  A per-test `t.Setenv("HOME", ...)` would stop every worktree-creating test from running in parallel.
  Tests that set `HOME` themselves, such as `TestResolveWorktreeAccount_WritesOrRefusesTheRow`, still override it.
- No production code changes, so no test fails before this change and passes after it:
  on a machine with a login, every test passes with or without the change.
  The proof is the package passing on a machine whose user has no Claude login.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
