```yaml
lens: code-correctness
outcome: reported
```

Task: review the code-correctness lens by running each function and branch the diff adds or changes on concrete inputs.

**Functions and branches, with the case run:**

- **`gateWatched`, watch nil or `Queue` nil:** the gate runs plainly and the answer is false. Correct.
- **`gateWatched`, `Lock.Owner` fails:** the mark is written with PID 0. `ReadGateMark` reads it as dead (`alive(0,"")`), so a joining run pre-verifies, while the leader still watches. Correct and logged.
- **`gateWatched`, window 0, `Gather.Sleep` nil or a full batch:** the mark is written with a zero `TakesUntil` and the gate is not watched. Correct.
- **`gateWatched`, joiner found and the gate is cancelled:** in `verifyrun.runTied` (run.go:154), any non-nil `cmd.Run` error with `ctx.Err()` set returns an error. `runAndRecord` (verify.go:519) passes it on as an error, and `checkResult` returns it at verifygate.go:379-380. A killed gate therefore never comes back as a failing Result with a nil error, so the stop counts. Correct.
- **`gateWatched`, joiner found but the gate exited on its own first:** `gateErr` is nil, so the verdict stands, `joined` stays false and nothing goes into `seen`. Correct.
- **`gateWatched`, parent ctx cancelled mid-gate:** the watcher's `Sleep` errors and returns "". The `ctx.Err()` guard returns false, and the caller fails on the error. Correct.
- **`gateWatched`, mark write or remove fails:** it is logged and nothing is stopped. Correct.
- **Data race check:** the watcher goroutine reads `fz.join.seen` while the gate closure writes only its own captured locals. `seen` is appended only after `&lt;-joiner`. No race.
- **`watchForJoiner` at the window's edge:** with now = until − 2s it sleeps 2s, reads the entries, finds no joiner and returns "" because `!now.Before(until)`. A failed `Entries` read gives "" and is logged. Correct.
- **Joining-run ordering:** `joinQueue` (finalize.go:384) writes the entry before `preVerify` reads the mark. A joiner that sees `TakesUntil` still ahead therefore already has an entry, and the leader's last read happens after `until`. Correct.
- **`joiningRun`:** I ran the cases for a full batch, a member, a run in `seen`, an entry with an outcome and a dead run. All are correct.
- **`leaderTakesRun`:** for a zero `TakesUntil`, `now.Before(zero)` is false. With `found` false the answer is false, and with another leader it is false. Correct.
- **`leftToLeader`:** a nil queue and a failed read both answer false. Correct.
- **`leadQueued`, `takeBatch` returns only the leader:** the answer is false and `watch` stays set for the lone gate. Correct.
- **`leadQueued`, `leadBatch` returns before any gate** (held leader, conflicted leader, or fewer than 2 chain commits): `watch` is cleared afterwards. Correct.
- **`leadQueued`, restart bound:** every restart needs a new slug outside `seen`, so the loop cannot run without bound. Correct.
- **`leadBatch`, the new `join.joined` check:** it comes after the `end` check, so a failed restore in `gateChainCommit`'s defer still ends the call. Bisection gates run with `watch` nil and never join. Correct.
- **`gateAndFix` / `checkGate`, joined:** they return nil with no fixer, and nothing is written to the verified-tree record. Correct.
- **`landUnderLock`, `retried` moved:** it is set only on merge-in-required. The join `continue` cannot reach `mergeOnGitHub`, because only a leader joins and a leader never has `landing.merge`. Correct.
- **`landUnderLock`, lone gate stopped after the locked merge moved the task head:** INCORRECT. See finding 1.
- **`Config.BatchRestart`, a value of -1:** it returns 0 and logs a Warn. Correct.
- **`ReadGateMark`, `RemoveGateMark` and `alive`:** an absent mark is no error, and a dead leader's mark reads as none. Correct.

**Findings:**

1. **BLOCKING, design.** Location: `internal/landingshed/finalize.go:688-693` (re-lead after a stopped lone gate), with `internal/landingshed/finalize_join.go` `leadQueued`.
   - **Summary:** a lone leader whose locked merge brought in parent commits is left out of its own rebuilt batch, but only after the whole chain gate has run.
   - **Evidence:**
     - `mergeParent` (finalize.go:1568-1593) makes a merge commit on the task branch when the parent moved.
     - The leader's queue entry keeps the `TaskHead` that `joinQueue` wrote before the lock; finalize_queue.go:60-80 writes it and nothing updates it.
     - When a joiner stops the lone gate, `leadQueued` takes the batch again and `leadBatch` gates the whole chain (finalize_batch.go:465).
     - `landPrefix` then checks `atEntryHead` for the leader (finalize_batch.go:876-879). The check fails, so the leader is left out and nothing lands.
     - On the rebuild, `members[0] != leader` returns false (finalize_batch.go:427). `leadQueued` clears `watch`, and the loop gates the leader alone again with no watch.
     - The joiner skipped its pre-verify, has no outcome, and gates again under the lock.
   - **Cost:** the stopped partial gate, plus a full chain gate that lands nothing, plus a full lone gate, plus the joiner's own gate. That is more than without the change.
   - **When it happens:** the parent moves between the leader's lock-free merge and its lock. This is the usual case for a run that waited behind a holder who landed, which is the scenario the feature targets.
   - **Fix:** watch the lone gate only when the locked merge left the task head at the entry's `TaskHead` (`mergedUpToDate`). Otherwise, rejoin or update the leader's entry `TaskHead` before taking the batch again.

Tool calls:
- Read finalize.go:1545-1614 (`mergeParent`), to confirm that a locked merge-in moves the task head. My context lacked its body.
