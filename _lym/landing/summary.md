# Renew a tented Claude session's failed login outside the tent and resume

A Claude session can outlive its access token, and only Claude Code renews that token.
Since sessions inside tenter may no longer write their account's `.credentials.json`,
a tented session cannot store a token it renews.
Once the token it holds lapses, each of its turns ends on a failed login, and until now nothing handled that.

With this change, a waiting run that reads such a turn end renews the login outside every tent.
It then resumes the session in its strand with its conversation, the same way the restart for a change of `shuttle.tenting` does.
A session that runs outside tenter keeps renewing its own token, and nothing changes for it.

## What changes

- **Detection.** `SessionSignal` gains `AuthFailed`.
  The Claude engine sets it on a `StopFailure` whose `error` is `authentication_failed`,
  in the same way `model_not_found` sets `ModelRejected`.
- **Restart.** `retryAPIError` gives a pending `AuthFailed` turn end to `restartAfterLoginFailure` (`internal/shuttleengine/loginrestart.go`).
  This happens only while no pause covers the run, the record reads the session as tented and names its id,
  and the engine both resumes sessions and implements the new `LoginRenewer`.
  On a renewal it relaunches through `relaunchUnderAccount` with a new `relaunchLogin` kind.
  That kind's first turn tells the agent its session was restarted after its login expired and that nothing else changed.
  The restarted turn end is neither counted nor re-sent as an API error.
- **Renewal.** `Claude.RenewLogin` (`internal/shuttleengine/claudeengine/loginrenew.go`) reads the account directory from the run's `account.json`.
  If the token there has not expired, for example because another session or a login renewed it, the login counts as renewed and no command runs.
  Otherwise it runs `claude auth status` with `CLAUDE_CONFIG_DIR` set to that directory, from lym's own process outside the tent, with a 30 s timeout and its output discarded.
  The executable is `claude.binary` when a hub's config is known.
  The login counts as renewed only when the credentials file then holds a token that has not expired.
- **Failure.** When the login is not renewed, the session keeps running and is not restarted.
  The turn end is handled as any other API error.
  The runner's notifier gets one `[tenter]` notice per episode, naming `lym claude login <account>` as the way forward; the next successful renewal ends the episode.
- **Repeat failure.** A session that fails its login again before it ends a turn after its restart is restarted again only when Claude Code replaced the token.
  An unexpired token that the provider refused twice does not loop restarts.
- The credentials read in `selfreading.go` is now `readLoginToken`, shared by the usage reading and the renewal; the usage reading behaves as before.
  `OperatorLaunch` and the renewal share `configuredBinary`.

## Design decisions

- **Claude Code stays the only renewer.** lym never makes the OAuth refresh-token grant itself and never writes `.credentials.json`.
  Doing so would rotate the refresh token under the sessions that hold it, and would depend on more of Claude Code's internals.
- **Not shown to renew.** It is not shown that `claude auth status` renews an expired token.
  No expired login was available to try it on, and Claude Code's bundle does not settle it.
  So the renewal never trusts the command: it judges only by the token the credentials file holds afterwards.
  If the command renews nothing, the run does not restart the session, and the operator gets the notice with `lym claude login`.
  Detection and the notice work whichever way the command behaves.
- **After the fact only.** Renewal happens only once a turn has ended on a failed login.
  Renewing ahead of `expiresAt` is left to a follow-up.
- **A failed login is never a refused resume.** `refusedResume` now excludes `AuthFailed` turn ends.
  A fresh session holds the same login, so starting one fresh would not help, and it would drop the conversation the restart keeps.
  This also applies to sessions outside tenter, whose first resumed turn failing its login no longer starts the session fresh.
- **A paused run is left alone.** The failed login stays pending, and the run acts on it once the pause lifts.

## Tests

- `TestWait_UsageLimitSwitchRelaunchesInTheRun` gains four rows:
  - a tented session's failed login renews and resumes the session with the login restart line;
  - a second failure before any turn end asks the renewal for a new token, with `again` set;
  - a renewal that fails twice leaves the session running and sends one notice;
  - a session outside tenter renews nothing.
- `TestClaude_RenewLogin` pins when the Claude Code command runs and what counts as renewed, against a stand-in for the command.
  It also checks that an error names `lym claude login 2` and holds no token.
- `TestParseSessionSignals` gains the `authentication_failed` row.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
