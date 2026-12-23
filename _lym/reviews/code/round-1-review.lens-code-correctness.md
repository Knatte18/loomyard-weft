```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's changed code (read-only).

**List: function or branch, case run, result**

`finalize_outage.go`
- `gateUntilJudged`:
  - Refused, refused, passed: pauses 2 and 4 min, one hold, one notice, returns nil. Correct.
  - `end` set, or a joiner on a repeat: returns at once. Correct.
  - Unreadable or empty log: not repeated, treated as judged. Correct.
  - A refusal that time cannot mend, such as a gate config error envelope: repeats until ctx ends with the lock held. This is what the Goal asks. A pause request does not end it.
- `gateAlone`: pre-verify makes one call; an error from `checkGate` becomes `fail`; a repeat passes the same watch. Correct.
- `pauseBeforeGate`: ctx cancelled, and a Sleep error with a live ctx. Correct.
- `holdPlace`: nil queue, no entry, read error. Correct.
- `tellOutage`: nil Notify, FarmFault, failed send. Correct.
- `gateChainCommit` repeats: the detach is restored on each call; a prefix call has a nil watch, so no stale `joined`. Correct.
- `gateStop`, `judgeBatchGate`: a no-failed-run result under the lock can no longer reach them. Correct.

`finalize_stand.go`
- `mayStand`, `stands`: no lock, no seams, already stood, parent holds the work. Correct.
- `standBehindQueue`: empty queue, failed queue read, pull request run with no entry, failed outcome already set. Correct. Two such runs do not wait for each other.
- `waitBehindQueue`:
  - Empty `behind`, all runs landed, one landed (poll reset), free limit reached, ctx ended. Correct.
  - Ended by a pause: incorrect, finding 4.
- `standPaused`, `queuedRuns`: nil `PauseCovered`, failed read, dead owner. Correct.

`finalize_moved.go`
- `fixFailure`, `takesMovedParent`: unmoved, moved at counts 0, 1 and 2. Correct. The reset per fixer session stays bounded, since each session charges an attempt.
- `endPassForParent`: pre-verify, lone gate, no lock store. Correct. Batch culprit: finding 3.
- `parentMoved`, `parentTipToMerge`: no record, empty tip, failed fetch, pushes skipped, no upstream, behind, diverged, ahead and owed, ahead with the local tip merged. Correct.

`finalize.go`, `fixerrun.go`, `finalize_preverify.go`, `finalize_batch.go`
- `gateAndFix` switch: passed, spent, failed, passed with a pending review. Correct.
- `runFixer`, `fixerEndFixed`: correct. `fixerEndParentMoved`: incorrect, findings 1 and 2.
- `fixerSession.judge`: spent is checked before moved, so no attempt is lost. Correct.
- `preVerify` with `lockFreed`: runs the pass again. Correct.
- `stepAfterBisection` with `lockFreed`: ends the batch. Correct.
- `othersQueued`, `leadsBatch` on a read error: the error is returned. Correct.

`finalize_gather.go`, `landingrecord.go`
- `runsDue`: held and live is skipped, held and dead is waited for. Correct.
- `keepTaskTip`, `taskTipBeforeMergeIns`: empty record, old record with only `KeptTip`, later merge-in, no `KeptDir`. Correct.

**Findings**

1. **MEDIUM, design**, `internal/landingshed/finalize.go:1226-1237`: a fixer change that still fails the gate is let through as judged, so its lines drop out of the fix cap.
   - Case: turn 1 changes 80% of `FinalizeFixMaxLines`, the gate fails and the parent has moved. `judgeFixerChange` is under the cap, so `letThrough` sets `Judged = head` (1267-1268).
   - The next pass merges the parent. `rebaseAfterParentMerge` sees `merge.TaskHead == rec.Judged` and sets `Baseline` to the merge commit (1166-1173).
   - Turn 2 changes another 80% and passes. `LineChange` measures turn 2 alone (1277), so 160% of the cap lands with no fix review.
   - With an unmoved parent, both turns are measured from one baseline.

2. **MEDIUM, design**, `internal/landingshed/finalize.go:1234`: the same call runs a fix review on a change whose gate just failed.
   - Case: turn 1 is over the cap, its gate fails and the parent has moved. `judgeFixerChange` goes into the review loop (1297-1327) before the parent is merged.
   - Each rejection uses a review round and starts another fixer session through `runFixer` (1317-1322). At the round cap the row halts with `HaltFixReviewRounds` (1314-1315).
   - So the moved parent brings fixer turns, or a halt, before the merge that might have fixed the failure. The Goal asks for the merge and gate first.

3. **LOW, design**, `internal/landingshed/finalize_moved.go:43-48`: a batch culprit sent back for a moved parent keeps its `failed` outcome after the new gate would clear it.
   - `bisectBatch` sets the outcome (`finalize_batch.go:554`), and `failAsCulprit` ends in `fixFailure` (603).
   - The next pass reads `queueAlone` (`finalize_queue.go:166-167`). With no fixer change, `decideLead` answers no (`finalize_batch.go:250-253`), and `stands()` is false (`finalize_stand.go:58-60`).
   - The run therefore lands alone ahead of the queued runs, and each of them merges and gates again.
   - It needs a parent moved by a push from outside this hub's lock, so it is rare.

4. **LOW, design**, `internal/landingshed/finalize_stand.go:136-138`: a pause that ends the wait loses the run's place behind the queued runs for good.
   - `stood` is already true and `behind` is cleared (104, 120), so the run never waits again before its next fixer session.
   - The next pass also asks for the lock with `front = true` (`finalize.go:351`).
   - After a hub-wide pause lifts, the lone run can take the lock ahead of the runs it stood behind, which the wait exists to prevent.

**Tool calls** (5 batched in one message, then 1)
1. `finalize_outage.go` and `finalize_moved.go`: the summary had dropped the code and line numbers.
2. `finalize_stand.go` and part of `landUnderLock`: same reason.
3. `Call`, `gateAndFix`, `runFixer` and `judgeFixerChange`: same reason.
4. Batch, gate, join and queue functions: same reason.
5. Pre-verify, merge, fixer `judge`, `runsDue` and landing record functions: same reason.
6. `rebaseAfterParentMerge`, `decideLead`, `decideQueueAction`, `KeptDir` users and commit messages: callees one hop on, whose bodies the summary lacked.

I created no throwaway repository, changed no file and ran no test. All cases were traced by reading.
