```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Set per change**

| Change | Set found | Covered |
|---|---|---|
| No-failed-run gate repeats under the lock (`gateUntilJudged`; `judgeBatchGate` signature; chain rerun cap removed) | Both `judgeBatchGate` callers (`finalize_batch.go:477`, `:538`); `gateStop`; `HaltNoFailingRun`, `Transient` and their tests; `landingqueue/doc.go`; `landingshed/doc.go`; `docs/overview.md`; `docs/gate-farm.md`; PATTERN-landing "Late arrival" and "No failed run"; PATTERN-daemon-wakeups; the guard test's file list | Yes. The searches found no leftover mention of `chainGateReruns` or a rerun cap. |
| `HaltNoFailingRun` now only follows a fixer's turn | `handback.go`; `fixerrun.go`; `verifygate.go:658`; `docs/gate-farm.md`; `handback_test.go` | Yes |
| `Held` set while the process lives | `runsDue` and its test row; `Prune`; the `queue.go` comment; PATTERN-landing | Yes |
| `Notify` has a new caller | The `deps.go` doc; the `landingdeps.go` wiring | Yes |
| Runs wait behind the queue (`standBehindQueue`, `waitBehindQueue`) | `landingshed/doc.go`; `docs/overview.md`; PATTERN-landing "Behind the queue"; PATTERN-daemon-wakeups | Yes |
| The same wait is recorded as `lock_queue` | `landingwait` package doc and kind doc; `reportengine/timingwaits.go`; `landingshed/doc.go`; the `docs/overview.md` package row | **No**, finding 1 |
| The same wait sets outcome `failed` on a run nothing failed | `OutcomeFailed` and `Entry.Commit` docs; `keepOutOfBatches` doc | **No**, finding 2 |
| `othersQueued` and `leadsBatch` return an error | The only callers (`finalize_batch.go:279`, `finalize.go:629`); the docs on an unreadable queue | Yes |
| Moved parent before the fixer (`fixerEndParentMoved`, `movedMergesBeforeFixer`) | The switch at `finalize.go:1226`; the pre-verify and bisection branches; `landingshed/doc.go`; `docs/overview.md`; PATTERN-landing | Yes |
| `first_tip` in the landing record | `keepTaskTip`; `taskTipBeforeMergeIns`; `ownLandingCommit` and its doc; `settleLanding` and `FindLanding`, which still use the kept tip; the `shedrun` and `landingshed` tests | Yes |

- **Stencil wording:** the diff changes no stencil, and my search for the changed behaviour's wording in the stencil directories returned nothing.
- **Declared PATTERN changes:** the directive renders none. The edits to the two background files match the code.
- **Commit trailers:** four of the five commits carry `Root-Cause:`. The fifth is finding 3.

**Findings**

1. **LOW, consistency, `internal/landingshed/finalize_stand.go:126`: the wait behind queued runs is recorded as `lock_queue`, but every definition of that kind still excludes it.**
   - The run holds no lock and is not in the lock's queue during this wait, and another run may hold the lock.
   - `internal/landingwait/record.go:24-25` defines the kind as a stretch of the parent lock wait in which the lock is free.
   - These places repeat that model:
     - the `internal/landingwait` package doc ("either the batch wait before the parent lock or a stretch of the parent lock wait")
     - `internal/reportengine/timingwaits.go:40-41`
     - `internal/landingshed/doc.go`, in "Finalize adds the batch wait, and each stretch of its parent lock wait"
     - `docs/overview.md:397`
   - A reader of the timing report would therefore misread this time as waiting with the lock free.
   - Fix: widen those descriptions to include the wait behind queued runs.

2. **LOW, consistency, `internal/landingqueue/queue.go:41-43`: `OutcomeFailed` is now also given to a run that nothing failed.**
   - `standBehindQueue` calls `keepOutOfBatches`, so a queued landing that only drops a beam's pull request gets `failed`.
   - The `OutcomeFailed` doc still names two causes only: a batch's gate failed on the work, or the run's own fixer or fix review took it.
   - Two neighbours have the same gap:
     - The `Entry.Commit` doc explains the task-head commit only by a fixer or fix review.
     - `keepOutOfBatches` (`internal/landingshed/finalize_queue.go:310-312`) gives its reason as "while a session works on its branch".
   - Fix: add the waiting run to these three comments.

3. **LOW, consistency, commit `a715c64f3`: a `fix:` commit with no `Root-Cause:` trailer.**
   - Its subject is "fix: rename the fixer loop variable the raw-call guard read as a raw call".
   - The rubric counts a bug fix with no trailer as a finding.
   - It is a rename that satisfies a guard on this branch's own code, so the weight is small.

**Tool calls** (6, no throwaway repository created)

1. Searched the repository for the changed terms (halt kind, no failed run, landing alone, kept and first tip). The manifest covered only the landing packages.
2. Searched for callers of the changed functions and wait kinds, and for docs that mention the landing queue. I needed the full set of callers.
3. Read PATTERN-landing, the queue's outcome and entry docs, the `reportengine` wait kinds and the PATTERN-gate-slot passage. `reportengine` and PATTERN-gate-slot were not in the manifest, and I needed the exact wording of the rest.
4. Read `landingshed/doc.go`, `handback.go`, the two docs and the landing record. My context held only a summary of them, and the output was cut off.
5. Read the cut-off part of call 4 again in a smaller range.
6. Read the docs of `ownLandingCommit` and `keepOutOfBatches`, and searched the stencil directories and `docs/overview.md`. The exact wording and the stencil search were missing from my context.
