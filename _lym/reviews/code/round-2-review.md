---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: consistency
    location: internal/shuttleengine/loginrestart.go#restartAfterLoginFailure
    summary: The arbiter's ruling on F2 accepted the gap and asked for a Design decisions bullet in _lym/landing/summary.md saying that a run waited on from inside a tent, such as a loom-driven producer run, gets the detection and the one notice and is never renewed; summary.md has no such bullet, and its Renewal bullet names no run that goes unrenewed
    fix: "In _lym/landing/summary.md, under `## Design decisions`, add a bullet after the `After the fact only.` bullet. Have it open with a bold label such as `**Runs waited on from inside a tent are not renewed.**`. Then say: a run whose waiting process runs inside a tent, such as a producer run a tented loom driver's background loop waits on, gets the detection and the one `[tenter]` notice naming `lym claude login <account>`, and its session is restarted only when the account's credentials file already holds an unexpired token that another process stored; no Claude Code command runs from inside the tent. The code site restartAfterLoginFailure stays as it is; the change is to the change description only."
prior:
  - id: F1
    status: resolved
    answer: RenewLogin refuses to run the command when insideTent reports true (loginrenew.go, the c.insideTent() check before configuredBinary). Only the read-only fast path on an unexpired token runs inside a tent. tenting.Inside reads LYM_TENTED, which tenter sets in a Session start's confinement and every child process inherits, the background loop of a loom driver started from that session included. The docs in doc.go, claudeengine/doc.go, the LoginRenewer comment and the summary's Renewal bullet now say the command runs only outside every tent. The new TestClaude_RenewLogin row AnExpiredLoginIsNotRenewedFromInsideATent pins it.
  - id: F2
    status: open
    answer: The ruling arbiter-r1-260d78 settles the gap and asks for a Design decisions bullet; the code is acceptable as it stands, but summary.md still lacks the bullet. Carried as F1 with class consistency.
  - id: F3
    status: resolved
    answer: refusedResume reads `!(signal.AuthFailed && rs.Tented)`, so an untented session's resumed first turn that fails its login is still started fresh, as before the diff. The doc comment and the summary say so.
  - id: F4
    status: resolved
    answer: readLoadTurn calls noticeLoginNotRenewed(errLoginFailedAtStart) for a tented AuthFailed turn end, before the refusedResume check, which now answers false for it, so apiErrorRead and the start's own retry take the turn end. doc.go and the summary's Start bullet say so.
  - id: F5
    status: resolved
    answer: The fix offered recording the gap. The summary's Design decisions bullet `The orch session is left out.` records it.
  - id: F6
    status: resolved
    answer: login-resumed.json in the run directory keeps the SHA-256 digest of the token last counted. With again set, an unexpired token whose digest differs counts without the command, so an operator's `lym claude login` resumes the session, also from a Wait attached anew in another process. The TestClaude_RenewLogin row ALoginRefusedAgainCountsAsRenewedByATokenOtherThanTheOneTheRestartResumedOn pins it.
  - id: F7
    status: resolved
    answer: watch.authFailed stays set after an unhandled renewal, and renewalDue gates a retry on loginWatch.failedAt plus tentingCheckEvery, also across API-error re-sends, since failedAt survives the turn start that clears pending. The row AFailedLoginWhoseRenewalFailsKeepsTheSessionRunningRetriesOncePerIntervalAndNoticesItOnce pins three calls in 75 s of fake time.
  - id: F8
    status: resolved
    answer: RunState gains LoginRestartedAt and LoginNoticedAt, written through updateRelaunchRecord, and Wait seeds loginWatch from them.
---

### [MEDIUM] The change description lacks the Design decisions bullet the F2 ruling asked for

**Location:** internal/shuttleengine/loginrestart.go#restartAfterLoginFailure (the fix site is `_lym/landing/summary.md`, `## Design decisions`)

**Issue:** The record's ruling arbiter-r1-260d78 accepts that a run waited on from inside a tent, such as a loom-driven producer run, gets the detection and the one notice and is never renewed, and says: "The fixer adds a Design decisions bullet to the change description that says so."
The Design decisions section of `_lym/landing/summary.md` holds no such bullet.
The opening paragraph and the Renewal bullet say the command runs only when the waiting process is outside every tent, but neither names which runs that leaves unrenewed.
The code matches the ruling, since `RenewLogin` refuses to run the command when `insideTent` reports true.

## Focus answers

- **Where the renewal runs.**
  `restartAfterLoginFailure` runs in whatever process calls `Run.Wait`.
  `tenting.Inside` reads `LYM_TENTED`, which tenter sets inside a Session start's confinement (`internal/tenting/tenting.go`), and every child process inherits it, so a tented loom driver's background loop reads as inside.
  There `RenewLogin` still takes the read-only fast path: an unexpired token, for example one an operator's `lym claude login` stored, counts and restarts the session.
  It never runs `claude auth status` inside a tent.
  The comments in `loginrestart.go`, `loginrenew.go`, `internal/shuttleengine/doc.go` and `internal/shuttleengine/claudeengine/doc.go` describe this as the code behaves.
  The summary describes the condition but not which runs get no renewal; F1 carries that.
- **The load-turn watch and `restartOnTurnEnd`.**
  On the load-turn path a tented AuthFailed turn end is noticed once with `errLoginFailedAtStart`, is no refused resume, and goes to `apiErrorRead`, so the start retries as on any API error.
  That matches doc.go and the summary's Start bullet.
  On the orch path `Runner.RefusedResume` now answers false for a tented AuthFailed turn end, so the orch's watcher neither restarts it fresh nor renews it.
  The summary records the orch as left out, which F5's fix allowed.
- **`refusedResume` for an untented session.**
  The condition excludes only `AuthFailed && Tented`, so an untented session's resumed first turn that fails its login is started fresh, as before the diff, and matches the record's "Untented sessions are left alone".
  `restartAfterLoginFailure` returns unhandled at once for an untented session, without recording anything.
- **Repeated failures.**
  After `lym claude login` the next due retry finds an unexpired token: with `again` unset it counts outright, and with `again` set it counts when its digest differs from `login-resumed.json`.
  Either way the session is restarted.
  While renewal keeps failing, the command runs at most once per `tentingCheckEvery`, with or without re-sends, since `failedAt` survives the turn start a re-send brings.
  A Wait that attaches anew seeds `restarted` and `noticed` from `LoginRestartedAt` and `LoginNoticedAt`; `failedAt` starts at zero, so its first due check renews at once.

## Rejected

- `noticed` is cleared only by a successful renewal.
  A failed-login episode that ends without one, such as a start's load turn that later succeeds on a token another process stored, leaves `LoginNoticedAt` set, and a later episode then sends no notice.
  The docs state this "once, until a renewal succeeds" behaviour, and as a new finding in an incremental round it does not reach BLOCKING, so it is not raised.
- `runAuthStatus` blocks the Wait loop for up to `loginRenewalTimeout` per attempt.
  Attempts are bounded to one per `tentingCheckEvery`, so this is not raised.
