```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set.

Three findings, all `LOW`:

1. `LOW`: `internal/fabricengine/export_test.go:983`. The comment still says "`lockWaitWaiters` maps a weft write lock path to the channel its test waits on". The fix now signals the weft push lock path through the same map (`TestPull_ReplayWaitsOnThePushLockWithoutTheWeftWriteLock`), and it updated only the `AwaitWeftLockWaitForTest` doc just below.

2. `LOW`: `_lym/landing/summary.md`, `## Timings` table. The column header is "Step, run first", but the "Notify: listing the live strands" row was never run first; it ran after both lock-taking steps. The prose above says only each lock-taking step ran first.

3. `LOW`: `_lym/landing/summary.md`, the paragraph "The package doc states the rule in one place: …". It quotes only the pull and replay rule, while the fix added "A merge into a target fetches its code side before it takes the weft write lock" to that doc paragraph (`internal/fabricengine/doc.go:171`). The new merge bullet also sits apart from the other "What changed" bullets, split off by a blank line.

I found no other stale twin: the merge-sync wording in `doc.go`, `merge.go` and `mergeflow.go` agrees, and so do the `retryBoltPush` and `PushRecorded` docs.

Tool calls:
- One `grep` and `cat` for other text naming the merge fetch or the wait seam, the head of `lockwait_test.go`, and the edited `summary.md`: my context held neither the repository-wide matches nor the summary in its final form.
