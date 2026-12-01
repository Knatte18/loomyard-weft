```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F16 and F17 proposals as the fixer carried them out.

Proposals fixed as proposed: F16 option (a), the accept-the-gap route, and F17, the `unrecordedUsageWaits` field with fold and clear.

**Findings**

1. **MEDIUM**, F17 clear on success (`usagelimitwait.go` `beginUsageLimitWait` and `finishUsageLimitWait`: `else if !stopped { run.clearUnrecordedUsageWaits() }`).
   - The clear runs after `updateRelaunchRecord` returns, in a separate lock hold from the fold.
   - A `stopForRelaunch` write could run between the fold and the clear. In-process that is the same goroutine, so there is no interleaving there.
   - The real hazard is an entry added in the finish failure branch after a fold. That branch runs only on error, and the clear runs only on success, so the two never overlap. No live bug.
   - Residual: `Run.Stop` from another goroutine sets `run.state = rs` but touches no unrecorded entries, so nothing is lost.

2. **LOW**, F17 `observePause` addition (`wait.go`).
   - The red-check showed the row still passes with this loop removed. The row pins the fold and clear only, so the loop is unpinned.
   - The case it covers is a successful write between failure and fold that is neither a begin nor a finish. That means `stopForRelaunch`'s relaunch mark, `updateRelaunchRecord` with no fold.
   - After that write `run.state` is reloaded from disk and lacks the wait. The loop keeps it counted, but no test exercises this path.
   - The reviewer's proposal asked the fixer to verify that the row fails once the `observePause` change is reverted. It does not, so the proposal's unverified fact does not hold for that part.

3. **LOW**, F17 fold on a terminal record.
   - When the record is terminal, `updateRelaunchRecord` returns `stopped=true` and the closure does not run. The unrecorded entries are neither folded nor cleared, which is harmless.

4. **LOW**, F16 doc row (`no-fake-other-modules.md` shuttlefake row).
   - The row says the usage-limit engines "go once the corpus holds a usage-limited turn-end recording". That is the sweep's condition and matches the review's fix text.
   - `stopReed` went into the `*Reed` row and `limitWaitEngine` and `limitReadingEngine` into the `*Engine` row. The review asked for `stopReed` "beside it under the `reedengine` verdict `real`", and the `*Reed` row carries exactly that verdict, so this holds.
   - The commit trailer names the five types and the missing corpus recording, as asked. No breakage.

5. **LOW**, test harness change, `runLimitWait`.
   - It now saves `run.json` before every `readOnlyRunDir` row. This changes the earlier read-only rows: reads inside the read-only directory now fail with a lock-open error instead of finding no record.
   - The full package run passed, so it breaks nothing today. It alters the fallback branch `!found` for those rows, which is now dead for them.

Only finding 2 is a gap against the proposal itself. The others are neutral observations, and I found no case where the proposed change is wrong.

**Tool calls:** none. My context already held every changed file and the test runs.
