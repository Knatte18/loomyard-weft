```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the code this round's fix changed.

One finding.

**LOW**: the `case stop.ResumeStop:` row in `internal/sheddriver/driverules.go`, and "re-step, however often" in `internal/sheddriver/doc.go`. The resume re-step now has neither a cap nor a `Wait`, so it can spin if the dead loop's record is never consumed.

- **Path:** `deadLoopStop` (`internal/shedverbs/loopwait.go:627-680`) writes the envelope to `spec.Loop.EnvelopePath`. If that write fails, it logs, prints the `resume_stop` envelope and returns without reaching `deliverEnvelope`.
- **Why it repeats:** the pid record then stays on disk with no envelope. `loopStartRefusal` (`loop.go:653-668`) refuses a new loop over such a record, so the next step reports the same dead loop again.
- **Effect:** `decideDrive` answers it with an immediate re-step every time. Before this change the second re-step reached a hand-back. It takes a persistent write failure on that one path, such as bad permissions.
- **Not run:** I traced this by reading the code and did not reproduce it.

The rest of the changed code held up on the inputs I traced:

- **Settle record:** `ResumeStop` on `SettleRecord` is additive, and `RestepRecorded` and `CountAtRow` behave as before.
- **Re-step counting:** `repairCount` skips resume records. `lastRestepAt` still counts them, as every re-step did before this change.
- **Tests:** each new or changed assertion was seen failing with its code broken, in the parent's red-check runs.
- **Helper process:** the dobby helper in `TestMain` returns before any other setup runs, and its waits are bounded.

Tool calls beyond the inherited context, all reads; I created no throwaway repository:

1. `grep` of `internal/shedverbs/loop.go` for the dead-loop handling, which my context did not show.
2. Read of `loopStartRefusal` in `loop.go` and a `grep` for `deadLoopStop` across `shedverbs`, to see whether a dead loop's record blocks the next loop.
3. Read of the body of `deadLoopStop` in `loopwait.go`, to see what happens when the envelope write fails.
