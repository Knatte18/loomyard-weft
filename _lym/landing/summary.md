# Retire the login-replaced death and ahead-of-expiry restarts

A confined Claude session runs on a config dir with a stand-in login, and tenter reads the real login at each request.
The shipped agent policy holds no login file read-only any more, and lym refuses a policy that declares `account_dir` without `login_file`.
tenter therefore never ends a session over a renewed login, and a confined session holds a stand-in that expires a year ahead.
The code that acted on those two cases has nothing left to act on, and this change removes it.

## What changes

- `shuttleengine`: removes `loginreplaced.go` whole.
  That drops `DeathCauseLoginReplaced`, `ErrAgentDiedOnLoginReplaced`, `LoginFileReader` and `Run.endedOnLoginReplaced`.
  `finalize` in `wait.go` now sets `Result.DeathCause` and `Result.APIError` straight from `apiErrorStallBeforeDeath`, so an API-error stall is the only death cause left.
- `shuttleengine/loginrestart.go`: removes `restartAheadOfLoginExpiry`, `restartIdleSession`, `loginRenewAhead`, `loginAheadLine`, `relaunchLoginAhead` and the `loginWatch` fields behind them.
  `Wait` calls `restartOnTentingChange` directly.
  `restartAfterLoginFailure` stays: it still renews a lapsed real login from outside the tent.
  The ahead-of-expiry renewal of the real login stays with the dobby's `RenewDueLogins`.
- `LoginRenewer` shrinks to `RenewLogin`.
  `HeldLoginExpiry` and `RenewLoginAhead` go, along with their `claudeengine` implementations and `LoginFile`.
- `claudeengine/loginrenew.go`: the held-login record `login-held.json` keeps only the token digest.
  The `ExpiresAt` field is gone, and `renewalAccount` no longer returns a `confined` flag.
  A record written earlier with an `expiresAt` field still reads, since the field is ignored.
- `shedadapters`: `judgeDiedError` in `bouncerdied.go` and `diedError` in `multillm.go` no longer wrap `ErrAgentDiedOnLoginReplaced`.
- `tenting`: removes `replacedline.go` and `EndedOnReplacedPath`.
- `dobbyengine`: the `doc.go` text and the `loginRenewAhead` comment in `logins.go` now say that tenter reads the real login at each request, so a running tented session goes on with the token the keep stored.
- Package docs and tests for the removed paths are removed or reworded to match.
  `grep` finds no remaining reference to a removed symbol.

## Design decisions

- `restartAfterLoginFailure` is kept, not removed.
  A session whose account's real login lapsed still ends its turns on a failed login, and only a renewal from outside the tent recovers it.
- Result consumers needed no new handling:
  a died run that is not an API-error stall now carries an empty `DeathCause`, as any other death did.

## To check by hand

- No regression check ran and the integration suite was not run for this change.
  Run the `shuttleengine`, `shedadapters`, `claudeengine`, `tenting` and `dobbyengine` package tests.
- Confirm no operator-facing text or script still tells a user to run `lym loom resume` for a login-replaced death.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle

The change reaches `shuttleengine` with its `claudeengine`, plus `shedadapters` and `tenting`; `dobbyengine` changes comments only.
