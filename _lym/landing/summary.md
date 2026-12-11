# Renew a tented Claude session's failed login outside the tent and resume

A Claude session can outlive its access token, and only Claude Code renews that token.
Sessions inside tenter may not write their account's `.credentials.json`,
so a tented session cannot store a token it renews.
Once the token it holds lapses, its turns end on a failed login, and nothing handled that.

With this change, a waiting run that reads such a turn end renews the login, when the waiting process runs outside every tent.
It then resumes the session in its strand with its conversation, as the restart for a change of `shuttle.tenting` does.
A session outside tenter keeps renewing its own token.

## What changes

- **Detection.** `SessionSignal` gains `AuthFailed`.
  The Claude engine sets it on a `StopFailure` whose `error` is `authentication_failed`.
- **Restart.** `retryAPIError` gives a pending `AuthFailed` turn end to `restartAfterLoginFailure` (`internal/shuttleengine/loginrestart.go`).
  This happens only while no pause covers the run, the record reads the session as tented and names its id,
  and the engine both resumes sessions and implements the new `LoginRenewer`.
  On a renewal it relaunches through `relaunchUnderAccount` with a new `relaunchLogin` kind.
  That kind's first turn tells the agent its session was restarted after its login expired and that nothing else changed.
  A turn end that leads to a restart is not re-sent as an API error.
- **Renewal.** `Claude.RenewLogin` (`internal/shuttleengine/claudeengine/loginrenew.go`) reads the account directory from the run's `account.json`.
  An unexpired token there, for example one another session or a login stored, counts as renewed and no command runs.
  After a repeat failure, that holds only for a token other than the refused one.
  Otherwise, and only outside every tent, it runs `claude auth status` with `CLAUDE_CONFIG_DIR` set to that directory,
  with a 30 s timeout and its output discarded.
  The executable is `claude.binary` when a hub's config is known.
  The login then counts as renewed only when the credentials file holds an unexpired token.
- **Failure.** When the login is not renewed, the session is not restarted and the turn end is handled as any other API error.
  While it stays pending, the renewal is tried again at most every 30 s, so a login the operator renews resumes the session.
  The runner's notifier gets one `[tenter]` notice until a renewal succeeds,
  with the renewal's error.
  That error names `lym claude login <account>` as the way forward,
  except when the run's account record cannot be read or `claude.yaml` does not load.
- **Repeat failure.** A session that fails its login again before it ends a turn after its restart is restarted again
  only when the login holds a token other than the one the restart resumed on.
  The run directory's `login-resumed.json` keeps that token's SHA-256 digest, never the token.
- **Re-attach.** The run record keeps `LoginRestartedAt` and `LoginNoticedAt`,
  so a Wait that attaches anew does not send the notice again or restart again on a refused token.
- **Start.** A tented start whose load turn fails its login sends a `[tenter]` notice and renews nothing;
  the start retries the load turn as it does on any API error.
  This notice does not name `lym claude login`.
- The usage reading and the renewal share the credentials read, now `readLoginToken`.
  `OperatorLaunch` and the renewal share `configuredBinary`.

## Design decisions

- **Claude Code stays the only renewer.** lym never makes the OAuth refresh-token grant and never writes `.credentials.json`.
  Doing so would rotate the refresh token under the sessions that hold it, and would depend on more of Claude Code's internals.
- **Not shown to renew.** It is not shown that `claude auth status` renews an expired token.
  So the renewal judges only by the token the credentials file holds after the command.
  If the command renews nothing, the session is not restarted, and detection and the notice still work.
- **After the fact only.** Renewal happens only once a turn has ended on a failed login, never ahead of `expiresAt`.
- **Runs waited on from inside a tent are not renewed.** An example is a producer run that a tented loom driver's background loop waits on.
  Its session is restarted only when the account's credentials file holds an unexpired token that another process stored.
  Without such a token, a run whose runner has a notifier, as that producer run's has, sends the notice.
  A run without a notifier, such as one `lym shuttle` waits on, only logs the failure.
- **A failed login of a tented session is never a refused resume.** A fresh session would hold the same login,
  and starting one would drop the conversation.
  Outside tenter, a first resumed turn that fails its login still starts the session fresh,
  when the launch copied the session's transcript.
- **A paused run is left alone.** The failed login stays pending, and the run acts on it once the pause lifts.
- **The orch session is left out.** A failed login of the orch's own session is neither renewed nor noticed.
  The renewal is part of a shuttle run's Wait, which the orch's watcher does not go through.

## Tests

- `TestWait_UsageLimitSwitchRelaunchesInTheRun` gains rows for a renewal and resume, a repeat failure,
  a renewal that keeps failing, and a session outside tenter.
- `TestClaude_RenewLogin` pins when the command runs and what counts as renewed, against a stand-in for the command.
- `TestParseSessionSignals` gains the `authentication_failed` row.

## To check by hand

- **A real expired login.** `claude auth status` has not been run against one, and the tests use a stand-in.
  Check on an account with a lapsed token that the command stores a new one and that the tented session resumes.
- **A tented waiter has no renewal route.** In `restartAfterLoginFailure` and `Claude.RenewLogin`,
  a run whose waiting process is inside a tent has no way to get its login renewed from outside.
  It resumes only after another process stores a new token.
- **The start notice.** `errLoginFailedAtStart` (`internal/shuttleengine/loginrestart.go`) names no way forward.
  It also marks the notice as sent, so a later failed renewal of that run sends none until a renewal succeeds.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
