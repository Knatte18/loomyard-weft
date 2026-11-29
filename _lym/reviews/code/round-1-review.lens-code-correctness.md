```yaml
lens: code-correctness
outcome: reported
```

Task: run each changed function and branch of the diff on concrete inputs and report what is wrong.

**Per function or branch, the case I ran, and whether it is correct**

- `watchDeadline`, gate `lead &lt;= 0`: with `Lead=0` it returns at once and nothing is sent. Correct.
- `watchDeadline`, gate `run.covered`: it returns while a pause covers the run, then re-evaluates against the moved `run.deadline` on the first uncovered tick. Correct.
- `watchDeadline`, `left &gt; lead || left &lt;= 0`:
  - With 5m left and a 1m lead it waits.
  - With `left == 0` exactly it does nothing; the loop's `After(deadline)` exit comes the tick after.
  - With a lead longer than the timeout it fires on tick 1 with `left = Timeout`.
  - Correct.
- `watchDeadline`, `!noticed` with a nil notifier: it marks the notice sent and sends none. Correct.
- `watchDeadline`, `!noticed` when the notifier returns an error: the error is logged, `noticed` stays true and the notice is not retried, which matches its doc. Correct.
- `watchDeadline`, strand name: an empty `StrandName` falls back to the GUID through `cmp.Or`. Correct.
- `watchDeadline`, retry spacing when the session stays busy mid-turn: **wrong**, see F1.
- `watchDeadline`, a `sendWithin` failure with a `*PausedError`, `ErrSessionBusy` or not-landed: it logs at Info and retries later, and `typed` stays false. Correct.
- `watchDeadline`, the `left` named in the typed line: computed before `sendWithin`'s idle wait, so it can be stale. LOW, see F2.
- `watchDeadline`, a pause after `typed`: **wrong** at LOW, see F3.
- `watchDeadline`, a session in the issue's state (turn ended, waiting on background shells): `RunningTurn()` is false for that cause (`sessionstate.go:66-68`), so the session reads idle and the line lands and gives the session a turn. Correct.
- `deadlineParentNotice`:
  - With an empty `limitKey` it returns the base sentence.
  - With a key it appends the raise advice.
  - The output is one line with no newline.
  - Correct.
- `deadlineSessionLine` with `left=1m0s`: it renders "stopped in 1m0s," and holds no newline, so `validateSendText` passes. Correct.
- `Wait` resetting `deadlineWatch{}` per `Wait`: `Wait` runs once per `Run` (`RunGated`, `attachAndWait`), and `Attach` builds a fresh `deadline`. No duplicate notice within one `Run`. Correct.
- `seatSpec`: the chair gets `table.DeadlineNotice` and an advisor gets the zero value. Correct.
- `DarnTable`: the lead is `cfg.WriterTimeoutNoticeMin` minutes, and `LimitKey` is `keyName("writer_timeout_min")`, which gives `darn.writer_timeout_min`. Correct.
- `LoadConfig`:
  - -1 is refused and names the key.
  - 0 and 200 load.
  - A layer that lacks the key gets the template's 15 through the stack.
  - Correct.

**Findings**

- **F1 — MEDIUM, design.** `internal/shuttleengine/deadline.go:94-98`. The 30-second spacing is measured from the start of an attempt, so it does not space attempts against a session that stays busy.
  - Each attempt sets `watch.lastTry = now` before `run.sendWithin`.
  - `sendWithin` → `sendVerified` → `awaitIdleSession` can block up to `send_ready_timeout_s` (60 by default, `send.go:212-235`; template line 9) before it fails with `ErrSessionBusy`.
  - On the next tick `now - lastTry` is already about 60s, more than `deadlineLineRetry`, so the next attempt starts at once.
  - Case run: a writer busy in one long turn through the whole 15-minute lead. The wait loop sits inside `awaitIdleSession` about 60s out of every 61s. Event polling, `watchDialog`, `watchEditLoops`, gate rechecks and liveness are held off for most of the window.
  - That is the exact effect the comment at `deadline.go:15-16` says the spacing prevents.
  - Evidence: `deadline.go:94-98`, `send.go:212-235`, `wait.go:325-471` (tick order).
  - Fix: stamp `lastTry` from `run.clock.Now()` after `sendWithin` returns, so the spacing runs from the end of the last attempt.
- **F2 — LOW, design.** `internal/shuttleengine/deadline.go:78-98`. `left` is rounded once before `sendWithin`, whose idle wait can take up to 60s.
  - The typed line can say "stopped in 1m0s" when the real time left is near zero.
  - Evidence: `send.go:212-215` caps the wait only at the run deadline.
  - Fix: name the deadline's wall-clock time in the line, or bound the lead's wording to "about".
- **F3 — LOW, design.** `internal/shuttleengine/deadline.go:70`. After the line is typed (`typed=true`), a pause or machine sleep that moves `run.deadline` out (`observePause`, `wait.go:502`) makes both warnings false.
  - The parent's notice and the session's line said "stopped in N".
  - Nothing warns again when the moved deadline comes within the lead.
  - Case run: warned with 10m left, then a 1h pause; the run is stopped about 1h10m later with no second warning.
  - Fix: record the deadline the warning was given for, and re-arm once `run.deadline` moves past it by more than the lead.

Tool calls:
1. Read `busyReading` in `send.go` (L249-330) and grepped the background cause, to learn whether a session waiting on background shells reads as busy to the send. The manifest stopped at `awaitIdleSession`.
2. Grepped `SessionCauseBackground` and `sessionReadiness` callers, to find the predicate that readiness uses for a background-busy state.
3. Read `sessionstate.go` L55-75 (`RunningTurn`), to confirm that a turn ended on background work is not a running turn.
