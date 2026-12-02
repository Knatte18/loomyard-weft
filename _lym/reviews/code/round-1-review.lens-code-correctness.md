```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I traced every function and branch the diff adds or changes with concrete inputs.

**Function and branch list**

1. **`updateRelaunchRecord`, success on a non-terminal record.** Case: the held list holds one ended wait at offset 25, and the record has no waits.
   - The fold appends the wait, `change` runs, the write succeeds, `run.state` carries the wait, and the held list becomes nil.
   - Correct.
2. **`updateRelaunchRecord`, `!found`.** Case: the record is absent and `run.state` already holds the ended wait, which the failure branch of `finishUsageLimitWait` put there.
   - `rs = run.state`, then the fold runs `endOrAppendUsageLimitWait`. It finds offset 25, and `endUsageLimitWait` skips the wait because it is already `Ended`, so nothing is duplicated.
   - The write succeeds and the held list is cleared.
   - Correct.
3. **`updateRelaunchRecord`, failed read or write.** Case: the run directory is read-only.
   - `err != nil`, `run.state = previous`, and the held list is kept.
   - Correct.
4. **`updateRelaunchRecord`, terminal record (`errLeaveRunRecord`, so `stopped` is true and `err` is nil).** Case: the held list holds the ended wait, and a stop has made the record terminal without the wait.
   - `run.state = rs` reloads the record from disk, so the handle's copy loses the wait. No fold runs and the held list is kept.
   - `observePause` still counts the wait through the held list.
   - `finalize` then calls `saveState` with `run.state`, which lacks the wait, so the record never takes it. Nothing later folds the held list in.
   - The deadline is correct; the record is inconsistent. This is finding 1, and the behaviour predates the diff.
5. **`beginUsageLimitWait`, fold removed from the closure.** Case: the held list holds wait A, and a new limit arrives at offset B.
   - `updateRelaunchRecord` folds A, then appends B. That gives the same order and result as the old in-closure fold.
   - When `stopped` is true, the old code also skipped the clear, so the behaviour is unchanged.
   - Correct.
6. **`finishUsageLimitWait`, success.** Case: the record holds unended B, and the held list holds A.
   - The fold adds A, `endOrAppendUsageLimitWait` ends B, and the held list is cleared under `recordMu`, still held through the deferred unlock.
   - Correct.
7. **`finishUsageLimitWait`, failure.** Case: the write fails.
   - `updateRelaunchRecord` has already released `recordMu` and restored `run.state`. The branch takes the lock again and appends the ended wait to both `run.state` and the held list. It cannot deadlock, and the lock discipline holds.
   - Each offset is appended once, because `usageWait` is set to nil before the write, so a second finish cannot happen for the same wait.
   - Correct.
8. **Removal of `clearUnrecordedUsageWaits`.** Its only callers were the two removed branches, and the clear in `updateRelaunchRecord` runs under the same lock.
   - Correct.

**Findings**

- **LOW, design.** Location: `internal/shuttleengine/stop.go:85-89`, in the terminal-record branch of `updateRelaunchRecord`.
  - Summary: on a record a stop made terminal, the branch reloads `run.state` from disk, which drops the held ended wait from the handle's copy while the held list stays non-empty. The later `finalize` `saveState` (`internal/shuttleengine/wait.go:2072-2078`) then writes the terminal record without the wait, so the wait is never recorded for a stopped run.
  - `Runner.UsageLimitWaitWithin` readers, such as `dobbyengine/tidy.go:53`, undercount it.
  - The same thing happens after `Stop()` (`stop.go:49-60`), which reloads `run.state` and does not fold.
  - The behaviour predates the diff, but it contradicts the new doc line "the run holds such a wait apart until a write that carries it succeeds" only to the extent that no write ever carries it.
  - Evidence: `stop.go:81-99`, `wait.go:2072-2079`, `usagelimitwait.go:157-161`.

Tool calls: none.
