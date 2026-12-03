```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete case.

**Cases run**
- `waitForAccountRoom`, engine without `LaunchRoomKeeper`: returns nil. Correct.
- `waitForAccountRoom`, spec with `ResumeSessionID` set: returns nil. Correct.
- `waitForAccountRoom`, ask returns an error: wrapped and returned before any run directory exists. Correct.
- `waitForAccountRoom`, refused 3 times then admitted: asks at gaps of 15s, 30s and 60s. `since` is set once, so stderr and the log get one line, and the admission is logged. Correct.
- `waitForAccountRoom`, a pause set while it waits: not re-checked after admission. Wrong, see finding 1.
- `start`, fresh spec: waits once before the sweep and the attempt loop. Correct.
- `start`, interrupted resume whose resumed session never comes up: falls back to `freshSpec` inside the loop without waiting. Wrong, see finding 2.
- `start`, retry attempt 2 after the provider died before its first input: no new ask. Attempt 1's `Prepare` already took the reservation, so attempt 2 settles by a plain auto pick. Wrong, see finding 2.
- `ReserveLaunchRoom`, prime worktree, or no name or hub: admitted, nothing written. Correct.
- `ReserveLaunchRoom`, worktree under a letter with a login: `toldCandidates` gives `auto=false`, so admitted. Correct.
- `ReserveLaunchRoom`, worktree under a letter without a login: the `checkLogin` error refuses the start early. This matches what `Prepare` would refuse. Correct.
- `ReserveLaunchRoom`, `loadAccountConfig`, `accountContext` or `machineDir` fails: error returned, nothing written. Correct.
- `ReserveLaunchRoom`, `auto` with dobby's open, untaken reservation: `holdsPending` admits at once and drops the wait, with no second reservation. Correct.
- `ReserveLaunchRoom`, `auto` with the reservation older than `reservationLapse` (10 min): `holdsPending` is false, so the ask is judged normally. Correct.
- `ReserveLaunchRoom`, two launches in one worktree asking concurrently: the second is admitted on the first one's untaken reservation and never gets one of its own. Wrong, see finding 3.
- `ReserveLaunchRoom`, `auto` with every account refusing: the ledger keeps the original reservations plus the wait (`Since`=`AskedAt`=now). The answer names the account, forecast and reason. Correct.
- `ReserveLaunchRoom`, `auto` with no logged-in candidate: the `noLogin` error is returned, wrapped with the worktree. Correct.
- `ReserveLaunchRoom`, `auto` admitted: the `judged` ledger holds the reservation, the pick and the pruned records, and the wait is dropped. Correct.
- `ReserveLaunchRoom`, admitted, then `Prepare` fails before `resolveLaunchAccount` (for example `resolvePromptCacheTTL`): the reservation stays untaken until `reservationLapse`. The next ask is admitted on it and the following `Prepare` takes it. It is bounded and does not double-count. Correct.
- `withLaunchWait`, earlier wait asked 1 min ago: `Since` is kept. Earlier wait asked more than 3 min ago: `Since` restarts. No earlier wait: appended. Correct.
- `withoutLaunchWait`, no match: slice unchanged. Correct.
- `launchWait.lapsed`, ask gap at most 60s plus the ask's own time against `launchWaitLapse` of 3 min: an active wait never lapses. Correct.
- `pruneRecords`: lapsed waits are dropped on every ledger write (`recordLaunch`, `recordPick`, an admitted ask), so the list stays bounded. Correct.
- `launchWaits`: other hubs and lapsed waits are filtered out, sorted by `Since` then worktree, `Since` converted to UTC. Correct.
- `AccountOverview`, `launchWaits` fails to read the ledger: the whole overview errors. This matches the overview's other reads of the same files. Correct.
- `admitAndReserve` extracted from `ReserveAccount`:
  - kind and model now come from `session`, which carries the same values as before;
  - hub and worktree now come from `c.worktree`, which are the same values;
  - on refusal and on `noLogin` the unmodified ledger is returned, as before;
  - on admission the `judged` ledger has the same content.
  Behaviour is unchanged. Correct.
- `AccountLines`, a wait with an empty forecast: the `, forecast` part is left out and the line ends with `, for &lt;minutes&gt;`. Correct.
- `waitForAccountRoom`'s stderr line, account letter: `hubCandidates` always gives a letter, so the line is well formed. Correct.

**Findings**

1. **MEDIUM**, design.
   - **Location:** `internal/shuttleengine/run.go:672-677`.
   - **Summary:** A launch admitted after a long account-room wait starts even if a pause began during that wait.
   - **Evidence:** `waitWhileCovered` runs once, before `waitForAccountRoom` (`run.go`, the `start` body). `waitForAccountRoom` (`internal/shuttleengine/accountroom.go:50-76`) never re-checks the pause. A wait can last hours, so a hub paused in the meantime (for example by a hibernate request waiting for every session to pause) gets a fresh session started under the pause.
   - **Fix direction:** Re-check the pause after admission, or wait on account room before `waitWhileCovered`. The second option still leaves a gap, so the first is the one that closes it.

2. **MEDIUM**, design.
   - **Location:** `internal/shuttleengine/run.go:677-705`.
   - **Summary:** Two fresh-launch paths inside `start` skip the account-room wait: the fallback after a failed interrupted resume, and every retry attempt.
   - **Evidence:** Resume fallback: `waitForAccountRoom` returns at once for the resuming spec. When the resume never comes up, the loop switches to `freshSpec` (`spec, resumeWarning, transcriptCopied, resuming = freshSpec, …`) and launches it with no ask.
   - **Evidence:** Retries: attempt 1's `Prepare` took the admitted reservation (`takeReservation`, `accountreserve.go:140-166`, `mayTakeReservation: !resume` in `claudeengine.go:233`). Attempt 2 finds nothing to take and settles by `settleRow`'s ordinary auto pick, which falls back to a refusing account. That is the behaviour the goal forbids.

3. **MEDIUM**, design.
   - **Location:** `internal/shuttleengine/claudeengine/launchroom.go:90-94`, the `holdsPending` early return.
   - **Summary:** Two concurrent fresh launches in one worktree can both be admitted on room for one; the second then starts on whatever auto pick gives it.
   - **Evidence:** Launch A is admitted and writes an untaken reservation R. Launch B asks before A's `Prepare` takes R, sees `holdsPending` true, and is admitted without a reservation of its own. A takes R. B's `Prepare` finds nothing and settles by `settleRow`'s plain auto pick, possibly on a refusing account. This contradicts the change description's claim that two waiting launches cannot both start on room for one.
   - **Also:** the per-worktree `launchWait` record is shared, so B's admission drops A's still-running wait from the overview until A's next ask recreates it with a new `Since`.
   - **Location of the claim:** `_lym/landing/summary.md`, "Design decisions".

4. **LOW**, design.
   - **Location:** `internal/shuttleengine/accountroom.go:74`.
   - **Summary:** A start held for account room has no stop path: `r.clock.Sleep` takes no cancel, and no strand exists yet for a stop to reach, so only killing the process ends a wait that can last hours.
   - **Evidence:** The change description lists this under "To check by hand", matching the pause hold. I kept it LOW because the precedent exists, but the account wait is far longer than a pause hold usually lasts.

Tool calls: none. No throwaway repositories were created.
