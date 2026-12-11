```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the decision that asks for it, and find unrequested changes and decisions no change builds.

**Decisions**
- G1: Detect a tented session whose token expired or whose renewal failed.
- G2: Renew the login outside the tent.
- G3: Restart the session with its conversation resumed, as the tenting-switch restart does.
- G4: A session that is not tented keeps renewing its own token as today.
- A1 (Added after Discussion, parent):
  - Option A: run Claude Code outside the tent, and Claude Code stays the only renewer.
  - Renew only after the fact, on a tented session's StopFailure for an authentication failure; never ahead of time.
  - When renewal fails: no restart, and one orch notice naming `lym claude login <account>`.
  - Untented sessions are left alone.
  - If the command cannot be shown to renew, the change description says so.

**Per change**
- C1: `SessionSignal.AuthFailed`, the `authentication_failed` StopFailure mapping (`signals.go`), and the signals test row → G1 and A1's after-the-fact detection.
- C2: the AuthFailed hand-off in `retryAPIError`, `loginWatch`, `restartAfterLoginFailure`, the `relaunchLogin` kind and `loginRestartLine` → G3 and A1.
- C3: `RenewLogin` and `runAuthStatus` (`claude auth status` with `CLAUDE_CONFIG_DIR`) → G2 and A1 Option A.
- C4: `configuredBinary`, extracted from `OperatorLaunch` → forced by C3, which needs the same binary resolution.
- C5: `readLoginToken`/`usableAt`, split out of `accountAccessToken` → forced by C3, which judges the credentials file.
- C6: `noticeLoginNotRenewed` (one `[tenter]` notice per episode) → A1's failure branch.
- C7: the `again` path (a repeat failure needs a replaced token) → forced by C2, so a refused renewed login cannot restart in a loop. It also serves A1's "not restarted when renewal fails".
- C8: `refusedResume` now excludes AuthFailed → only partly traced. It is forced for tented sessions: a restarted session whose first resumed turn fails auth would otherwise be started fresh. But it is not limited to tented sessions, so it also changes untented behaviour (see F1).
- C9: the `doc.go` texts in `shuttleengine` and `claudeengine`, and the new file headers → forced by C1–C7.
- C10: the tests (`accountrelaunch_test.go` rows, `loginrenew_test.go`, `fakes_test.go` AUTHERR, `signals_test.go`) and commit 68722570f's test fix → forced by C1–C7.
- Change description, "Not shown to renew" section → A1's disclosure clause.

**Per decision**
- G1 ← C1.
- G2 ← C3, C4, C5.
- G3 ← C2, C7.
- G4 ← nothing actively needed. C1/C2 gate on `state.Tented`, and the "OutsideTenterRenewsNothing" row backs that. But C8 changes untented behaviour (F1).
- A1 ← C1, C2, C3, C6, C7, and the change-description section. Nothing renews ahead of time; an unexpired token only counts as renewed without running the command. Satisfied.

**Findings**

1. severity: MEDIUM. class: scope. location: `internal/shuttleengine/apierrorretry.go:178-180` (`refusedResume`).
   - Summary: the AuthFailed exclusion also applies to untented sessions. The decision says "Untented sessions are left alone", and G4 keeps them "as today". Before, an untented session whose first resumed turn ended on `authentication_failed` was started fresh; now that turn end goes to the API-error re-send path.
   - Evidence: `apierrorretry.go:179`, `return rs.TranscriptCopied && ... && !signal.AuthFailed && ...`, has no `rs.Tented` condition. The change description, Design decisions, says: "This also applies to sessions outside tenter, whose first resumed turn failing its login no longer starts the session fresh."
   - Fix: limit the exclusion to tented records (`!(signal.AuthFailed && rs.Tented)`). Or, if the untented change is wanted, defer it to the parent as a correction to rule on.

No tool calls made. No throwaway repositories created.
