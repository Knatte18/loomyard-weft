# Renew tented logins ahead of expiry and show time left to re-login

A session inside tenter that renews its access token in memory cannot store the result.
By then it may have rotated the refresh token in the account's `.credentials.json`,
and only an operator `/login` recovers the account.
Until now a tented session's login was renewed only after an authentication failure,
and a waiting process that itself runs inside a tent could not renew it at all.
This change renews logins before the access token expires, from a process outside every tent,
and shows the operator how long each account has before it needs a new login.

## What changes

- **The prime's dobby keeps the hub's logins** (`internal/dobbyengine/logins.go`, wired in `internal/beamcli/dobbyprime.go`).
  At most once a minute, while `shuttle.tenting` is on, it renews the one account whose access token expires first within 15 minutes.
  It does so through the new `shuttleengine.LoginKeeper` capability, which `claudeengine` implements as `RenewDueLogins`:
  it runs `claude auth status` with `CLAUDE_CONFIG_DIR` set to that account's directory.
  It skips an account whose `refreshTokenExpiresAt` has passed, since only a new login renews it.
  An account whose renewal keeps failing is left alone for a back-off that doubles from a minute up to an hour.
  `RenewDueLogins` refuses to run inside a tent.
- **A waiting run renews its idle tented session ahead of expiry** (`internal/shuttleengine/loginrestart.go`).
  Each launch now records the digest and expiry of the token the session takes up, in the run directory's `login-held.json`.
  It replaces `login-resumed.json`, which recorded only the token a renewal after a failed login had accepted.
  Within 15 minutes of that expiry, with the session idle, the run calls `RenewLoginAhead`.
  It then resumes the session on the renewed login with its own first-turn line, as the tenting-switch restart does.
  `RenewLoginAhead` accepts a token that differs from the session's and outlasts the window, without running anything;
  so a waiting process inside a tent takes up the token the dobby stored.
  Outside a tent it runs the same Claude Code command itself.
  A failed renewal ahead of expiry is logged once per episode and posted to nobody, since the held token is still valid.
- **One lock per account directory.**
  Every renewal of a config directory, after a failed login or ahead of expiry, by the dobby or a waiting run,
  holds a lock under the machine-wide Claude account directory (`lymdirs.ClaudeLoginRenewalDirName`).
  It reads the credentials file again once it holds the lock, so two renewals never spend one refresh token.
  A Claude Code session that refreshes on its own takes no such lock.
- **Renewal after a failed login from inside a tent.**
  The dobby also picks an access token that has already expired, so a tented waiting process whose session failed its login
  finds a usable token the dobby stored; `RenewLogin` accepts it without running anything and the session resumes on it.
- **Time left until a new login**, read from `claudeAiOauth.refreshTokenExpiresAt`:
  - `lym claude account` prints a `login:` line per account;
  - the Bolt README's hub settings table gets a Re-login row naming each of the hub's accounts on the rendering machine;
  - the prime's dobby posts the orch one `[login]` line per account whose login runs out within two days, or ran out,
    naming `lym claude login` for it.
    The dobby's state file keeps the end each notice named, so a restarted dobby does not post it again,
    and a new login with a new end is noticed anew.
  - A credentials file that does not read, does not decode or lacks the field shows as not known, never as run out.
    On darwin, where the login lives in the keychain, it always shows as not known.

## Design decisions

- The renewal lead is 15 minutes for both the dobby and the waiting run.
  A tented waiting run checks every 30 s and the dobby at most once a minute,
  so the run's first check may come before the dobby's renewal; it then fails inside the tent and takes up the dobby's token at a later check.
- The dobby renews one account per minute, the soonest to expire, so one call runs at most one Claude Code process.
- The ahead-of-expiry restart yields to a tenting-switch restart, a pause, a gated boundary and a pending failed login.
- The Re-login row names accounts, which the README previously never did because it may be pushed to a public remote;
  it holds names and times only, no usage or addresses.

## To check by hand

- Whether `claude auth status` refreshes an access token that is still valid but expires within 15 minutes is not verified
  (`loginRenewAhead` in `internal/dobbyengine/logins.go` and `internal/shuttleengine/loginrestart.go`).
  If Claude Code only refreshes closer to expiry, each renewal near expiry fails and is retried:
  the dobby backs off from a minute, and a waiting run retries every 30–60 s, each a short Claude Code spawn,
  until the token enters Claude Code's own margin.
  Verify on a real account and tune the lead to that margin.
- On a real hub with `shuttle.tenting` on, let a tented session's token approach expiry while idle,
  and confirm the dobby renews it and the session resumes with the renewed-login line.
- Render the Bolt README and run `lym claude account` on a machine with registered accounts and confirm the re-login times read correctly.

## Merge danger

**Door:** two-way
**Blast radius:** hub

A fault reaches tented sessions' restarts, a new step and state field of the prime's dobby tick, and every Bolt README render,
which now reads the account overview.
