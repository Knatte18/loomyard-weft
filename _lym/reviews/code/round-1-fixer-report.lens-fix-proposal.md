```yaml
lens: fix-proposal
outcome: reported
```

The fix-proposal lens challenged each fix made as proposed: F3, F4, F5, F6, F7 and F8. F1's check placement was not one, and F2 is the parent's decision.

**MEDIUM — F7: a declined relaunch is retried on every tick, not once per tentingCheckEvery**
- Text: `loginrestart.go` `restartAfterLoginFailure`, the `errRelaunchDeclined` branch; the `retryAPIError` gate `watch.authFailed && run.loginWatch.renewalDue(...)`; the doc line "While it stays pending, the renewal is tried again at most once per tentingCheckEvery".
- Case: `RenewLogin` succeeds, which zeroes `watch.failedAt`. Then `stopForRelaunch` returns an error, so `relaunchUnderAccount` wraps it in `errRelaunchDeclined` (`accountrelaunch.go:254`).
- The function returns unhandled and `authFailed` stays true. Because `failedAt` is zero, `renewalDue` is true on the next tick.
- So every Wait tick calls `RenewLogin` again, retries `stopForRelaunch` and logs the Warn again. Before the fix it was one attempt.
- A persistent stop error therefore causes a Warn and a stop attempt on every poll. That contradicts the stated bound in `apierrorretry.go`, `doc.go` and the summary.
- Fix: set `failedAt` on the declined path as well, or count a declined relaunch as a failed attempt.

**LOW — F8: `recordLoginWatch` writes the whole in-memory record through `saveState`, not a read-modify-write**
- Text: `loginrestart.go` `recordLoginWatch`, the `run.saveState()` call.
- `saveRunState` (`rundir.go:258`) is a blind `state.WriteJSON` of `run.state`. `updateRunState` and `updateRelaunchRecord` read the record under its lock and leave a terminal record alone.
- Case: a stop from another process records the run as stopped. Then Wait reads a clean turn end after a login restart, or sends the notice, and `recordLoginWatch` writes back its in-memory `Outcome` "running". That overwrites the stop.
- The review's fix named "run.updateRecord". The function that exists with that read-under-lock behaviour is `updateRelaunchRecord`.
- `setAPIContinued` already uses the same blind-write pattern, so the risk was there before. This fix adds new write sites, the notice and every clean turn end after a login restart, that can reach a record a stop made terminal.

No other proposal produced a breaking case:
- **F3:** the untented first-resume path is restored. `RefusedResume`, which the orch uses, goes through the same `refusedResume`.
- **F4:** the start notice persists `LoginNoticedAt`, and Wait seeds `noticed` from it. That is consistent with one notice per episode.
- **F6:** the token map is keyed by run directory and shared through a pointer, so struct copies keep one set. On a re-attach with an empty map it falls back to the token read before the command, which is the old behaviour.
- **F5:** recording the orch as left out is consistent with `restartOnTurnEnd`.

Tool calls:
1. Grepped `saveRunState`/`updateRunState` in `rundir.go` and the `errRelaunchDeclined` sites, to learn whether `saveState` locks and merges and where a relaunch is declined; my context showed neither function's body.
