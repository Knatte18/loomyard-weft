```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal points of the board entry, which is the whole answer key here.

**Decisions.** The record has no `Added after Discussion` entries. The goal points are:
- **G1.** Keep an ended wait in memory until a record write that includes it succeeds, so the next successful `updateRelaunchRecord` write no longer drops it (Seen plus Idea, first half).
- **G2.** Add a test where two writes fail and the third carries the ended wait (Idea, second half).

**Changes mapped to decisions.**
- **C1.** `stop.go` `updateRelaunchRecord` now folds the held waits into every write and clears them on a successful write the stop check let through. Its doc comment gains two lines. Traces to G1.
- **C2.** `usagelimitwait.go`: `beginUsageLimitWait` and `finishUsageLimitWait` no longer fold or clear the held waits, `clearUnrecordedUsageWaits` is deleted, and the failure-branch comment is reworded. Forced by C1, since the fold and clear moved into the shared writer and the old helper lost its only callers.
- **C3.** `run.go` gains one comment line on `unrecordedUsageWaits` saying a successful write carries and empties it. Forced by C1, which changed when the field is emptied.
- **C4.** `usagelimitwait_test.go` adds `TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut`: the begin and end writes fail, and the third write, a relaunch mark, must carry the wait. Traces to G2.
- **C5.** Commit 6e051a74f re-breaks the comment in `finishUsageLimitWait`. It is part of C2's lines.

**Decisions mapped to changes.**
- G1 is built by C1, with C2 and C3 forced by it.
- G2 is built by C4.

**Findings.** None. Every change traces to G1 or G2 or is forced by C1, and each goal point is built. Evidence: `.lym/burler/review-910041595/diff/001-internal-shuttleengine.diff:17-153` and `_lym/discussion/decision-record.md:3-12`.

Tool calls: none. No throwaway repositories created.
