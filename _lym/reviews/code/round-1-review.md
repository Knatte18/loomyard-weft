---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/passpanic.go#panicHalt
    summary: The halt lifts on any write to batten's status file past the new image's baseline, and the run's detached shed loop, which outlives the panicked pass and the re-exec, makes such a write when its step ends, so the run is passed again without a fix or a hand pass and can panic and re-exec once per step.
    fix: "In panicHalt, lift a mark only on a status write that a pass outside the run's own loop made, never on any write past the baseline. One way: record the run's shed loop id or pid record at baseline time, and lift only once that loop has ended (its pid record names another loop or none) and the status moved past the baseline after it. Unverified: whether RunView carries the run's loop liveness today; dobbyreads.go:412 shows only StatusModified, so the fixer may have to add a loop field to the listing read in internal/battencli/dobbyreads.go. Add a row to the new passes_test subtest in which a status write lands after restartDobby while the run's loop is still alive, and assert the run gets no pass. Update the passpanic.go file header and the PassPanic.Baseline doc to say which writes lift the halt."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/passpanic.go#reexecForPanic
    summary: A failed panic re-exec, such as ETXTBSY while a deploy rewrites the binary in place, is never retried in that image, because the failed callback clears reexecOwed, and selfexec.Watcher.Reexec has none of CheckWith's guards against a binary caught mid-write, so one transient failure leaves the panicked pass's locks held for the rest of the image.
    fix: "In reexecForPanic's failed callback, keep a pending panic re-exec and retry it once the binary is stable, instead of giving up for the image: add a daemon field such as panicReexecRetryAt, set to now plus d.probe on failure, release the pass hold as today, and have reexecWhenIdle call reexecForPanic again once that time has passed and nothing is in flight (holding passes again for that attempt). Post the failure notice once per failure episode, not on each retry. Leave selfexec.Watcher.Reexec's contract as is, or add a stat check that refuses an exec while the binary's identity differs between two calls; the fixer picks one and states it in Reexec's doc comment. Add a row to the new passes_test subtest where the first Reexec calls failed and the second succeeds, and assert two re-exec calls."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/originreconcile.go:129
    summary: The Goal asks for a recover on every goroutine the batten and shed pass path starts, but goroutines the in-process pass starts inside shared packages, among them fabricengine's origin probes reached through battencli's FetchPairTips call with context.Background(), stay bare, so a panic there still ends the dobby; the change description narrows the scope as its own design decision, and no ruling records it.
    fix: "Wrap the origin-probe goroutines at internal/fabricengine/originreconcile.go:129 and :133 with gopanic.Go, passing the network context the probes already carry, and pass the pass's ctx instead of context.Background() at internal/battencli/codetipsettle.go:57. Do the same for the other goroutines the in-process pass reaches that the change description's design decision names (proc, gitexec, the creel client), or, for each one that takes no context, name it in the change description as left bare, so the parent can rule on the narrowing. Unverified: that the network ctx at originreconcile.go:129 derives from the pass's ctx on every path, and that fabricengine's import rules admit internal/gopanic; check PATTERN-fabric-boundary and any import allowlist test in internal/fabricengine before editing."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/battencli/inprocess.go#RunPassInProcess
    summary: No test drives the behaviour the bug fix adds, a panic in a goroutine the pass starts coming back from RunPassInProcess as PassExitPanicked without ending the process, which is the break the board entry reports; RunPassInProcess builds its own battenCLI, so no test seam reaches it.
    fix: "Choose one: (a) add a seam that lets a test run RunPassInProcess with a pass body that starts a goroutine through gopanic.Go and panics in it, such as an unexported variant taking the command builder, exported to the test through export_test.go, and add one tier0 test asserting the code PassExitPanicked, the error envelope on out, and that the call returns before the pass body ends; or (b) have the run's parent record a No test seam entry naming RunPassInProcess and the hand check the change description already lists."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/passpanic.go#reexecForPanic
    summary: A failed panic re-exec sets d.reexecFailed, which tick reads to switch off the replaced-binary pass hold for the rest of the image, so after a later deploy passes keep starting and the binary re-exec may never find an idle moment; the flag belongs to a failed binary identity, which selfexec already marks.
    fix: "In reexecForPanic's failed callback, stop setting d.reexecFailed; set only the panic re-exec state (reexecOwed, or the retry field F2 adds). Leave the reexecFailed doc at loop.go:686 naming only the binary check's failure."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/inprocess.go#RunPassInProcess
    summary: A goroutine panic is read as a normal exit when the pass's own goroutine sends its exit before the catcher sends, since the catcher logs before it sends, and a panic after RunPassInProcess returned, such as in spawnLoop's reaper, is only logged, so neither owes the halt or the re-exec.
    fix: "In the catcher passed to gopanic.WithCatcher, send to panicked before calling logger.Error, so a panic that precedes the pass's own exit is seen by the non-blocking check. For a panic after the return, state in RunPassInProcess's doc comment that it is logged only and owes no halt; a hook that reports it to the dobby is out of this fix."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/passes.go#passExited
    summary: When the state write in passExited fails for a PassExitPanicked exit, no mark is recorded, yet owePanicReexec already owes the re-exec, so after the re-exec the run carries no mark and is passed again.
    fix: "In settlePanicHalts, treat a slug in d.panickedHere whose state entry holds no PassPanic mark as halted, and write a mark for it with At set to now, so a failed write in passExited is retried on the next tick before the re-exec ends the image. Keep reexecWhenIdle from re-execing while such a write is still owed."
  - id: F8
    severity: LOW
    class: design
    origin: handler
    location: internal/shedverbs/seam_enforcement_test.go
    summary: Nothing stops a later bare go statement in the code the in-process pass runs, in internal/battencli or the waiter files of internal/shedverbs, so the next goroutine added there can end the dobby again without any check failing.
    fix: "Add one tier0 scan test, in internal/shedverbs's seam_enforcement_test.go and its battencli counterpart, or one shared scankit helper both call, that refuses a go statement in the package's production files. Exempt the files whose code runs only in a process of its own: loop.go, loopkeeper.go and loopwatchdog.go in shedverbs. Unverified: whether scankit already has a helper that parses go statements; read internal/testkit/scankit before writing a new one."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/passes.go#spawn
    summary: The spawn doc still says only a replaced binary holds the passes, but passesHeld now also holds them after a panicked pass.
    fix: "In the spawn doc comment, change the sentence starting While a replaced binary holds the passes to name both holds: a replaced binary's re-exec and the one a panicked pass owes."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/starts.go#startReady
    summary: The startReady doc names only a replaced binary as what holds starts, but the passesHeld check also holds them after a panicked pass.
    fix: "In the startReady doc comment, extend the sentence Nor does it while a replaced binary holds the passes to say a panicked pass's owed re-exec holds them too."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/doc.go:49
    summary: The package doc's loop list names only the binary check's re-exec, and its passes list says nothing of the panic halt that keeps a run from getting a pass.
    fix: "In internal/dobbyengine/doc.go, add to The loop list a bullet saying a pass that exits PassExitPanicked owes a re-exec once no pass is in flight and holds every pass until then, and add to The passes list a bullet saying a run whose pass panicked is halted by RunState.PassPanic until batten's status file moves past the baseline the next image records."
---

## Review

The diff makes the change the board entry asks for.
`gopanic.Go` wraps the cancel watch, the waiter's keeper reaper and the file-watch forwarder.
`RunPassInProcess` returns `PassExitPanicked` at once on a panic.
The dobby marks the run, holds every spawn route and re-execs once no pass is in flight.
The routes it holds: `drivePasses`, held exits, lift passes, first passes through `startReady`, and parked resumes.
A re-exec frees the locks: `internal/lock/oslock` takes `flock` on a file Go opened, and the close-on-exec flag closes that descriptor at exec.
The remaining bare `go` statements in shedverbs (`loop.go`, `loopkeeper.go`, `loopwatchdog.go`) run in the loop and keeper processes, never in the dobby.
So the change description's claim about shedverbs holds.
Its claim about shared packages is F3.
No finding is BLOCKING.

### [MEDIUM] A step of the run's own detached loop lifts the panic halt

**Location:** `internal/dobbyengine/passpanic.go#panicHalt`
**Issue:** `runUntilStop` returns with "the loop keeps running" when its context ends (`internal/shedverbs/loopwait.go:121-123`).
The keeper is spawned to outlive the waiter.
Its step children write batten's status file through `shedengine`'s persist path.
`StatusModified` is that file's modification time (`internal/battencli/dobbyreads.go:412`).
The first tick after the re-exec takes the baseline, and the loop's next step write passes it.
The halt then lifts with nothing fixed and no hand pass, and the run can panic again on its next pass.

### [MEDIUM] A failed panic re-exec is never retried in that image

**Location:** `internal/dobbyengine/passpanic.go#reexecForPanic`
**Issue:** `Reexec` execs the recorded path without `CheckWith`'s two-sighting and failed-identity guards.
An in-place deploy can make that exec fail.
The failed callback clears `reexecOwed`, so the image keeps the panicked pass's locks until a hand stop and start.

### [MEDIUM] Goroutines in shared packages the pass reaches stay unwrapped

**Location:** `internal/fabricengine/originreconcile.go:129`
**Issue:** The Goal asks for a recover on every goroutine the batten and shed pass path starts.
The change description leaves `proc`, `gitexec`, `fswatch`, `fabricengine`'s origin probes and the creel client bare as its own design decision.
`internal/battencli/codetipsettle.go:57` calls `FetchPairTips` with `context.Background()`, so no catcher can reach those probes, and no ruling records the narrowing.
The board entry's `touches` lists `internal/fabricengine`.

### [MEDIUM] No test covers a goroutine panic in an in-process pass

**Location:** `internal/battencli/inprocess.go#RunPassInProcess`
**Issue:** The new tests cover the catcher (`gopanic_test.go`), the dobby's mark, hold, re-exec and lift (`passes_test.go`), and `Reexec` (`selfexec_test.go`).
None reaches `RunPassInProcess`, whose goroutine panic is the break the entry reports.
The change description says so under its hand check.
A test needs a seam the code lacks, so the choice between a seam and a recorded gap belongs to the parent.

### [LOW] A failed panic re-exec switches off the replaced-binary pass hold

**Location:** `internal/dobbyengine/passpanic.go#reexecForPanic`
**Issue:** `tick` computes `passesHeld` as `d.reexecOwed || d.deps.BinaryReplaced != nil && !d.reexecFailed && ...` (`loop.go:881`).
Setting `reexecFailed` after a panic re-exec fails means a later deploy no longer holds passes ahead of its re-exec.

### [LOW] A goroutine panic racing the pass's end, or after it, owes nothing

**Location:** `internal/battencli/inprocess.go#RunPassInProcess`
**Issue:** The catcher logs, then sends.
The pass's own exit can arrive first, and the non-blocking read of `panicked` then misses the panic.
The `spawnLoop` reaper runs past the pass's return, and its panic is only logged.

### [LOW] A failed mark write loses the halt

**Location:** `internal/dobbyengine/passes.go#passExited`
**Issue:** `collectExits` calls `owePanicReexec` before `passExited`.
When `passExited`'s `UpdateState` fails, the run gets no mark, and after the re-exec it is passed again.

### [LOW] Nothing enforces wrapping for goroutines added later

**Location:** `internal/shedverbs/seam_enforcement_test.go`
**Issue:** The wrapping is a convention in three call sites.
No scan refuses a new bare `go` statement in the pass's in-process code.

### [LOW] The spawn doc names only one pass hold

**Location:** `internal/dobbyengine/passes.go#spawn`
**Issue:** It reads "While a replaced binary holds the passes it starts none", and `passesHeld` now also stands for a panicked pass's owed re-exec.

### [LOW] The startReady doc names only one pass hold

**Location:** `internal/dobbyengine/starts.go#startReady`
**Issue:** It reads "Nor does it while a replaced binary holds the passes", and the same `passesHeld` check now also holds starts after a panic.

### [LOW] The package doc omits the panic halt and its re-exec

**Location:** `internal/dobbyengine/doc.go:49`
**Issue:** The loop list names only the binary check's re-exec, and the passes list does not name the panic halt.

## Rejected

- A halt notice whose post fails is not retried: every dobby notice goes through `post`, which logs a failed post, so this is no defect the diff adds. It is dropped from F7.
- `settlePanicHalts` logs the lift before its state write, so a failed write logs it twice: the state stays consistent, and the line is a log line only.
- The `## Merge danger` door `two-way` holds: `pass_panic` is an optional key in a tolerant record, and a revert drops the halt reading with it. The blast radius `dobby` covers what the diff can break, since a `gopanic.Go` without a catcher panics as before.
- The `Loosened-Check:` trailer on d478e8ce names the allowlist change and the test output that caused it; admitting a stdlib-only leaf needs no measurement.
- The pass's other goroutines run past the re-exec decision, which counts them as no flight: the change description states this as a design choice, the cancelled context ends most of them, and an exec ends the rest as a crash would.
