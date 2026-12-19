---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shedverbs/loopwait.go#runLoopInProcess
    summary: On Windows the in-process loop puts the Go driver into the loop's kill-on-close named job, and the job's release at runLoop's end terminates the driver after every loop
    fix: "In runLoopInProcess, set inProcess.Loop.JobName = \"\" next to the existing inProcess.Loop.OnStart = nil, so a loop run in the waiter's process never calls proc.HoldNamedJob and the driver joins no kill-on-close job. State it in the LoopSpec.InProcess doc comment in internal/shedverbs/loop.go (an in-process loop holds no named job, since closing the job would end the waiter), and in runLoopInProcess's doc comment. Unverified: that on Windows the step child stays tied to the driver through its own per-child job once no named job is held (procChildRunner in internal/shedverbs/loopchild.go was read only to line 34), and that teardown and cancel still end the in-flight child on Windows: they end the driver through runproc's EndSparing before killLoop, whose Windows branch would then find no job to terminate."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Design decisions"
    summary: Scope item 1 folds only the Go driver's keeper and loop; loom checklist and creel hook-wait, which the board entry names as kept alive, are neither folded nor explained as left out
    fix: "Add a bullet under ## Design decisions in _lym/landing/summary.md for each of `lym loom checklist` and `lym creel hook-wait` saying why it is not folded: what it waits on, and that no waiting lym process exists to fold it into. checklist is the loom-status strand's pane process (internal/loomcli/checklist.go), and hook-wait is the process an agent engine's idle hook runs (internal/creelcli/hookwait.go). If either has a lym process it only waits on, fold it into that process instead."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/counters.go:25
    summary: Scope item 2 is built for hubview alone; gatecli's 15 and boardcli's 2 package-level regexp.MustCompile values still load in every waiting process, and nothing says why they were left
    fix: "Either build each package-level regexp.MustCompile var in internal/gatecli (counters.go and the other gatecli files grep lists) and internal/boardcli/intake.go:249 at its first use with sync.OnceValue, the way internal/hubview's parsedOnce does, turning each use into a call. Then re-take the after figures with the start heap test and update the summary's table. Or state in the Figures section of _lym/landing/summary.md that the remaining shares are left and why, for example that they total under the goal's few MB per waiting process."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shedverbs/loopwait.go#runLoopInProcess
    summary: A panic in a goroutine of the in-process loop now crashes the driver with no mark in the loop log, so the next driver's dead-loop stop blames a kill of the loop and its keeper and excerpts no crash
    fix: "In runLoopInProcess, run runLoop under ctx wrapped with gopanic.WithCatcher. The catcher appends the same mark the recover writes, process <pid> panicked in the waiter's process: <value>, with appendLoopLogMark and loopLogMark, logs the stack, and then panics again with the value, so the process still ends as on any unrecovered panic. Pass that ctx to runLoop in place of ctx. Then loopProcessExitRecorded finds the exit mark and loopExitEvidence quotes it. Add one sentence to the summary's Design decisions saying that a crash of the loop now ends the driver. Plain goroutines (loop.go:718 waitDone, recordTerminatingSignals) and Go fatal errors stay uncaught. Unverified: that a panic raised again inside a gopanic catcher ends the process, which gopanic's doc states only for the no-catcher case."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/shedverbs/loopwait_test.go#TestUntilStop_DeadLoopStopsLoopExited
    summary: No test drives runLoopInProcess's panic recovery, the path that keeps a crashing in-process loop from taking the driver down and leaves the dead-loop stop its exit mark
    fix: "Add a row to TestUntilStop_DeadLoopStopsLoopExited's table, or to TestUntilStop_EnvelopeCurrency's in-process row, for a fresh loop run with Loop.Spawn nil, Loop.InProcess true and Loop.OnExit set to a func that panics. Assert that runUntilStop returns exit 1 with an interrupted envelope whose loop.detail holds the loop log mark opening \"lym shed: loop <id> process \" and \"panicked in the waiter's process\", and that the test process is still running. Unverified: the exact row shape of TestUntilStop_DeadLoopStopsLoopExited (loopwait_test.go:507), which was not read."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: cmd/lym/startheap.go#writeStartHeapReportAndExit
    summary: LYM_START_HEAP_REPORT is inherited by every child, so a stray export makes each waiting descendant, lym gate test and step children included, exit 0 without running its verb
    fix: "In writeStartHeapReportAndExit, call os.Unsetenv(startHeapReportEnv) right after reading it, before the early return for a command without the waiting annotation. A process that does not report then passes no report variable to the children it starts. The test sets the variable on each waiting command directly, so it is unaffected. Say so in the startHeapReportEnv doc comment."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/looplock.go:41
    summary: Comments still describe the loop's hooks and pid record as a separate detached loop process, which an in-process loop no longer is
    fix: "Reword each comment to cover a loop run in the waiter's process. internal/loomcli/looplock.go:41: the hooks run in the loop's process, which is the driver's own for an in-process loop. internal/loomcli/landingparentlock.go:96-98: the process is the one the pid record names as the loop's, the driver's for an in-process loop. internal/shedverbs/loopwait.go:1-2: the waiter starts or follows the loop, detached or in its own process. internal/shedverbs/loop.go:249: runLoop is the loop, run in its own detached process or in its waiter's. internal/shedverbs/doc.go:112: OnStart runs once in the loop and once in its keeper, and never for a loop run in its waiter's process. internal/loomcli/doc.go:313: the loop runs in the driver's own process."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Design decisions"
    summary: The summary says the start heap report measures what every waiting process holds before its own verb runs, but it exits in the root pre-run, before a module's PersistentPreRunE such as loom's arming runs
    fix: "In _lym/landing/summary.md, change the bullet \"The start heap report exits from the root pre-run, so it measures what every waiting process holds before its own verb runs\" to say that it measures what a waiting process holds once its packages are loaded and the root pre-run is done, before its module's pre-run, such as loom's arming, and its verb run. Say beside the per-run after row that these start figures leave out what that pre-run loads."
---

### [BLOCKING] The in-process loop's named job kills the Go driver on Windows

**Location:** `internal/shedverbs/loopwait.go#runLoopInProcess`, reached through `internal/loomcli/drivewiring.go:80`.

**Issue:** `runLoop` calls `proc.HoldNamedJob(loop.JobName)` and defers its release (`internal/shedverbs/loop.go:292-299`).
On Windows that call puts the calling process into a job created with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, and the release closes the job's one handle (`internal/proc/namedjob_windows.go:31,63-71`).
Detached, the calling process was the loop process, which ends at that point anyway.
In process it is the Go driver, so when every loop ends, Windows terminates the driver with every process in the job.
That happens after the envelope is written and before the waiter delivers it, so the run is left with an undelivered envelope and no driver.
Found by the code-correctness and code-affected-set lenses and by the handler.

### [MEDIUM] `loom checklist` and `creel hook-wait` are neither folded nor explained

**Location:** `_lym/landing/summary.md#Design decisions`.

**Issue:** Scope item 1 asks to fold each process that only waits for another into the process it waits on, and the entry's Problem names `loom checklist` and `creel hook-wait` among the processes each run keeps alive.
The diff folds the Go driver's keeper and loop process only.
The summary and commit abf2a9c give reasons for leaving batten's driver and the prompt-driven waiter, but none for checklist or hook-wait.

### [MEDIUM] Scope item 2 stops at hubview

**Location:** `internal/gatecli/counters.go:25`.

**Issue:** The summary's own after profile still lists `internal/gatecli` at 128 KiB, `regexp/syntax` at 132 KiB and `internal/boardcli` at 80 KiB in every waiting command's live heap at start.
gatecli holds 15 package-level `regexp.MustCompile` values and boardcli 2, all built at package load in processes that never use them.
The diff defers hubview's templates and renderer only, and nothing says why the rest is left.

### [MEDIUM] A goroutine panic of the in-process loop crashes the driver unmarked

**Location:** `internal/shedverbs/loopwait.go#runLoopInProcess`.

**Issue:** The `recover` in `runLoopInProcess` covers only the goroutine that runs `runLoop`.
The loop's goroutines started through `gopanic.Go` hand a panic to the catcher the context carries, and the driver's context carries none, so `gopanic` panics again and the driver dies.
Before this change the keeper marked the loop process's exit status in the loop log, and the crash text landed there too.
Now the loop log holds neither.
The next driver's `deadLoopStop` then reports, through `unmarkedExitCause`, that a kill of the loop and its keeper likely ended it (`loopwait.go:349-357`), and it names a keeper that no longer exists.

### [MEDIUM] The in-process panic recovery is untested

**Location:** `internal/shedverbs/loopwait_test.go#TestUntilStop_DeadLoopStopsLoopExited`.

**Issue:** The one row the diff adds covers a fresh in-process loop that finishes normally.
Nothing drives the recover in `runLoopInProcess`.
That recover is what keeps a panicking hook from ending the driver, and what leaves the mark `deadLoopStop` needs to report the stop.
A break there crashes a run's driver or corrupts the run's stop record, which counts as critical under the test-economy rule.

### [LOW] The report variable leaks to every child

**Location:** `cmd/lym/startheap.go#writeStartHeapReportAndExit`.

**Issue:** Any waiting command that inherits `LYM_START_HEAP_REPORT` writes a report and exits 0 without running its verb (`cmd/lym/startheap.go:42-44`).
A non-waiting lym process passes the variable on to its children unchanged.
So one export on an ancestor turns `lym gate test` into a silent pass and makes a loop's `loom step` children leave no envelope.

### [LOW] Comments still describe a detached loop process

**Location:** `internal/loomcli/looplock.go:41`, and the other sites the fix names.

**Issue:** Several comments say the loop's hooks run in "the loop process", that the pid record names "the run's detached loop", or that `OnStart` runs in the loop and its keeper.
For a Go-driven run all of these now hold the driver's process, and `OnStart` never runs.

### [LOW] The summary overstates what the start heap report covers

**Location:** `_lym/landing/summary.md#Design decisions`.

**Issue:** `cmd/lym/main.go` notes that modules' `PersistentPreRunE` hooks run after root's, and loom arms its spec in its own `PersistentPreRunE` (`internal/loomcli/cli.go:582`, `resolvePersistentPreRun`).
The report exits in root's hook, so its figures leave out what a module's pre-run loads.
The summary says the report measures what a process holds before its own verb runs, and its per-run after row rests on those figures.

## Rejected

- code-correctness F3, the recovered-panic mark naming the driver's pid: the lens itself found the behaviour correct and offered it as a note only.
- code-correctness F5, `packageOfFunction` cutting a dotted last path segment such as `gopkg.in/yaml.v3`: it skews one logged attribution line only. No assertion, figure or budget depends on it, and the summary's package table names no such package.
- The board note the 2026-12-19 entry asks for exists as entry T8 (`wait-process-live-after-figures`), but as kind `task`. Nothing in the diff or the summary shows that the run filed or promoted it, so it is no finding against the diff.
- Merge danger: the `two-way` door holds. The loop pid record keeps its format and now names the driver's process, which teardown's `killLoop` and `loopLockOwner` read consistently. The blast radius `loom` covers the driver change. The start heap hook acts only when its variable is set.

## Focus departures

- "Tests against the new in-process path: is it exercised for failure behaviour (panic recovery, signal, adoption of an already running loop, beat), and do the existing drive and until-stop tests in other tiers still test what their names say now that drive sets InProcess?"
  The first half is judged in F5.
  For the second half, the drive tests in tier1 and tier2, which run `lym loom drive` and now take the in-process path, were not read this round, so this review gives no verdict on whether their names still hold.
- "Waiter beat during an in-process loop … a long step, a settling driver or a dead driver."
  The long step and the dead driver were judged: the beat goroutine writes every `waitPollCeiling`, inside `DriverBeatStale`, and batten's `childDriving` reads the driver lock first.
  A settling driver writes no beat between loops, as before the change, so nothing about the beat changed for it; no separate reading was taken.
