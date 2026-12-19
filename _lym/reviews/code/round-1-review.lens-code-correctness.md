```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with a concrete case.

## Cases run

- **`gopanic.Go` with a catcher, panic "boom":** the recovered value and stack reach the catcher. Correct.
- **`gopanic.Go` with no catcher:** it panics again with the value, so the process crashes as before. Correct.
- **`gopanic.Go` with a nil-returning fn:** `recover()` is nil and it returns. Correct.
- **`RunPassInProcess`, panic on the pass's own goroutine:** the catcher logs and sends to the buffer. `select` takes `panicked`, then `stop()`, the error envelope and a return of 84. `end()` removes the record. Correct.
- **`RunPassInProcess`, cancel watch panics while the pass is still running:** `panicked` wins and 84 comes back at once. The pass goroutine later sends into the buffered `exited` and nothing leaks. Correct.
- **`RunPassInProcess`, goroutine panic that races the pass's normal end, or comes after the return:** the catcher logs before it sends, so `exited` can be read first. The non-blocking check then finds `panicked` empty and the normal code comes back. The panic is logged only: no halt, no re-exec. Finding F4.
- **`RunPassInProcess`, two goroutines panic:** the second send drops through `default`. Correct.
- **`keepUnregister` after `end()`:** the record is removed at once, under the mutex. Correct.
- **`keepUnregister` before `end()`:** the record is stored, and `end()` removes it once. Correct.
- **`stopOnCancel` watch panics, then `stopWatch` runs:** `close(done)` is still safe. Correct.
- **`spawnLoop`, `watchLoopFiles`, `watchDirectory` given ctx:** ctx serves only the catcher lookup, and a cancelled ctx changes no behaviour. With an injected `loop.Watch`, ctx is unused. Correct.
- **`collectExits`, panicked exit of a listed run:** `owePanicReexec` sets `reexecOwed` and `passesHeld` mid-tick, so later spawns in the same tick (`drivePasses`, `resumeParkedRuns`, `startReady`) are held. `passExited` records `PassPanic` and posts the notice. Correct.
- **`collectExits`, panicked first pass with no status file:** the re-exec is owed and the exit reads as a refused start. No mark is written. Correct, as the summary states.
- **`passExited`, `PassExitPanicked` when `UpdateState` fails:** no mark is recorded and no notice goes out, but the hold and the re-exec still happen. After the re-exec the run has no mark and gets passes again. Finding F5.
- **`panickedPassHalted`, `Notice` returns an error:** `post` logs a Warn and nothing retries, so the halt notice is lost while the run stays halted. Finding F5.
- **`panicHalt`:**
  - mark nil: no halt. Correct.
  - `panickedHere` set: halt, mark kept. Correct.
  - Baseline nil with a zero `StatusModified` (no status file): the baseline becomes a non-nil pointer to zero time, so a status file that appears later lifts the halt. Correct.
  - Baseline set and the status file later deleted (zero time): it halts. Correct.
  - Baseline set and a newer write: the mark is dropped. Correct.
- **`panicHalt`, which writes count as a lift:** any write to batten's status file past the baseline lifts the halt, including one by the run's detached shed loop. That loop outlives the pass and the re-exec (the waiter returns "the loop keeps running"). Finding F1.
- **`settlePanicHalts`, `UpdateState` fails after a lift:** the "halt lifts" line is already logged while the mark stays. The tick errors, the next tick lifts again and logs a second time. The log is slightly wrong but the state is consistent. Not raised.
- **`settlePanicHalts`, mark for a slug no longer in `s.Runs`:** that slug is skipped. Correct.
- **`drivePasses`, halted run:**
  - `kind` stays `passNone` and `heldExits` is cleared for it.
  - The `case d.panicHalted` branch leaves `d.busy` alone.
  - The `liftPending` cleanup is unchanged.

  Correct.
- **`resumeParkedRuns`, halted parked run:** it is skipped. Correct.
- **`reexecWhenIdle`, owed re-exec while another flight or a teardown runs:** it returns, and the next loop pass retries. Correct.
- **`reexecWhenIdle`, owed re-exec when idle:** `reexecForPanic` runs and `CheckBinary` is skipped for this pass. Correct.
- **`reexecForPanic`, hibernate carrier holds:** `holdReexec` returns without either callback. `reexecOwed` stays true and the passes stay held until the sequence ends. Correct.
- **`reexecForPanic`, exec fails:** `reexecOwed` becomes false and `reexecFailed` true. Setting `reexecFailed` also switches off the replaced-binary pass hold for the rest of the image. Finding F2.
- **`reexecForPanic`, exec fails with ETXTBSY because a deploy is rewriting the binary in place:** nothing retries. The locks stay held and the halted runs stay halted until a hand stop and start. Finding F3.
- **`Watcher.Reexec`:**
  - `exec` nil, because `New()` could not resolve the executable: `failed(errNoExecutable)` and no exec. Correct.
  - Exec succeeds: it never returns. Correct.
  - Exec fails: Warn plus `failed(err)`. Correct.
  - Under a test binary, `execSelf` refuses: `failed(errUnderTest)`. Correct.
  - No two-sighting rule and no failed-identity rule. Finding F3.
- **`hubDobbyDepsStarting`:** `Reexec` is set on the base deps, so beam dobbies get it too. On the prime it is wrapped by `holdReexec`. Never nil. Correct.
- **New `passes_test` subtest:** it walks the panic, the held other pass, the re-exec once idle, the restart, the baseline and the lift. The test logic is correct.

## Findings

**F1. MEDIUM, design, `internal/dobbyengine/passpanic.go:34-48` (`panicHalt`)**
- **Summary:** the halt lifts on any write to batten's status file past the new image's baseline. That includes a write by the run's detached shed loop, which outlives both the panicked pass and the re-exec. A step finishing after the re-exec therefore lifts the halt with no fix and no hand pass. The dobby then gives the run a pass that can panic again, so the run goes through a fresh panic and re-exec each time a step completes.
- **Evidence:**
  - `internal/shedverbs/loopwait.go:121-123`: the waiter stops waiting but "the loop keeps running".
  - `internal/shedverbs/loopwait.go:143-147`: the keeper is spawned to outlive the waiter.
  - `internal/battencli/dobbyreads.go:412`: `StatusModified` is the modification time of `shedrun.StatusFile`, the file the loop's step children update.
  - `passpanic.go:44`: `run.StatusModified.After(*mark.Baseline)` lifts the halt.

**F2. MEDIUM, design, `internal/dobbyengine/passpanic.go:136` (`reexecForPanic`, failed callback)**
- **Summary:** a failed panic re-exec sets `d.reexecFailed = true`. In `tick` that flag switches off the `BinaryReplaced` pass hold for the rest of the image. After a deploy, passes keep starting, so the binary re-exec may never find an idle moment. The flag was meant for a failed binary identity, which `selfexec` already marks; this failure has nothing to do with a new binary.
- **Evidence:**
  - `internal/dobbyengine/loop.go:881`: `!d.reexecFailed && d.deps.BinaryReplaced()`.
  - `loop.go:686` field doc: "after which a replaced binary holds no pass".

**F3. MEDIUM, design, `internal/selfexec/selfexec.go:117-131` (`Reexec`) and `internal/dobbyengine/passpanic.go:132-140`**
- **Summary:** `Reexec` execs the path whatever its state. It has neither the two-sighting guard nor the failed-identity guard that `CheckWith` uses against a binary caught mid-write. An exec during an in-place deploy fails (ETXTBSY), or execs a broken binary. On failure the dobby never retries in that image: the panicked pass's locks stay held, and its runs stay halted until a hand `lym beam stop` and `lym beam start`.
- **Evidence:**
  - `selfexec.go:87-100`: `CheckWith`'s two guards.
  - `internal/shedverbs/loop.go:700-702`: in-place deploys happen ("the executable was open for writing, as while a deploy replaces it in place").
  - `passpanic.go:136`: `reexecOwed = false`, so nothing retries.

**F4. LOW, design, `internal/battencli/inprocess.go:103-122` (`RunPassInProcess`)**
- **Summary:** a goroutine panic is lost when the pass's own goroutine sends its exit before the catcher sends. The catcher logs first, then sends, so the non-blocking check after `<-exited` can find `panicked` empty. A panic after the return goes the same way; the `spawnLoop` reaper outlives the pass. Either panic is only logged, and the exit reads as normal: no halt and no re-exec, though the goroutine may have held a lock without a defer.
- **Evidence:**
  - `inprocess.go:92-99`: the catcher logs, then does a select-send.
  - `inprocess.go:112-118`: the exit is read first, then a non-blocking check of `panicked`.
  - `loopwait.go:179`: the reaper waits on the detached keeper.

**F5. LOW, design, `internal/dobbyengine/passes.go:650-697` (`passExited`, `PassExitPanicked` branch) and `passpanic.go:101-105`**
- **Summary:** two ways the halt is lost or goes unnoticed while the panic still gets its re-exec:
  - When `UpdateState` fails, `passExited` returns before `panickedPassHalted`. No mark and no notice are recorded, yet `owePanicReexec` already holds the passes and owes the re-exec. After the re-exec the run carries no mark and is passed again.
  - When `post` fails, the halt notice is dropped with a Warn and never retried. The run stays halted with no way forward sent to anyone.
- **Evidence:**
  - `passes.go:683-685`: the early return on a failed state write.
  - `passes.go` (`collectExits`): `owePanicReexec` runs before `passExited`.
  - `loop.go:715-723`: `post` only logs a failure.

## Tool calls

1. Read `internal/dobbyengine/passes.go:650-700` and `loop.go` `post`. My context held `passExited` only as diff hunks, without its failure return or the `post` helper.

I created no throwaway repositories.
