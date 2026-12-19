---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The mark records no baseline while the run's loop lock is held, read through a new RunView.LoopLockHeld. This needs no recorded loop id or pid record, and the lock is what the loop holds for its whole life."
  - id: F2
    disposition: fixed-differently
    reason: "A retry time of now plus one probe alone holds every later timer tick, since the loop sleeps at least a probe interval after the attempt. A failed attempt now also leaves the passes unheld through the next probe tick. Reexec's contract is unchanged and its doc comment says a caller retries."
  - id: F3
    disposition: fixed-differently
    reason: "The origin probes carry no network context from the pass, so they run in a new gopanic.Group that raises their panic on the waiting goroutine, in both originreconcile.go and add.go. codetipsettle.go:57 is unchanged: it runs in the dobby's run listing (DobbyRunsOf), not in a pass. The goroutines left bare are named in the change description."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Sending before logging lets the pass return, and the dobby re-exec, while the stack is still being logged. The catcher sets a flag, logs, then sends, and the pass waits for the send once the flag is set. The doc comment on a panic after the return is as proposed."
  - id: F7
    disposition: fixed-differently
    reason: "A slug in panickedHere with no mark also describes a run whose mark a status write just lifted, or a first pass with no run. The failed write keeps the mark itself in owedPanicMarks, the run reads halted meanwhile, and reexecWhenIdle writes it again before any re-exec."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Round 1 fixer report

## What changed

- F1: `panicHalt` keeps a mark unbased while `RunView.LoopLockHeld` reads true.
  `dobbyRunViews` reads the loop lock before the status time.
  The halt notice says to run the pass again if the halt stands after the shed loop ended.
- F2, F5: `reexecForPanic` keeps the re-exec owed on failure, sets a retry time and a yield, and posts one notice.
  It no longer sets `reexecFailed`.
- F3: `gopanic.Group`, used by the origin probes of the reconcile and the pair add.
  The `gopanic` descriptions in `pattern/PATTERN-leaf-packages.md` and `docs/overview.md` name it.
- F6: the catcher in `RunPassInProcess` flags the panic, logs it, then sends it.
- F7: a panicked exit whose state write failed keeps its mark, posts its halt notice and is written again.
- F8: `scankit.RequireNoGoStatements`, called by a tier0 test in `shedverbs` and in `battencli`.
- F9, F10, F11: doc comments and the package doc.
  `doc.go` and `loop.go` sat at the file-length cap, so the panic fields of `daemon` moved to an embedded `panicRecovery` in
  `passpanic.go`, and two split sentences of `doc.go` were joined.
- The change description at `_lym/landing/summary.md` states the halt lift, the retry and the goroutines left bare.
  `lym loom validate-description` passes.

## Red checks

Each was run with the covered code broken, failed, and was restored.

- `TestDrivePasses_ExitHandling`, panicked-pass subtest, without the loop-lock case:
  `passes of the halted run after its loop's status write = 3; want 1`.
- Same test, failed-re-exec subtest, with `reexecOwed` cleared on failure:
  `re-execs, notices after the probe interval = 1`.
- Same subtest, without the yield:
  `passes of the other run on the probe tick after the failed re-exec = 1; want 2`.
- `TestGroup_WaitRaisesAGoroutinesPanicOnItsCaller`, without the re-panic: `Wait panicked with <nil>`.
- `TestNoBareGoStatement` in `shedverbs` and in `battencli`, with a `go` statement added to each package: each named its line.

No test covers F6 (no seam reaches `RunPassInProcess`) or F7's failed state write.

The last `lym gate test --guards` over the packages each commit changed passed.

## Self-check

- fix-proposal, BLOCKING, F2 retry holds every timer tick: fixed with my own change (yield through a probe tick, not a longer delay,
  since the loop's idle wait can exceed any fixed multiple).
- fix-proposal, LOW, F6 send before log: fixed as proposed.
- fix-code-correctness, BLOCKING, the same F2 defect: merged with the first line.
- fix-code-consistency, LOW, stale `tick`, `owePanicReexec` and `reexecWhenIdle` docs: fixed.
- fix-code-consistency, LOW, `doc.go` loop bullet false after a failure: fixed.
- fix-code-consistency, LOW, `gopanic` descriptions omit `Group`: fixed.

The consistency fork also noted, without raising a finding, that it did not establish whether a pass reaches the bare `go`
statements in `internal/loomshed/samplersession.go` and `internal/verifytree/verify.go`.
I did not establish it either.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
