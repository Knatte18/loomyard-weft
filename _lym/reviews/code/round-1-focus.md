---
round: 1
focus:
  - "internal/battencli/testmain_integration_test.go `TestMain`: does `seedAccountHome` run after tmuxkit.Main has set XDG_STATE_HOME, so the registry seeds from the seeded HOME and not the machine's? The diff calls it before `tmuxkit.Main`, whose `setTempEnv` sets XDG_STATE_HOME; settle whether any read of the registry or HOME can happen between the two, and whether `lymtemp.MkdirTemp` resolves the same run directory `tmuxkit.Main` later uses."
  - "`seedAccountHome` and the account-pick code in internal/shuttleengine/claudeengine/accountpick.go: does a credentials file holding `{}` at `.claude-account1/.credentials.json` satisfy every check an auto worktree create makes, and does the registry's first-read seeding discover `.claude-account1` under the new HOME? Compare with how internal/battencli/accountpick_integration_test.go seeds its own accounts."
  - "Tests in internal/battencli that set HOME or XDG_STATE_HOME themselves, or spawn subprocesses (git, tmux, lym): do they still see the intended HOME, and does the new HOME break any test that relied on the real home (git config, ssh, tmux, credentials)? Does it hold on Windows, where HOME is not the home variable?"
  - "The `Root-Cause:` trailer on b7a657d2c against the diff, and the commit and header comments for claims the diff does not bear out. The Sketch says no production code changes and no red-first test exists; settle that the diff touches the test binary's setup only."
---

Round 1 focus for a one-file diff that changes the test binary's setup in `internal/battencli`.
The answer key is the decision record's Goal and its parent entry, which says the fix is the package's own `TestMain` and that no production code changes.
