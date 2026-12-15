# Remove login-replaced deaths and ahead-of-expiry session restarts

A Claude session inside tenter runs on a stand-in login that expires a year ahead,
and tenter reads the account's real login at each request.
The shipped agent policy holds no login file read-only.
tenter therefore never ends a session over a renewed login,
and no session holds a token whose expiry a restart has to get ahead of.
This change removes the code that handled those two cases.

## What changes

- The login-replaced death cause is gone:
  - `internal/shuttleengine/loginreplaced.go`, with `DeathCauseLoginReplaced`, `ErrAgentDiedOnLoginReplaced` and `LoginFileReader`;
  - `internal/tenting/replacedline.go`, with `EndedOnReplacedPath`;
  - the Claude engine's `LoginFile`;
  - the wraps of the error in `internal/shedadapters/bouncerdied.go` and `multillm.go`.
- `Result.DeathCause` is now `api-error` or empty. `Wait` sets it from the API-error stall alone.
- The restart ahead of a login's expiry is gone:
  - `restartAheadOfLoginExpiry` and `restartIdleSession`, so `Wait` calls `restartOnTentingChange` directly;
  - the relaunch kind and first-turn line that restart used;
  - `HeldLoginExpiry` and `RenewLoginAhead` on `LoginRenewer` and the Claude engine.
- `login-held.json` in a run's directory keeps only the token's digest.
- The package docs of `shuttleengine`, `claudeengine`, `shedadapters`, `tenting` and `dobbyengine` follow.

## Design decisions

- `restartAfterLoginFailure` stays.
  When the real login lapses, a tented session's turn still ends on a failed login,
  and the run then renews the login from outside the tent and resumes the session.
- Renewal of the real login ahead of its expiry stays with the prime's dobby, through `RenewDueLogins`.
- The digest in `login-held.json` stays, since a renewal after a repeated failure compares the refused token with it.
  A record an older build wrote may still hold `expiresAt`, which is ignored.
- The renewal tests keep the case of a token another renewer stored while this one waited for the lock.
  It moved from the removed `TestClaude_RenewLoginAhead` to `TestClaude_RenewLogin`.
- `docs/research/claude/token-refresh-margin-2026-12-11.md` still names `loginrestart.go` as a renewer.
  It records one reading of the code at its commit, and its open question still applies to the dobby's renewal.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine

A mistake would show in how a waiting run restarts a tented session or reports why a session died.
