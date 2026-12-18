## Fixed

- PATTERN.md headroom: `PATTERN.md` is now 15585 bytes, under the cut the report named.
  I tightened the test-speed, test-stand-ins, test-isolation and test-only-code entries.
- The first trim left the `PATTERN-test-isolation` rule text at 293 characters, over the 280 cap that `TestOverview_RealFilePassesCheck` enforces.
  I dropped the `lymdirs` clause from the entry; `pattern/PATTERN-test-isolation.md` already states it.
  `lym gate test --gate darn-write ./internal/pattern` now passes.

## Left, not listed in the report (the headroom failure stopped every test from running)

The full `lym gate test --gate darn-write` run showed two failures I did not chase:

- `internal/testkit` `TestEnforcement_TestmainClosureReachesNoDirectoryNames/internal/proc`:
  the `*_windows.go` files of `internal/proc` import `golang.org/x/sys/windows`, which is outside the allowlist.
- `internal/testkit/lymbin` rose past its cost baseline: 20 processes against a baseline of 8, and 12 git calls against 0.

I ran that full gate once, before the second commit, so it did not see my last edit.
Neither failure touches `PATTERN.md`, so my edits did not cause them.
The cold fixer's rules forbid changing a baseline or the enforcement list without a decision.
