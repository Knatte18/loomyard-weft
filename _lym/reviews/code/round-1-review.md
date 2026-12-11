---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shuttleengine/claudeengine/loginrenew.go#RenewLogin
    summary: "RenewLogin runs `claude auth status` in whatever process runs Wait, and that process is inside a tent whenever a tented session waits on the run, so the renewal the code and docs call outside every tent runs inside one and can never store a token"
    fix: "In RenewLogin, before readLoginToken's fast path decides to run the command, return an error when tenting.Inside() reports true. The error says the waiting process runs inside a tent, so no renewal it makes can be stored, and it ends with the same wayForward text the function builds from launched.Account. Unverified: that claudeengine may import internal/tenting; internal/claudecli and internal/shuttleengine already import it. If it may not, make the same check in restartAfterLoginFailure in internal/shuttleengine/loginrestart.go before the RenewLogin call, and hand noticeLoginNotRenewed an error that names `lym claude login` with no account. Then correct every text that claims an unconditional outside-the-tent run, so it says the renewal runs only when the waiting process is outside every tent: the RenewLogin and runAuthStatus doc comments and the loginrenew.go file header; LoginRenewer.RenewLogin's doc and the loginrestart.go header; the paragraphs added to internal/shuttleengine/doc.go and internal/shuttleengine/claudeengine/doc.go; and the Renewal bullet of _lym/landing/summary.md. Add a row to TestClaude_RenewLogin only if tenting.Inside can be set per test without t.Setenv, which would block t.Parallel. Otherwise leave the branch untested."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/shuttleengine/loginrestart.go#restartAfterLoginFailure
    summary: "Runs that a tented loom driver's background shed loop waits on get no renewal at all once F1 is fixed, because nothing hands the renewal to a process outside the tent; the parent must choose whether to accept that gap or build a host-side route"
    fix: "Defer to the run's parent with two choices. (a) Accept the gap: such runs get only the detection and the one notice. Add a Design decisions bullet to _lym/landing/summary.md saying that a run waited on from inside a tent, such as a loom-driven producer run, is noticed and never renewed. (b) Build the route: have a process that runs outside every tent, such as the hub's dobby, run the renewal for a run whose waiting process is tented. That needs a design the record does not hold."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/apierrorretry.go:179
    summary: "refusedResume now excludes an AuthFailed turn end for every session, so an untented session whose first resumed turn fails its login is no longer started fresh, against the decision that untented sessions are left alone"
    fix: "Change the condition at apierrorretry.go:179 from `!signal.AuthFailed` to `!(signal.AuthFailed && rs.Tented)`. Change refusedResume's doc comment to say that a turn end the provider marked AuthFailed is never a tented session's refused resume. In _lym/landing/summary.md, replace the sentence under Design decisions that begins \"This also applies to sessions outside tenter\" with one saying that sessions outside tenter keep today's handling."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/loadturn.go:322
    summary: "A tented start whose load turn ends on a failed login is now neither renewed nor noticed. The load-turn path sends an AuthFailed turn end to apiErrorRead, which retypes it, and only Wait's retryAPIError renews."
    fix: "In the SessionSignalAPIErrorTurnEnd case of the load-turn watch in loadturn.go, test `signal.AuthFailed && run.state.Tented` before the refusedResume check. When it holds, call run.noticeLoginNotRenewed with an error saying the session failed its login during its start and the run renews no login before its first turn ends. Then fall through to watch.apiErrorRead as now, so the start's own retry handles the turn end. Unverified: whether relaunchAfterLoadHold could take relaunchLogin after a RenewLogin on the start path. That would renew instead of only noticing, so weigh it against this smaller change. If the start path is meant to stay out of scope, add one sentence to _lym/landing/summary.md under Design decisions saying a failed login during a start is retyped and not renewed."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: internal/orchengine/restart.go#restartOnTurnEnd
    summary: "The orch session can run tented, since its watcher restarts it on a change of the tenting switch, yet its failed login gets neither a renewal nor the notice. RefusedResume now answers false for it, and the renewal is wired only into shuttle's Run.Wait, which the orch does not go through."
    fix: "Either wire the orch in or record that it is left out. To wire it in, have restartOnTurnEnd ask the session whether the turn end is a tented session's failed login. That needs a new Runner method beside RefusedResume in internal/shuttleengine/session.go that reads the signal's AuthFailed and the run record's Tented, calls the engine's RenewLogin on the orch's run directory, and on success restarts through w.restart.Resume; on failure it sends the one `[tenter]` notice. Unverified: that the orch's run directory holds an account.json RenewLogin can read. Otherwise add a Design decisions bullet to _lym/landing/summary.md saying the orch session's failed login is not handled by this change."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/loginrenew.go:149
    summary: "With again set, a renewal counts only when this one call's command replaces the token. After an operator's `lym claude login` writes a fresh token, the next failed login still finds before equal to after, so it is refused and the session is never restarted; restarted stays true because a failing session ends no clean turn."
    fix: "Make the again comparison use the token the last restart resumed on, not the token read at the start of this call. Give Claude an unexported map from run directory to the access token RenewLogin last returned nil for, guarded by a mutex. Set the entry whenever RenewLogin returns nil. With again set, count an unexpired token in the file as renewed, without running the command, when it differs from that entry, and compare after against the entry instead of against before. Never log the token or put it in an error. Add a row to TestClaude_RenewLogin: a first call returns nil on token-a; the file then holds token-b, unexpired; a call with again set returns nil and runs no command."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/loginrestart.go#restartAfterLoginFailure
    summary: "After a failed renewal, nothing checks the login again unless the session ends another failed turn. With APIErrorRetries at zero, an operator's login never resumes the session and the run waits out its deadline. With re-sends, every failed turn runs the up-to-30-second command again on the same expired token, and that blocks Wait's other checks for each run."
    fix: "Keep the AuthFailed turn end pending after a failed renewal instead of clearing watch.authFailed for good, and retry restartAfterLoginFailure for it at most once per tentingCheckEvery. Record the time of the last attempt as a field on loginWatch, read from run.clock. In retryAPIError, skip a renewal for a new AuthFailed turn end while that interval has not passed since the last failed attempt. The notice stays once per episode."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/loginrestart.go#loginWatch
    summary: "loginWatch lives only in memory on the Run, so a re-attached Wait starts with restarted and noticed both false. It then sends the notice again and can restart once more on a token the provider already refused."
    fix: "Persist the two facts in the run record. Add RunState fields for the time a login restart ran and the time a login failure was last noticed, written through run.updateRecord, and seed loginWatch from them when Wait starts. Reset both where restarted and noticed are reset today."
---

### [BLOCKING] The renewal runs inside a tent whenever a tented process waits on the run

**Location:** `internal/shuttleengine/claudeengine/loginrenew.go#RenewLogin`

**Issue:** The decision asks for a renewal that runs Claude Code outside the tent.
`RenewLogin` and `runAuthStatus` run the command in the process that calls `Run.Wait`, with `os.Environ()`, and nothing checks where that process runs.
The loom driver is a shuttle session like any other: `checkTenterStart` (`internal/shuttleengine/tenter.go`) marks every session it starts with `Session = true`, and has no driver exception.
`driverSpec` (`internal/loomcli/driverspec.go:35`) says the driver runs its loop and arbiter as background jobs, so the shed loop that waits on producer runs carries the driver's confinement and `tenting.InsideEnv`.
A command it starts inherits the same tent, which since e6a21ef9b cannot write `.credentials.json`, so it can never store a renewed token.
The doc comments, the `doc.go` paragraphs and the change description all state an outside-the-tent run as fact.
The code never calls `tenting.Inside()` (`internal/tenting/tenting.go:255`), so on this path the claim is false.

### [MEDIUM] Runs waited on from inside a tent have no route to a renewal

**Location:** `internal/shuttleengine/loginrestart.go#restartAfterLoginFailure`

**Issue:** Once F1 stops the command from running inside a tent, a run that the driver's loop waits on gets only the notice.
Making such runs renewable needs a process outside every tent to run the command, and no part of the diff or the record provides one.
Accepting that gap or building the route is the parent's choice.

### [MEDIUM] refusedResume changes the handling of untented sessions

**Location:** `internal/shuttleengine/apierrorretry.go:179`

**Issue:** `!signal.AuthFailed` has no `rs.Tented` condition.
Before this change, an untented session whose first resumed turn ended on `authentication_failed` was started fresh; now that turn end goes to the re-send path.
The change description admits this, but the decision says "Untented sessions are left alone", and no ruling covers the departure.

### [MEDIUM] A failed login during a tented start is neither renewed nor noticed

**Location:** `internal/shuttleengine/loadturn.go:322`

**Issue:** The load-turn watch applies `refusedResume` and then `watch.apiErrorRead` (`loadturn.go:314-326`).
With `AuthFailed` excluded, a tented start whose token lapsed before its first turn ended only gets that turn retyped.
Before the change, a resumed start was at least started fresh.
The renewal and the notice exist only on the Wait path.

### [MEDIUM] The orch session's failed login is left unhandled

**Location:** `internal/orchengine/restart.go#restartOnTurnEnd`

**Issue:** `restartOnTurnEnd` (`restart.go:61-75`) asks `RefusedResume`, which now answers false for an `AuthFailed` turn end.
The orch watcher also restarts the session on a change of the tenting switch, so the orch can run tented.
It gets no renewal and no notice, and the change description does not say the orch is left out.

### [MEDIUM] A repeated failure refuses the login the operator renewed

**Location:** `internal/shuttleengine/claudeengine/loginrenew.go:149`

**Issue:** With `again` set, `after.accessToken == before.accessToken` compares the token before and after a single command run.
`loginWatch.restarted` clears only on a clean `SessionSignalTurnEnd` (`apierrorretry.go:113-115`), which a session that keeps failing its login never reaches.
After the notice, the operator runs `lym claude login`, which writes a new token.
The next failed turn reads that new token as `before`, the command leaves it as it is, and the call reports the provider refused the login again.
So following the notice's own way forward never restarts the session.

### [LOW] No retry cadence after a failed renewal

**Location:** `internal/shuttleengine/loginrestart.go#restartAfterLoginFailure`

**Issue:** `retryAPIError` clears `watch.authFailed` after one attempt (`apierrorretry.go:121-126`).
With `APIErrorRetries` at zero, nothing tries again, which the `AFailedLoginWhoseRenewalFailsKeepsTheSessionRunningAndNoticesItOnce` row pins as a timeout.
With re-sends, each failed turn reruns `runAuthStatus` synchronously inside Wait's tick, for up to `loginRenewalTimeout`.

### [LOW] The login watch does not survive a re-attach

**Location:** `internal/shuttleengine/loginrestart.go#loginWatch`

**Issue:** `restarted` and `noticed` live only on the `Run` handle.
A Wait that attaches anew (`attach.go:90`) starts both at false.
It sends another notice and, through the `again`-false fast path at `loginrenew.go:134`, can restart once more on a token the provider already refused.

## Rejected

- No `Root-Cause:` trailer: the entry asks for handling that did not exist, not for a defect in existing code to be fixed, so the rubric's bug-fix trailer rule does not apply.
- `noticed` is reset before a relaunch that is then declined: a declined relaunch is logged at Warn and the turn end is handled as any other API error, and the fork filed nothing; no wrong outcome follows.
- Inherited `CLAUDE_CODE_*` variables in `runAuthStatus`'s environment: nothing read shows they change what `claude auth status` does, and `CLAUDE_CONFIG_DIR` is appended last, so it wins.
- darwin keychain credentials: tenter runs only on Linux, so a record never reads `Tented` on darwin and `RenewLogin` is not reached there.
- Test economy: the new table rows and `TestClaude_RenewLogin` each cover a behaviour no existing test covers. Commit 68722570f is a test-only fix whose subject describes it.
- The `selfreading.go` refactor: `accountAccessToken` keeps its error texts and its zero-expiry case. `configuredBinary` leaves `OperatorLaunch` unchanged.
- Option A disclosure: the change description's "Not shown to renew" bullet says the command is not shown to renew and that detection and the notice land either way, as the decision requires.
