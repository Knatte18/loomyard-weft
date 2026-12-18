---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

F2 and F4 are `decision`-class findings held by the parent; this report leaves them out.

## Changes

- F1: `_lym/landing/summary.md` gains a `## To check by hand` bullet naming `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` as not run, with the call that runs it. `lym loom validate-description` answered `ok: true`. Not committed, since the file sits under `_lym`.
- F3: `internal/shedengine/run.go`, in `Run` and `Step`, takes the run lock with `lock.AcquireWriteLockWithin(s.LockPath, lock.ProbeGrace)`, keeping the `!locked` refusal. Commit `ac05d9f50`.
- F5: `internal/battencli/dobbyreads.go`, in the docs of `childDriving` and `childHaltQuiet`, states the lock-record and marker conditions itself. Commit `bc66b22b7`.
- F6: `internal/dobbyengine/doc.go` keeps the waking sentence in the probe-tick bullet, with no added line. Commit `be0e160d8`.

`lym gate test --guards ./internal/battencli ./internal/shedengine ./internal/dobbyengine` passed in tier0, vet and tier1; `lym loom lint-comments` answered `ok: true`.
No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW: `goto.go:93`, `goto.go:256` and `failedstop.go:54` still take the same run lock with `TryAcquireWriteLock`.
  Disposition: deferred; no change made.
  The review's F3 fix says to leave them unless a caller runs them while the child runs, which no lens or I verified.
  The parent would close it by ruling whether Goto or the failed-stop path runs against a running child.

## Disputed

None.

## Deferred

None of the review's findings. The self-check's LOW above is the only deferred item.

## Handed to the parent

None.

## Rulings

None.
