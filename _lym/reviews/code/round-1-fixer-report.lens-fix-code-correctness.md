```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the fixer's change set (commit 8abb5a8b2).

**MEDIUM: F8's persisted `restarted` fact brings F6's defect back for a Wait re-attached in a new process**
- Changed text:
  - `internal/shuttleengine/wait.go`, where the login watch is seeded: `run.loginWatch = loginWatch{restarted: run.state.LoginRestartedAt != "", ...}`
  - `internal/shuttleengine/claudeengine/loginrenew.go#RenewLogin`, the `refused`/`refusedKnown` fallback.
- Summary: after a re-attach in a fresh process, an operator's `lym claude login` never resumes the session again. This is the case F6 set out to fix.
- Evidence, step by step:
  1. A session restarted after a renewal has `LoginRestartedAt` set in its record.
  2. A new lym process attaches and calls Wait. Wait seeds `restarted = true`, so the next failed login calls `RenewLogin(runDir, true)`.
  3. `resumedLogins` lives only in memory, so the new engine's set is empty and `refusedKnown` is false. The fast path `(!again || refusedKnown && ...)` is skipped.
  4. The fallback then sets `refused = before.accessToken`. If the operator stored token B, `before` is B and `refused` is B too.
  5. The command leaves B in place, so `after.accessToken == refused` and the call errors "refused ... again".
  6. A clean `SessionSignalTurnEnd` is the only thing that clears `restarted`, and a session that keeps failing its login never ends a clean turn.
- Before F8, a re-attach seeded `restarted = false` and the fast path accepted B. F8 combined with an in-memory-only F6 map makes the re-attach case worse than before.
- A sound fix keeps the token the restart resumed on reachable across processes. One way is to record a hash or fingerprint of it beside `LoginRestartedAt`. Another is to treat an unknown `refused` with `again` set as "compare against nothing" only when the record says a restart happened. Either needs a decision on where to keep it.

**LOW: when a renewal succeeds but the relaunch is declined, renewal and relaunch are retried on every poll tick**
- Changed text:
  - `internal/shuttleengine/apierrorretry.go`: `if watch.authFailed && run.loginWatch.renewalDue(...)`, where `authFailed` now stays set when the restart is unhandled.
  - `internal/shuttleengine/loginrestart.go#restartAfterLoginFailure`, the declined branch.
- Summary: `failedAt` is set only when `RenewLogin` fails. The declined branch has just cleared it with `watch.noticed, watch.failedAt = false, time.Time{}`. So `renewalDue` holds on every tick.
- Each tick then calls `RenewLogin` again (the fast path returns nil) and `relaunchUnderAccount` again, and logs the "did not begin" Warn each time. Before the fix, a declined relaunch was tried once per turn end.
- Evidence: `restartAfterLoginFailure` returns `handled=false` on `errRelaunchDeclined` without setting `failedAt`. `retryAPIError` clears `authFailed` only when `handled` is true.
- Possible fix: set `watch.failedAt = run.clock.Now()` on the declined branch too.

I checked these with no finding:
- `refusedResume` (F3) through `Runner.RefusedResume` and the load-turn caller: both pass a `RunState` that carries `Tented`.
- The load-turn notice (F4): `run.clock` and `run.runner.notifier` exist on the start path.
- `recordLoginWatch` takes `recordMu`, and no caller already holds it.
- `resumedLoginTokens` is nil-safe, and copying `Claude` shares the pointer, so vet's copylocks check stays clean.

The fixer's red-checks cover the three test rows it added or changed: each failed with its code broken (the transcript shows the failures).

I made no further tool calls and created no throwaway repositories.
