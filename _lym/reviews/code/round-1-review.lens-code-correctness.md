```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes step by step.

**Functions and branches, the case run, and the verdict:**

1. **`boundAPIErrorStall`, first limit read (`apierrorretry.go:227`).**
   - Case: a fresh stall with `limitRead` false at `stalledFor` 29s. Nothing happens. Correct.
   - Case: the same stall at 30s with the limit readable. `readStallLimit` sets `limitRead` and `limited` true, then `takeAPIErrorLimit` runs. Correct.
   - Case: the same stall at 30s with the limit entry not yet landed. `limitRead` becomes true and `limited` stays false, so the switch falls through to the ordinary cases. Correct.
2. **`case watch.limited` (`:231`).**
   - Case: a limited stall that `takeAPIErrorLimit` left unhandled (engine with no `AccountSwitcher`, a failed switch, or a declined relaunch).
   - On every later tick the first `if` is skipped because `limitRead` is true, and this case returns at once. There is no re-send and no end, and the switch is not asked again, matching the doc comment.
   - The re-read at `:240` is unreachable once `limited` is true. Correct.
3. **Second read before acting (`:240`).**
   - Case: the limit was unreadable at 30s and lands at minute 5. The bound is reached at 10 min, `readStallLimit` now returns true, and the limit is taken instead of re-sent. Correct.
   - Case: the read is still false. The re-send goes out as before. Correct.
   - Case: a re-sent turn's new failure, `resent` with `offset != resentOffset`. The new signal reset `limitRead` and `limited` (`:156`). At 30s the first `if` reads the limit; when it is not limited, the `:237` case no longer holds, `:240` reads again (false), and the run ends `api-error`. This is the old behaviour.
   - Case: the same stall standing 10 min past the re-send. `:240` reads the limit before ending. Correct.
4. **`limitRead` reset.** Its only writers are `:156`, where every new API-error turn end resets it, and `readStallLimit`. The other path that rebuilds the watch, `reseedAfterRelaunch` (`accountrelaunch.go:194`), gives a zero value. Wait entry (`wait.go:324`) does the same. Correct.
5. **`takeAPIErrorLimit` → `limitWaits` (`apierrorretry.go:286`).**
   - `switchAccountAtLimit` sets `handledOffset` to `watch.offset`.
   - The guard holds (`pending` is true and `cursor &gt;= offset`), so `pending` becomes false and `errors` drops by one.
   - It records the wait, then `clearAPIErrorResend` runs, then `beginHeldWait`.
   - Next tick: `cursor = max(cursor, handledOffset)` and `pending` is false, so `retryAPIError` returns at `:174`. The same turn end is neither re-read nor re-handled.
   - `advanceUsageLimitWait` sends `usageLimitResumeLine` once at the reset and ends the wait. A turn start before then ends it with no send.
   - A re-attach restores `handledOffset` from the recorded wait (`usagelimitwait.go:171`).
   - The offsets agree: `signalEndOffsets` gives the position past the line, as `turnEndLineEnd` and the held path do. Correct.
6. **`takeAPIErrorLimit` → `limitSwitched` (`:283`).** `clearAPIErrorResend` runs before `reseedAfterRelaunch`, so the record's re-send is cleared while `stallResentAt` is still set. With the order reversed the record would keep a stale `APIErrorResend`. `reseedAfterRelaunch` keeps `handledOffset`. Correct.
7. **`takeAPIErrorLimit`, `finished` (`:279`).** A relaunch whose startup fails returns the Result and true, which goes back through `retryAPIError` to Wait. Correct.
8. **`takeAPIErrorLimit`, `limitUnhandled`.**
   - A switch error: the switch is asked once, not retried, and the stall stands.
   - `errRelaunchDeclined`: `handledOffset` is restored, `pending` stays true, and the stall stands under branch 2.
   - A covered run never gets here, because `retryAPIError` returns at `:174` first. Correct.
9. **`switchAccountAtLimit` with the synthetic `heldTurnEnd`.** It reads only `held.raw` (through `usageLimited`, `SwitchAccount` and `beginUsageLimitWait`) and `held.offset`. `message` and `background` are never read on this path. Correct.
10. **Double hand-over, for an engine whose limit line is both a Stop event and a signal.**
    - The held path in `wait.go:370` runs before `retryAPIError` in the same tick, and it moves `handledOffset`.
    - If the watch read the line a tick earlier, the decrement guard clears `pending`.
    - Only an event poll failing for 30s or more could make both paths take the same turn end. That needs a sustained read failure that `maxEventsReadRetries` already bounds, so I raise no finding.
11. **Test row `AnAPIErrorStallOnTheLimitInARunWithNoReSendsIsWaitedOutAndReSentOnceAfterTheReset`.**
    - With `signalOnly`, the parser yields no held turn end and `retries` is 0, so only the new path can reach the switch.
    - The fake's reset is read at the switch time, `fc.Now()` at 30s, which gives 30s+5min. The run's deadline (2 min) excludes the wait from 30s.
    - It asserts the single typed resume line, its time, one switch ask and one ended wait. It exercises the hand-over and checks what its name says. Correct.
12. **Renamed rows in `apierrorretry_test.go:159,163`.** `sessionFakeEngine` has no `AccountSwitcher`, so `takeAPIErrorLimit` returns `limitUnhandled` and the stall stands until the deadline, as the new names state. Correct.

**Findings:** none. I found no wrong result, swallowed error or inconsistent state on any path the diff adds or changes.

Tool calls: none. I created no throwaway repositories.
