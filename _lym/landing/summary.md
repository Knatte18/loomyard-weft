# Renew tented Claude logins ahead of expiry; show time left to re-login

A Claude session inside tenter cannot write its account's `.credentials.json`.
Once the access token it holds nears expiry, Claude Code in that session renews the token in memory.
That renewal may rotate the refresh token the credentials file stores, and then only an operator `/login` recovers the account.
Until now a tented session's login was renewed only after a turn ended on `authentication_failed`,
and only when the process waiting on the run was itself outside every tent.

With this change the login is renewed before the session's own token runs out, and the session is resumed on the renewed one.
A process outside every tent, the prime's dobby, renews the logins that runs waited on from inside a tent cannot.
Each account's `claudeAiOauth.refreshTokenExpiresAt`, the moment it needs a new `/login`, is now shown,
and the orch is told once when an account has less than two days left.

## What changes

- **The token a session holds.** Each Claude launch records in the run directory's `login-held.json`
  the SHA-256 digest and the expiry of the access token the credentials file holds as the session starts.
  A file with no readable token drops an earlier record.
  The record replaces `login-resumed.json`, and the renewal after a failed login keeps writing the token it counts.
- **Renewal ahead of expiry** (`internal/shuttleengine/loginrestart.go`).
  `LoginRenewer` gains `HeldLoginExpiry` and `RenewLoginAhead`.
  A waiting run checks at most every 30 s whether its tented session's held token expires within 15 minutes (`loginRenewAhead`).
  When it does and the session is idle, it asks `RenewLoginAhead` for a token other than the session's that outlasts the window.
  It then resumes the session through the new `relaunchLoginAhead` kind, whose first turn says nothing else changed.
  A run a pause covers, one at a gated boundary, and one whose failed login is pending are left alone.
  A renewal that fails is logged once per episode and noticed to nobody, since the held token still holds; the next check tries again.
  Wait reaches it through `restartIdleSession`, which runs the tenting-switch restart first.
- **`Claude.RenewLoginAhead`** (`internal/shuttleengine/claudeengine/loginrenew.go`).
  A token in the credentials file other than the held one, valid past the window, counts with no command,
  so a token another process stored is taken up from inside a tent too.
  Otherwise, and only outside every tent, it runs `claude auth status` on the account's directory, as the failed-login renewal does,
  and judges the file it leaves the same way.
- **The dobby renews for tented waiters.** A new optional `shuttleengine.LoginKeeper` capability, `RenewDueLogins(due)`,
  runs `claude auth status` on each of the hub's accounts whose access token expires before `due`.
  It refuses inside a tent and skips a login whose `refreshTokenExpiresAt` has passed.
  The prime's dobby calls it at most once a minute with `due` 15 minutes ahead, only while `shuttle.tenting` is on
  (`internal/dobbyengine/logins.go`, wired by `hubLogins` in `internal/beamcli/dobbyprime.go`).
  A run waited on from inside a tent then finds the stored token, both for the renewal ahead of expiry and after a failed login.
- **Time left to re-login.** `AccountUsage` gains `LoginEndsAt`, read from `claudeAiOauth.refreshTokenExpiresAt`,
  and `LoginStep`, the `lym claude login <letter>` step for the account.
  A credentials file that does not read, does not decode or lacks the field reads as the zero time, which every view shows as not known, never as passed.
  - `lym claude account` shows a `login:` line under each account: the time left and the moment, `ran out` with the step, or not known.
  - The README's hub settings table gains a `Re-login` row naming each of the hub's accounts on the rendering machine
    with the time left as of the render and the moment (`internal/boardengine/beammodes.go`, read by `hubgeom.BeamModes`).
  - The prime's dobby posts the orch one `[login]` line per account whose login runs out within two days, or ran out,
    naming the account's `lym claude login` step.
    The dobby's state record keeps, under `logins`, the login end each notice named.
    A restarted dobby so posts no account twice, and a new login moves the end, so the account is noticed again once it nears that one.
    A failed post records nothing, so the next keep posts again.

## Design decisions

- **The session's own token decides, not the file's.** The waiting run compares against the token its session took up at launch,
  not the file's current `expiresAt`.
  A token another process stored after the launch does not reach a running tented session,
  so judging by the file would let the session's own token lapse and renew in memory.
- **Claude Code stays the only renewer.** As with the failed-login renewal, lym never makes the OAuth refresh-token grant itself;
  every renewal runs `claude auth status` and judges by the credentials file afterwards.
- **The dobby renews only while tenting is on.** A session outside tenter stores the logins it renews,
  so the dobby renewing for it would only add Claude Code runs.
- **The notice goes out regardless of tenting.** An account near its re-login needs the operator whatever the switch.
- **The README row breaks the table's rule of describing no single machine.** The row's account names and moments are this machine's;
  the section already names the machine it was read on, and the operator asked for the row there.
- **A failed ahead renewal is not noticed.** The session's token still holds, the next check retries, and a lapse falls through to the failed-login path, which does notice.

## Tests

- `TestWait_UsageLimitSwitchRelaunchesInTheRun` gains rows for an idle tented session near its held token's expiry that is resumed with the renewed-ahead line,
  a renewal ahead that keeps failing (retried once per 30 s, with no `[tenter]` notice), and a held token that outlasts the window (no renewal asked).
- `TestClaude_RenewLoginAhead` pins the launch record read back by `HeldLoginExpiry`, and when the renewal ahead runs Claude Code and counts a token, inside a tent and outside.
- `TestClaude_RenewDueLogins` pins which accounts the keep runs Claude Code on, a failure naming its account, a login that ran out, and the refusal inside a tent.
- `TestKeepLogins` pins the due time the dobby asks for, the notice lines, one notice per login end, a retried failed post, and a read that fails.
- `TestClaude_AccountOverview` and `TestClaude_ShowAccounts` now carry a known and a not-known login end.

## To check by hand

- **`claude auth status` 15 minutes ahead.** It is not shown that Claude Code renews a token that has not yet expired.
  If it renews only within its own shorter margin, the renewal ahead fails until then, running the command at each check,
  and a session busy through that margin falls back to the failed-login path.
  Check on an account whose token is within 15 minutes of `expiresAt` that the command stores a new token.
- **A real tented resume.** The tests use stand-ins for Claude Code and the credentials file; check that a tented session near expiry resumes on the dobby's or its waiter's renewed token.
- **The README row's cost.** `hubgeom.BeamModes` now reads the account overview at each render, which reads every account's usage and ledger.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
