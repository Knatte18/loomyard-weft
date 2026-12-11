```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through the code.

**Cases run**

- `hubLogins` (beamcli/dobbyprime.go):
  - No account keeper: returns empty deps, so nothing is kept. Correct.
  - Config does not load: Renew returns `TentingUnreadable`. Correct.
  - Tenting off: renews nothing. Correct.
  - Keeper that is not a `LoginKeeper`: renews nothing. Correct.
- `keepLogins` (dobbyengine/logins.go):
  - Accounts is nil: nothing runs. Correct.
  - Called twice within the interval: the second call runs nothing. Correct.
  - Renew fails: its error is joined and the notices still go out. Correct.
  - Accounts read fails: returns before the state write, so `Noticed` is kept. Correct.
  - `ReadState` fails: returns. Correct.
  - A post fails: nothing is recorded and the next keep posts again. Correct.
  - Same login end as already noticed: kept, no second post. Correct.
  - Login end moved: posted again. Correct.
  - Login end reads as zero on one keep, after a notice went out: the account drops from `Noticed` and a later keep posts it a second time. **Finding F5.**
- `loginNoticeLine`:
  - End in the future: "runs out in" line. Correct.
  - End equal to now or past: "ran out" line. Correct.
- `restartIdleSession`: a tenting restart that does not finish its run falls through to the ahead check in the same tick. Acceptable.
- `restartAheadOfLoginExpiry` (shuttleengine/loginrestart.go):
  - Before the next check is due, or covered, at a gated boundary, or with a failed login pending: skipped. Correct.
  - Engine lacks the capability, session untented, or no session id: skipped. `nextAheadCheck` is not advanced, which is harmless.
  - No expiry known: skipped. Correct.
  - Expiry at now+15m exactly: acts, since `Before` is false. Correct.
  - Held token already past its expiry: acts. Acceptable.
  - `SessionIdle` errors or reports busy: waits. Correct.
  - `RenewLoginAhead` fails: logged once per episode, retried 30 s later. Correct.
  - Relaunch declined: retried later. Correct.
  - Relaunch succeeds: `restarted=true` is set and recorded, but `noticed`/`failedAt` from an earlier failed-login episode are left as they were. **Finding F3.**
  - Account it resumes under: `relaunchSpec` with `ResumeRunDir` keeps the account the run's record names (claudeengine.go:194), which is the account that was renewed. Correct.
- `RenewLoginAhead` (claudeengine/loginrenew.go):
  - The file holds a different token, valid past the window: nil, no command. Correct.
  - Inside a tent with no such token: error. Correct.
  - Credentials unreadable before the command: the command runs. Correct.
  - After the command the file is unreadable, or still holds the session's token: error, and it holds no token text. Correct.
  - The command does not refresh a token that has not yet expired: fails on every check. **Finding F2.**
- `RenewDueLogins`:
  - Inside a tent: refused before reading any account. Correct.
  - Hub lists letters and none maps to the account: skipped. Correct.
  - File unreadable, no expiry, or expiry after due: skipped. Correct.
  - `refreshTokenExpiresAt` has passed: skipped. Correct.
  - `configuredBinary` fails: returns at once. Correct.
  - The command fails but the token is renewed: success. Correct.
  - Renewed token still expires before due: failure naming the account. Correct.
  - No serialisation with other renewers of the same config directory. **Finding F1.**
  - Runs synchronously inside the dobby tick. **Finding F7.**
- `recordLaunchLogin`:
  - Token readable: record written. Correct.
  - No token, including darwin, where the login lives in the keychain: an earlier record is removed. Correct.
  - Token the file gains between Prepare and the session's start: the record names the older one. **Finding F4.**
- `RenewLogin` after the record rename:
  - New runs: `again` semantics are unchanged, since the held record is the token the restart took up. Correct.
  - A Wait that re-attaches across an upgrade with `LoginRestartedAt` set finds no `login-held.json`. **Finding F6.**
- `HeldLoginExpiry`: no record, or `ExpiresAt` of 0, gives known=false. Correct.
- `readLoginEnd`:
  - darwin, unreadable file, bad JSON, field missing or 0: zero time. Correct.
- `withLoginStanding`: with no letter it uses the account number in the step. Correct.
- `loginStandingText`:
  - Zero time reads as not known; the end itself reads as ran out; a future end shows the time left. Correct.
- `loginsText` (boardengine): unread, zero end, past end and future end each give their text, and no account gives "no account". Correct.
- `readAccountLogins`: an error marks the row unread, and no keeper gives none and not unread. Correct.

**Findings**

- **F1.** MEDIUM, design, `internal/shuttleengine/claudeengine/loginrenew.go`, `RenewDueLogins`, `RenewLoginAhead` and `RenewLogin`.
  - Several processes can run `claude auth status` on one config directory within the same 15-minute window, and lym takes no lock around it:
    - the prime's dobby, once a minute;
    - each waiting run outside a tent, every 30 s;
    - several waiters on the same account.
  - With a rotating refresh token, two refreshes can spend the same refresh token.
  - Evidence: `runAuthStatus` (loginrenew.go, around lines 286–313 of the current file) holds no lock; `keepLogins` runs once a minute (logins.go:84); `restartAheadOfLoginExpiry` sets `nextAheadCheck = now+30s` (loginrestart.go:158).
- **F2.** MEDIUM, design, `internal/shuttleengine/claudeengine/loginrenew.go`, `RenewLoginAhead` and `RenewDueLogins`.
  - Case run: `claude auth status` leaves an unexpired token in place, which nothing in the repository rules out.
  - Effect:
    - Each waiting run outside a tent spawns the command every 30 s.
    - The dobby spawns it every minute per account.
    - Both fail until Claude Code's own refresh margin.
    - That margin is when the session itself refreshes in memory, so the hazard the change exists to avoid stays.
  - Evidence:
    - loginrenew.go:33–37 says only that whether the command renews a token it finds expired is Claude Code's own.
    - The summary's "To check by hand" says it is not shown.
    - `docs/research/platform/account-dir-trial-2026-12.md:101` records only token issue times.
- **F3.** LOW, design, `internal/shuttleengine/loginrestart.go:180-184`.
  - A successful ahead-of-expiry restart sets `restarted` but leaves `noticed` and `failedAt` from an earlier failed-login episode.
  - A turn start can clear `authFailed` while that episode stands, and the ahead path then runs.
  - `noticeLoginNotRenewed` (line 194) then stays silent on the next real failure.
  - Only `restartAfterLoginFailure` (line 105) resets these fields.
- **F4.** LOW, design, `claudeengine.go:407` (`recordLaunchLogin` in Prepare) and loginrenew.go `recordLaunchLogin`.
  - The held token is read from the file at Prepare, before Claude Code starts.
  - A token stored in between, by the dobby or by the session's own startup refresh, leaves the record naming an older, near-expiry token.
  - The next ahead check then restarts the idle session for nothing.
- **F5.** LOW, design, `internal/dobbyengine/logins.go:100-117`.
  - `Noticed` is rebuilt each keep from only the accounts whose end reads non-zero and within 48 h.
  - One keep where an already-noticed account's credentials read as unknown drops it, and the next readable keep posts it again.
  - That contradicts the doc's "a restarted dobby posts no account twice" (dobbyengine/doc.go:627).
- **F6.** LOW, design, loginrenew.go `RenewLogin` (the `refusedKnown := heldKnown` block).
  - The record is renamed from `login-resumed.json` to `login-held.json`, and nothing reads the old name.
  - Case: a Wait re-attaches after an upgrade with `LoginRestartedAt` set, so `again=true` and no held record exists.
  - Outside a tent, the "refused" digest becomes the file's current token.
  - A valid token another process stored, which the command leaves as it is, then reads as "the provider refused the login … again" and is noticed wrongly.
- **F7.** LOW, design, `internal/dobbyengine/loop.go:929` with loginrenew.go `RenewDueLogins`.
  - The keep runs synchronously in the dobby tick, before the scheduling steps.
  - Each due account can cost up to `loginRenewalTimeout` (30 s), every minute.
  - An account whose refresh token was rotated away but whose `refreshTokenExpiresAt` has not passed is retried every minute indefinitely. That is the very failure the task names, and it delays scheduling each time.

Tool calls:
1. `sed`/`grep` of `accountrelaunch.go` `relaunchSpec` and `claudeengine.go` resume-account lines, to see which account a resume relaunch takes. My context had only `relaunchUnderAccount`'s head.

I created no throwaway repositories.
