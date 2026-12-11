```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on a concrete case.

**Per function or branch: the case I ran, and whether it is correct**

- `pushledger.Update` (now reads only `Read(hubPath, key)`, writes or removes, no clear time):
  - entry absent and keep true: the file is created. Correct.
  - keep false on an absent file: `os.Remove` returns ErrNotExist, which is ignored. Correct.
  - mutate error: nothing is written. Correct.
  - an unreadable *other* entry: Update no longer fails, because it reads only its own key. That is an improvement and leaves no inconsistent state.
- `pushledger.SyncStatus` and `earliest`:
  - Empty ledger: oldest is zero, so 0m, and the interval falls back to base. Correct.
  - Entry with FirstOwed zero and one landing at +2m: `earliest(zero, zero)` stays zero, then the landing gives +2m, so 5m at +7m. Correct.
  - Landing whose `At` is zero: `earliest` ignores the zero b. Correct.
  - Held-only and Dropped-only entries are skipped by `Owed()`. Correct.
  - Unreadable ledger: the error is returned. Correct.
- `recordAttempt`, `pushErr == nil` branch on the board key (the new TestRun row): attemptedAt is fakeStart, the push takes 5s and the board stays ahead.
  - FirstOwed and LastAttempt both become fakeStart, and the next due time is fakeStart+60s, so the wait is 55s.
  - The row fails without the fix, since FirstOwed would stay at now−20h.
  - Correct.
- `recordAttempt`, `pushErr == nil` on a records target: `deps.Push` is `pushRun`, which pushes the run's branch tip, so every commit before attemptedAt went. Correct.
- `recordAttempt`, `pushErr == nil` on the board: `PusherSync` commits dirty files, then pushes. With pushes off, `boardAhead` reads only uncommitted changes, so the loop settles instead of recording. Correct.
- `recordAttempt`, `pushErr == nil` on a parent or landing target where `settleParent` ran:
  - A held push returns `errParentRefused` before `recordAttempt`.
  - An unsettled landing returns an owed error, which is not nil.
  - So nil means the pass pushed or origin already held the tips. Correct.
- `recordAttempt`, `pushErr == nil` on the landing target where `hasParentWork` is false: **not correct** (finding 1).
- `nextDue` after FirstOwed moves to attemptedAt, which equals LastAttempt:
  - For a records target, the milestone test becomes `milestone &gt;= LastAttempt &amp;&amp; milestone &gt; LastAttempt`, which is the old result.
  - The max-age base is `later(FirstOwed, LastAttempt)`, also unchanged.
  - Correct.
- `settleOwedPush` compare-and-delete: `recordAttempt` now rewrites FirstOwed as well, but it already rewrote LastAttempt, so the stale-snapshot guard still trips. Correct.
- `RecordLanding`, `PruneLedger`, `recordFailure` and `recordDeclined` without the `now` argument: the argument was used only for `Update`. Correct.
- `readEntries` skipping `retiredClearFileName`: covered by the new assertion in TestEmptyHub. Correct.

**Findings**

1. MEDIUM, design. `internal/runpusher/run.go:619-620` (`recordAttempt`, `pushErr == nil` branch).
   - **Summary:** a nil push result does not mean a push carried the target's commits. For the landing target, FirstOwed moves to the attempt even when nothing was pushed, so the sync field under-reports, which the change says it never does.
   - **Case:**
     - The landing target reads ahead from `fabricengine.UnsettledLandings` (`internal/runpusher/targetreads.go:46-55`).
     - `attemptPush` runs `settleParent` only when `hasParentWork` holds (`run.go:787-797`, `parent.go:681-697`). That is false when the ledger holds no landing, dropped landing or hand-over, and every landing commit's run is done.
     - The landing target's `deps.Push` is `func() error { return nil }` (`internal/loomcli/pusher.go:213`). So the attempt returns nil with nothing pushed.
     - `recordAttempt` then sets `FirstOwed = attemptedAt`, the target stays ahead, and the next pass does the same. FirstOwed trails "now" by one interval, so `SyncStatus` shows about 0–1m for as long as the branch stays unpushed.
     - Before the diff, FirstOwed held its first-owed time.
   - **Caveat:** this depends on `UnsettledLandings` reporting a landing whose run is done while the ledger holds none. I did not trace whether that state persists.
   - **Evidence:** `internal/loomcli/pusher.go:213`; `internal/runpusher/run.go:787-798`; `internal/runpusher/parent.go:681-697`; `internal/runpusher/targetreads.go:46-55`.
   - **Fix direction:** move FirstOwed only when the attempt pushed something, using `settleParent`'s `pushed` or the push seam's own outcome. Otherwise leave it.

Outside my lens, noted only: `dobbyengine.owedSince` (`internal/dobbyengine/pushsummary.go:227-231`) prefers FirstOwed over older standing landings. After a landed push that leaves landings standing, it now reports a later time than `SyncStatus`, which takes the earlier of the two.

I created no throwaway repositories.

Tool calls:
1. grep for the `Push` wiring and pushes-off handling in runpusher and loomcli: my context lacked how `deps.Push` is built for each target kind.
2. `internal/loomcli/pusher.go:195-232`, `internal/runpusher/targetreads.go:60-85` and `internal/runpusher/start.go:135-150`: my context lacked the board's pushes-off ahead read and the landing target's push seam.
3. `internal/runpusher/targetreads.go:30-60`: my context lacked the landing target's ahead read, which decides whether the no-op push loop is reachable.
