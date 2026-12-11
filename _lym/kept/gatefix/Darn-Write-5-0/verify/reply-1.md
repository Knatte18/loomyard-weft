# Gate fix reply

## Fixed

- `TestWait_UsageLimitSwitchRelaunchesInTheRun/AnIdleTentedSessionNearItsHeldLoginsExpiryIsRestartedOnALoginRenewedAhead` (accountrelaunch_test.go:685)
  and `.../ATentedSessionWhoseLoginIsNotRenewedAheadKeepsRunningAndIsNoticedToNobody` (accountrelaunch_test.go:712).
  Both rows seed `STOP:held` with no output file.
  The run already sends a hold notice for a turn like that, before any renewal ahead of the login's expiry runs.
  The rows required no notices at all.
  They now require no `[tenter]` notice, the prefix every login and tenter notice uses, which matches the other tenter rows.
  That keeps what the rows are meant to check: the renewal ahead sends no login notice.
  Commit `f8e83507e` adds `Loosened-Check` trailers for both rows.
  `lym gate test ./internal/shuttleengine -- -run TestWait_UsageLimitSwitchRelaunchesInTheRun` passes.

## Left alone (not in the report and not caused by this fix)

- `internal/shuttleengine/claudeengine` `TestClaude_ShowAccounts` (accountverbs_test.go:602) fails in `lym gate test --gate darn-write`,
  in rows such as `AnAccountNoListedLetterMapsToIsMarkedAsNotTheHubs` and `AWorktreeWithNoRowAndNoSettingShowsNoRow`.
  `ShowAccounts()` prints a `login: not known when it needs a new login` line that the expected output lacks.
  It does not appear in verify-1.log, and this fix changed only test assertions in `internal/shuttleengine`.
  The login line probably comes from the commit that shows when each account's login runs out.
