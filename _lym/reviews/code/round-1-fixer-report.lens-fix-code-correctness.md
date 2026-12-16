```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's code changes, mainly `tearDownLeftover` (F1, F3).

**MEDIUM — F3's `RefuseWhenBusy` does not stop a resumed driver from being ended.**
- Changed text: `RefuseWhenBusy: pair.Kind == dobbyengine.LeftoverHaltedReview` in `tearDownLeftover`. The same request sets `Verdict: fabriclayout.EntryEnded`.
- `internal/pairteardown/skip.go:34`: an `EntryEnded` verdict makes `driverChecksSkipped` return true. `EndSession` then skips `waitQuiet` (`teardown.go:319-336`), the only place `RefuseWhenBusy` refuses a busy driver (`teardown.go:666`).
- `EndSession` goes on to `endOwnedBeforeSession` (`teardown.go:382`), which ends the pair's registered processes before it looks at `RefuseWhenBusy`. A resumed driver that is a registered process is already ended by then.
- The refusal at `teardown.go:388` and `406` only fires for survivors, or for a lock still held after that end.
- Concrete input: the dobby reads the view, the operator resumes the halted review, and the teardown runs with `EntryEnded` and `RefuseWhenBusy` true. The driver is skipped by `waitQuiet`, killed by `endOwned`, and the lock is then free, so the teardown removes the pair. The race the review described is still there.
- The race is only closed by a check that runs before `endOwned`. Dropping `Verdict: EntryEnded` for the halted review so `waitQuiet` runs is one option, but I did not check whether that changes the other driver checks. A `RefuseWhenBusy` that never fires also leaves a misleading comment above that line.

**LOW — F1 logs the Warning only; a halted review's batten record still outlives its pair.**
- The code now keeps `result` and logs `result.Warning` at Warn in `tearDownLeftover`.
- The Warning is only set when `BattenFollowUp` is non-empty (`teardown.go:645-647`).
- For a halted review the Warning is the line that names `lym batten cancel`, so the record stays and the dobby's run list keeps the run (the stale-record premise of F1). The fixer-report must record the clearing as deferred to the parent.
- On the retry path (a pair already gone), the logged Warning is lost. I saw no loop dedup, so each retry may log again.

No other correctness issues. The edit compiles and the call path is sound: an error returns before the Warning check, and the Warning check returns nil. The Request doc rewording in `teardown.go` and `removal.go` is accurate. The ratchet matches `wc -l` at 1274, as the fixer's `wc -l` showed. No tests were added or changed, so there is nothing to red-check.

Tool calls: 3, no throwaway repositories created.
- `grep` of `teardown.go` for `Verdict`/`RefuseWhenBusy`: my context lacked where the request fields are read.
- `Read` of `teardown.go` lines 296-420: my context lacked `EndSession` and `endOwnedBeforeSession`.
- `grep` of `driverChecksSkipped` (`skip.go`): my context lacked whether `EntryEnded` skips the driver checks.
