```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input.

**Per function or branch: the case I ran, and whether it is correct**

- `runUntilStop` default branch with `InProcess` set and `Spawn` nil, on a fresh run: the loop writes its envelope and removes its pid file. The waiter's first look sees its spawn exited, the lock free and an envelope under its id, and delivers it. Correct.
- Same branch where `runLoop` cannot take the lock because another loop took it first: the waiter sees the spawn exited, the lock held and a record under another id, and adopts that loop (`judgeSnapshot`). Correct.
- Same branch where `runLoop` refuses before it writes a pid file: the lock is free, with no record and no envelope, so it ends `waitExitedEarly`. `loopExitedEarlyStop` then reads the `endWithoutEnvelope` mark. Correct.
- `runLoopInProcess` with a panic in a hook outside the stepping, such as `OnExit`:
  - The deferred `held.Release` and `stopRecordingSignals` run, and the pid file stays.
  - The mark `process N panicked…` matches the `loopProcessExitRecorded` prefix `<id> process `, so the waiter reaches `deadLoopStop` and gets the exit mark at once.
  - Correct on Linux.
- `runLoopInProcess` with a panic in a goroutine the loop starts (watchdog, `waitDone`, the beat goroutine through `gopanic.Go` with no catcher on the driver's context), or a Go runtime fatal error: not recovered, and the driver dies. Wrong evidence afterwards (F2).
- `runLoopInProcess` on Windows with a non-empty `JobName`: the driver kills itself (F1).
- `runLoopInProcess` beat goroutine: it writes no beat until the first 30 s tick, and the waiter wrote one just before. `beatFailures` is used only by that goroutine until `<-beatStopped`, so there is no race. Correct.
- `runLoopInProcess` with an empty `LogPath`: `appendLoopLog` writes nothing. Correct.
- `runLoop` children's argv in process: `["loom","step"]` plus `ChildFlags`, with no `--until-stop`, which matches what the detached loop handed its children. Correct.
- `runLoop` signal in process: the mark is written, then `raiseSignal` → `os.Exit` ends the driver, as the summary states. Correct.
- `loopLockOwner` and `selfLockOwner` now both name the driver's pid, so `loopLockExit` releases what the children took. Correct.
- Teardown `killLoop`: it kills the record's pid, now the driver, only while the loop lock is held. The driver is ended earlier by `endOwned` anyway. Correct.
- `drivewiring` drive `RunE`: `InProcess` is set on `c.spec` before `driverStep` reads it, and production leaves `Spawn` nil. Correct.
- `parsedOnce` and `markdownRenderer` (`sync.OnceValue`): safe for concurrent use, and a parse panic repeats on every call. Tier0 render tests cover each panel. Correct.
- `writeStartHeapReportAndExit`:
  - Env unset, or a command that is not waiting: it returns. Correct.
  - Write fails: stderr and exit 1. Correct.
  - Env set: exit 0 without running the verb. The variable is inherited by children, so a waiting verb exits 0 without running (F4).
- `measureStartHeap` and `anonymousKiB`: the line `Anonymous: 1234 kB` parses, and a missing file gives -1. Correct.
- `placeholderArgs`, `requiredFlagArgs`, `waitingCommandArgs`: nil `Args` gives none, `ExactArgs(2)` gives 2, and an unknown flag type gets `placeholder`, which fails loudly. Correct.
- `inuseBytesByPackage`: record line `1: 64 [2: 128] @ …` gives 64, frame lines split on tabs, and it stops at `# runtime.MemStats`. Correct.
- `packageOfFunction`: `.../internal/hubview.parsedOnce.func1` gives `.../internal/hubview`, and `strings.(*Builder).Grow` gives `strings`. A last path segment that holds a dot, such as `gopkg.in/yaml.v3.(*parser).x`, gives `gopkg.in/yaml` (F5).
- `topPackages`: correct, including when n exceeds the number of packages.

**Findings**

F1. BLOCKING, design. `internal/shedverbs/loopwait.go:273`, reached through `internal/loomcli/drivewiring.go:80`.
- On Windows the in-process loop puts the long-lived driver into a kill-on-close named job.
- At the end of `runLoop`, the deferred release closes the job's only handle, and Windows then terminates every process in the job, the driver included.
- So every loop end kills the Go driver after the envelope is written and before it settles the stop.
- Evidence:
  - `internal/shedverbs/loop.go:292-299`: `HoldNamedJob` with a deferred `release`.
  - `internal/proc/namedjob_windows.go:31,63-71`: `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, the job assigned to `CurrentProcess()`, and release is `CloseHandle(job)`.
  - `internal/proc/tied.go:103`: "puts the calling process into a kill-on-close Windows job object".
- Fix: under `InProcess`, hold no named job in the waiter's process, or open the job once for the driver's life and keep the handle open.

F2. MEDIUM, design. `internal/shedverbs/loopwait.go:266-274`.
- A crash of the in-process loop that the recover does not reach now kills the driver and leaves no exit mark in the loop log. Examples: a panic in a goroutine (`gopanic.Go` with no catcher on the driver's context, or the plain goroutines in `runChild` and `recordTerminatingSignals`), or a runtime fatal error.
- The crash text goes to the driver log instead of the loop log.
- The next driver's `deadLoopStop` then reports the wrong cause: "a kill of the loop and its keeper that no process can catch likely ended it, as by SIGKILL or the out-of-memory killer". It names a keeper that no longer exists, and its loop-log excerpt lacks the crash.
- Before this change the keeper marked `keeper process N exited: exit status 2`, and the crash lines sat in the loop log.
- Evidence:
  - `internal/shedverbs/loopwait.go:349-357`: `unmarkedExitCause`.
  - `loopwait.go:336-338`: `outputExcerpt` over the loop log.
  - `internal/gopanic/gopanic.go`: with no catcher, Go re-panics.
  - `loop.go:718`: plain `go func(){ waitDone <- child.Wait() }()`.

F3. LOW, design. `internal/shedverbs/loopwait.go:270`.
- The recovered-panic mark `process %d panicked in the waiter's process` names the driver's pid as the loop's process.
- `deadLoopStop`'s detail then reads as the loop process's exit, and the summary's statement that the waiter reports the loop as gone without an envelope holds.
- But `killStepTree` runs on `rec.Child`, which can still name a child the panic left in flight, while the driver lives. That is the intended behaviour, so this is a note only: correct apart from the wording.

F4. LOW, design. `cmd/lym/startheap.go:66-79`, `cmd/lym/main.go:321-323`.
- `LYM_START_HEAP_REPORT` set in the environment makes every waiting verb exit 0 without running. Examples: `gate test`, `gate card-verify`, `loom drive`, and `shed step` as a loop's child.
- Every child a lym process starts inherits the variable.
- One stray export turns gates into silent passes and makes step children leave no envelope.
- Evidence: `startheap.go:43-44` (doc: "exits 0 without running its verb"), and `lymbin.RunWithEnv` appending to `os.Environ()`.
- Fix: exit non-zero, or unset the variable for children once it is read.

F5. NIT, design. `cmd/lym/startheap_integration_test.go:291-298`.
- `packageOfFunction` cuts at the first dot after the last slash.
- So a package whose last path segment holds a dot, such as `gopkg.in/yaml.v3`, is logged as `gopkg.in/yaml`, which skews the attribution log only.

Tool calls:
1. `internal/shedverbs/step.go:336-372` and `installPauseGate`: to compare the detached loop's child argv and the run-process gating with the in-process path. The context lacked the step verb's loop entry.
2. `internal/tendercli/gate.go` `InstallNetworkGate`: to check whether the loop process's run-process annotation held anything the driver now lacks (it does not). The context lacked it.

No throwaway repositories were created.
