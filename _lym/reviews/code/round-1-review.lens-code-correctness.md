```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I traced concrete inputs and report what I found.

**Functions and branches, the case I ran, and whether it is correct**

- **`retryAPIError`, the `authFailed` capture and clear in the signal loop** (`internal/shuttleengine/apierrorretry.go:106-112`)
  - Ran: one tick reads `[AUTHERR]`. `pending` and `authFailed` are both true.
  - Ran: one tick reads `[AUTHERR, START]`. Both are cleared, and nothing is renewed.
  - Correct.
- **`retryAPIError`, `loginWatch.restarted` cleared on `SessionSignalTurnEnd`** (`apierrorretry.go:113-115`)
  - Ran: the restarted session's first turn ends cleanly, which clears `restarted`.
  - Ran: the restarted session's first turn is `AUTHERR`. `restarted` stays true, so `again` is true.
  - Correct for a single `Wait`. See finding 1 for a failed again-renewal, and finding 3 for a re-attach.
- **`retryAPIError`, the `authFailed` branch** (`apierrorretry.go:121-126`)
  - Ran: a paused run (`covered`) keeps `authFailed` pending, and the branch runs on the first tick after the pause lifts. Correct.
  - Ran: renewal fails with `APIErrorRetries=0`. `authFailed` is cleared, the branch falls through, and the run returns not finished. The next tick does not renew again because `authFailed` is false. Correct: one renewal per turn end.
  - Ran: renewal fails with `APIErrorRetries=2`. The turn is re-sent after the backoff, the session fails its login again, and a new `AUTHERR` triggers another renewal, which runs the command again. That works as designed (see finding 4 for the cost).
- **`refusedResume` with `!signal.AuthFailed`** (`apierrorretry.go:178-180`)
  - Ran: a resume whose transcript was copied, where the first turn end is `AUTHERR`. It is not read as a refused resume, so it goes to the renewal.
  - Correct.
- **`restartAfterLoginFailure`, its guards** (`internal/shuttleengine/loginrestart.go:69-376`)
  - Ran: `Tented=false`, then an engine that is not a `LoginRenewer`, then `SessionID=""`. Each returns unhandled, and the turn end goes to the normal API-error path.
  - Correct.
- **`restartAfterLoginFailure`, the success path**
  - Ran: renewal returns nil and `relaunchUnderAccount` returns `(Result{}, false, nil)`. `noticed` is reset, `restarted` is set, and `reseedAfterRelaunch` runs.
  - Correct.
- **`restartAfterLoginFailure`, a declined relaunch**
  - Ran: `relaunchUnderAccount` returns `errRelaunchDeclined`. The function reports unhandled and `restarted` is not set.
  - Correct, but `noticed` was already reset before the relaunch and no notice is sent for a declined relaunch, only a Warn log. LOW, and not filed.
- **`restartAfterLoginFailure`, a relaunch that fails and ends the run**
  - Ran: `endFailedRelaunch` gives `finished=true`. `restarted=true` is set on a run that has ended.
  - Harmless.
- **`noticeLoginNotRenewed`** (`loginrestart.go:399-410`)
  - Ran: two failed renewals in one `Wait`. One notice is sent, then nothing until a renewal succeeds.
  - Ran: a nil notifier. Only a log line.
  - Correct within one `Run`. See finding 3 for a re-attach.
- **`relaunchSpec` with `relaunchLogin`** (`internal/shuttleengine/accountrelaunch.go:337-355`)
  - Ran: the `SessionID` is recorded. The spec resumes it with `loginRestartLine` and `SkipSkillLoadTurn`.
  - Ran: `ErrNoTranscript` falls back to a fresh start, because `launch != relaunchFresh`.
  - Correct.
- **`RenewLogin`, a missing `account.json` or an empty `ConfigDir`** (`claudeengine/loginrenew.go:123-130`)
  - Ran: the error names ``lym claude login <account>``.
  - Correct as a fallback.
- **`RenewLogin`, the fast path with `again=false`**
  - Ran: a file token valid 1 h from now returns nil without running the command.
  - Ran: a token expiring in 30 s is not usable (`accessTokenMargin` is 1 min), so the command runs.
  - Ran: a token with zero expiry is usable and returns nil.
  - Correct.
- **`RenewLogin`, the `after` cases**
  - Ran: the file is missing afterwards, with a nil `runErr`. `errors.Join(nil, err)` gives just `err`, wrapped with the way forward.
  - Ran: the file holds an expired token afterwards, and the expiry is formatted.
  - Ran: `again` set and an equal token. The function returns the "refused again" error.
  - Ran: `beforeErr != nil` and the file is good afterwards. Returns nil.
  - Correct in themselves. See finding 1 for the comparison basis.
- **`RenewLogin` on darwin**
  - Tenting never runs off Linux, so `Tented` is never true and `RenewLogin` is never reached there.
  - Not a defect.
- **`runAuthStatus`** (`loginrenew.go:175-191`)
  - Ran: the timeout. `CommandContext` kills the process, and stdin and stdout are nil, so they go to the null device and `Wait` cannot hang on a pipe. The timeout error is reported.
  - Ran: a nonzero exit. The error is wrapped.
  - Correct.
- **`readLoginToken` and `usableAt` against the old `accountAccessToken`** (`claudeengine/selfreading.go:133-180`)
  - Ran: a read error gives the same "read the credentials file" text. A token that does not decode or is empty gives `errNoAccessToken`. Zero expiry gives the token unchecked. An expiring token gives the same message.
  - The behaviour is unchanged.
- **`configuredBinary`** (`claudeengine/command.go:93-104`)
  - Ran: no dirs set returns `claude`. With dirs set, `loadConfigOrRefuse` returns its error.
  - `OperatorLaunch` is unchanged.
- **`signalFromPayload`, `AuthFailed`** (`claudeengine/signals.go:169-173`)
  - Ran: the error `authentication_failed` sets `AuthFailed`, and any other error leaves it false.
  - Correct.

**Findings**

1. **MEDIUM, design**, `internal/shuttleengine/claudeengine/loginrenew.go:149`, together with `internal/shuttleengine/loginrestart.go:378`.
   - Summary: after a failed again-renewal, the way forward the notice names never brings the session back. `restarted` stays true until a clean turn end, which a session whose login fails never reaches.
   - Trace: the operator runs ``lym claude login <n>``, which writes a fresh token T3. A later `AUTHERR` (from an `APIErrorRetries` re-send) calls `RenewLogin(again=true)`. `before` reads T3, the command leaves T3 in place, and `after.accessToken == before.accessToken` returns "the provider refused the login … again". The session is not restarted. `noticed` is already true, so no notice goes out either. The run ends `OutcomeAPIError` once its re-sends are spent.
   - Cause: the again check compares the token before and after this one call. It should compare against the token the last restart launched on.
   - Fix: record the token the restart resumed on, and treat any different unexpired token in the file as renewed.
   - Evidence: `loginrenew.go:133-134`, `loginrenew.go:149`, `apierrorretry.go:113-115`, `loginrestart.go:378` and `loginrestart.go:389`.
2. **LOW, design**, `internal/shuttleengine/apierrorretry.go:121-126`, `loginrestart.go:378`.
   - Summary: with `APIErrorRetries=0`, a failed renewal leaves the run stuck until its deadline. Nothing checks the login again after the operator logs in, so the session is never resumed.
   - The test row `AFailedLoginWhoseRenewalFailsKeepsTheSessionRunningAndNoticesItOnce` pins the timeout outcome.
   - The decision says only "not restarted" on a failure. This finding records that the notice's way forward does not recover the run by itself.
   - Evidence: `apierrorretry.go:122`, `apierrorretry.go:131-133`, and `accountrelaunch_test.go:180`.
3. **LOW, design**, `internal/shuttleengine/loginrestart.go:350-357`.
   - Summary: `loginWatch` lives only in memory on the `Run`. A re-attached `Wait` (`attach.go:90`) starts with `restarted=false` and `noticed=false`.
   - Trace: suppose the restarted session's still-unexpired renewed token is refused. After a re-attach, `again=false` takes the fast path at `loginrenew.go:134` and restarts once more. Every re-attach also sends another notice. The loop is bounded to one extra restart and one extra notice per attach.
   - Evidence: `loginrestart.go:350-357`, `loginrenew.go:134`, `attach.go:90`, and `run.go:420`.
4. **LOW, design**, `internal/shuttleengine/loginrestart.go:378`, `claudeengine/loginrenew.go:176`.
   - Summary: the renewal runs synchronously inside Wait's tick, for up to `loginRenewalTimeout` (30 s), once for every `AUTHERR` turn end whose token in the file is expired.
   - For that time Wait's liveness, deadline, dialog and edit-loop checks do not run.
   - With `APIErrorRetries>0`, each re-send's failure runs the command again even after it has already failed for that same expired token.
   - Evidence: `wait.go:446-458`, `loginrenew.go:113`, and `loginrenew.go:176-182`.

Tool calls: none. Everything I needed was already in the inherited context. I created no throwaway repository.
