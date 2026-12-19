---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/battencli/inprocess.go#RunPassInProcess
    summary: No test drives what the bug fix adds to RunPassInProcess, a panic in a goroutine the pass starts coming back as dobbyengine.PassExitPanicked with an error envelope while the process keeps running, and the select between the pass's exit and the catcher, with its panicking flag, is untested; the parent ruled this in scope and the fixer left it with no disposition.
    fix: "In internal/battencli/inprocess.go, split RunPassInProcess into the exported function and an unexported runPassInProcess(ctx, primeAnchor, args, out, run func(ctx context.Context) int) that holds the catcher, the gopanic.Go call and the select; RunPassInProcess passes a run that builds newBattenCLI's command and calls clihelp.RunRootCtx as today. Add one tier0 test in a package battencli _test.go file (internal tests of this package already exist, such as arm_runverdict_test.go) with rows: a run body that starts a goroutine with gopanic.Go(ctx, ...) which panics while the body blocks on ctx.Done(), asserting the return value is dobbyengine.PassExitPanicked, out holds the error envelope naming the panic, and the call returns while the body is still blocked; a body that panics on its own goroutine, asserting the same code; and a body that returns 0 with no panic, asserting 0. Unverified: that the c.inProcess wiring (registerSeededRun, stopOnCancel) needs no change when run is injected, since the injected body never reaches them."
prior:
  - id: F1
    status: resolved
    answer: panicHalt records no baseline while RunView.LoopLockHeld reads the loop's liveness lock held, dobbyreads.go reads that lock before the status time, and the new passes_test subtest drives a status write during the loop and after it.
  - id: F2
    status: resolved
    answer: A failed attempt sets panicReexecRetryAt and panicReexecYield, panicHoldsPasses releases the passes through the next probe tick, reexecWhenIdle tries again once due, and only the first failure posts; the second passes_test subtest drives two attempts and one failure notice.
  - id: F3
    status: resolved
    answer: Both origin-probe sites run in a gopanic.Group whose Wait raises the panic on the waiting goroutine. hubCodeTipDeps is reached only from DobbyRunsOf in dobbyreads.go, the dobby's run listing, so codetipsettle.go:57 is no pass path. The goroutines left bare are named in the change description.
  - id: F4
    status: open
  - id: F5
    status: resolved
    answer: reexecForPanic's failed callback sets only panicReexecRetryAt and panicReexecYield; reexecFailed is set only in the binary check's callback.
  - id: F6
    status: resolved
    answer: The catcher sets panicking before it logs, and a pass whose exit arrives with the flag set waits for the panic send; the doc comment states that a panic after the return is logged only.
  - id: F7
    status: resolved
    answer: A failed state write keeps the mark in owedPanicMarks, settlePanicHalts reads the slug halted, and reexecWhenIdle writes the owed marks again and re-execs at nothing while one is owed.
  - id: F8
    status: resolved
    answer: scankit.RequireNoGoStatements refuses go statements, called from tier0 tests in battencli and shedverbs with loop.go, loopkeeper.go and loopwatchdog.go exempt.
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

### [MEDIUM] RunPassInProcess's panicked-pass path is driven by no test

**Location:** `internal/battencli/inprocess.go#RunPassInProcess`

**Issue:** The parent ruled F4 in scope, and the fixer report gives it no disposition.
RunPassInProcess still builds its own battenCLI and command, so no test can run a pass body that panics, on its own goroutine or on one it starts.
The catcher, the panicking flag, the select between `exited` and `panicked`, and the `dobbyengine.PassExitPanicked` return are what the board entry's bug fix adds.
The dobby tests feed `PassExit{Code: PassExitPanicked}` through a fake spawn, so a break here, such as the catcher not being on the pass's context, would pass every test.

## Focus verdicts

- Writes that lift a panic halt: only a status write past a baseline that a later image records, and only once that image reads the run's loop lock free.
  A write by the loop, while it lives or before the baseline, lifts nothing, and the passes_test subtest drives both.
  One window remains: a keeper the panicked pass spawned whose loop process has not yet taken `loop.lock` reads as no loop.
  It is narrow, since the re-exec waits for every other flight and a tick, and is below this round's BLOCKING bar.
- Failed re-exec: retried once a probe interval has passed, with the passes released through one probe tick in between.
  Only the first failure of the image posts a notice.
  The replaced-binary hold is untouched, since `reexecFailed` is now set by the binary check alone.
  On the prime a held hibernate carrier makes Reexec call neither callback, so the passes stay held while it holds, as for the binary check.
  A pass started in the released tick may block on a lock the panicked pass still holds and keep the re-exec waiting.
  The failure notice names `lym beam stop`, then `lym beam start`, for that case.
- Failed state write: the mark is kept in `owedPanicMarks`, read as halted, written again before any re-exec, and the re-exec waits for it, so the halt survives the re-exec.
- Goroutines: the cancel watch, the pass body, the keeper reaper and the file-watch forwarder go through `gopanic.Go`, and the origin probes go through `gopanic.Group`.
  The scan tests refuse new bare `go` statements in battencli and shedverbs only; the goroutines left bare in shared packages are named in the change description.
- RunPassInProcess race: a panic seen with the flag set wins over the exit.
  A panic after the return is logged only, as the doc comment says.
  No test drives it (F1).
- Doc comments in dobbyengine (spawn, startReady, doc.go, the passpanic.go header, tick) describe both holds, the retry yield and the loop-lock baseline as the code behaves.
