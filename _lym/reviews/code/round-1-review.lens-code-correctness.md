```yaml
lens: code-correctness
outcome: reported
```

Restating the task: I reviewed the code-correctness lens. For each changed function and branch I ran one concrete input and recorded the result.

**Per function or branch: the case run, and whether it is correct**
- `RunPassInProcess` (inprocess.go): a panic raised inside `RunRootCtx`. The recover defer runs first and sets code 2, then unregister, then `stop`. Correct. Passing `primeAnchor=""` makes `WithCwd` panic after the recover defer is registered, so it is recovered too. Correct.
- `RunPassInProcess`: the panic happens before `registerSeededRun`, so `unregister` is nil and its guard skips it. Correct.
- `RunPassInProcess`: a panic in a goroutine the pass starts, such as the `stopOnCancel` watcher or anything below the pass. It is not recovered. Finding 3.
- `registerSeededRun`: the verb is "status", so it returns. Correct. If `Register` fails, it logs and `unregister` stays nil. Correct. If the record is already gone, `Remove` ignores ErrNotExist. Correct.
- `InProcessRecord`: PGID is 0, so `planRecords` builds no group unit for it. Correct.
- `ender.end` with an InProcess record: the pid is spared. Its unregistered children are spared too, which is a regression. Finding 1.
- `quitRecord` with an InProcess record: returns nil,nil. Its only caller is `runpusher/holder.go:160`, under HubOwner. Correct.
- `stopOnCancel`: no cancel ever begins, so waits go 1, 2, 4, 8, 16, 30, 30 s and the watch ends on `done` or `ctx.Done`. Correct. When a cancel is present, it calls `stop()` and returns, and `close(done)` is still called once by the defer. Correct.
- `driveRun` with inProcess set: it skips `ensureDobby` and returns nil after `SetExit`. Correct.
- `goDriver.run` ctx check after Step: a cancel that ends the loop before the watch fires. Finding 2.
- `DriveVerb` deferred release: on the normal path the release is idempotent through `released`. On a panic the release runs before the outer recover. Correct.
- `LoopSpec.Dir` empty: `cmd.Dir=""` keeps the caller's working directory. Correct.
- `spawnPass` (dobbypass.go): `args[1:]` drops "batten", which matches the command root. Correct. A non-zero exit with no envelope gives empty error text. Finding 5.
- `daemon.spawn` while held: it returns before `delete(liftPending)`, so the lift is kept. Correct. The exit trigger is lost. Finding 4.
- `startReady` and `resumeParkedRuns` while held: both return nil. Correct. `startFirstPass` is reached only through `startReady`, so it is covered.
- `tick` `passesHeld`: with a nil `BinaryReplaced` it is false. After `reexecFailed` it is false. Correct. The length of the hold is Finding 6.
- Re-exec condition `len(d.flights)==0`: flights are deleted only in `collectExits`. Correct.

**Findings**

1. MEDIUM · design · `internal/runproc/end.go:268` (spared map) with `internal/battencli/inprocess.go` `registerSeededRun`
   - A cancel's `End` no longer reaches the unregistered children of an in-process pass.
   - Before, they were descendants of the batten pid and were signalled.
   - Example: the bootstrap child started with `exec.Command(...).Run()` and no context at `internal/battencli/wire.go:1480`. The pass blocks on it, ignoring its ended context, and keeps the driver lock past `CancelLockWait` (2 min, `internal/pairteardown/loop.go:21`). The cancel then reports busy.
   - Evidence: the new `end_test.go` row leaves the unregistered pid 77 alone; `wire.go:1480-1490`.

2. MEDIUM · design · `internal/sheddriver/drive.go:227-233`
   - The context-ended exit is checked only after Step returns.
   - When a cancel's `EndForCancel` ends the loop before the cancel watch fires (up to `cancelWatchCeiling`, 30 s, `inprocess.go`), Step returns an error while ctx is still live.
   - The driver then runs `handBackFailure`, which parks the run and notifies the parent in the middle of the cancel.
   - Before, the cancel's `End` sent SIGTERM to the batten pid first. The summary lists this only as an open risk.
   - Evidence: `drive.go:231-237`; `inprocess.go` constants and the watch loop.

3. MEDIUM · design · `internal/battencli/inprocess.go:282` (watch goroutine) and `RunPassInProcess`
   - The recover covers only the caller's goroutine.
   - A panic in the cancel-watch goroutine, which calls `readCancelLock`, or in any goroutine the pass starts, ends the whole dobby and every other run.
   - This contradicts the goal's line "never the dobby or another run".
   - Evidence: the `stopOnCancel` goroutine has no recover; the summary's own open risks say the same.

4. LOW · design · `internal/dobbyengine/passes.go:540-547` with the `d.exitsRead = nil` at the end of `drivePasses` (~line 311)
   - While passes are held, `spawn` returns, but the exit that called for the next pass is cleared at the end of the same tick.
   - Once the hold lifts, the run waits for a probe tick or a status write instead of getting its owed next pass at once.
   - Evidence: `passes.go` `drivePasses`, the line after the planning loop.

5. LOW · design · `internal/beamcli/dobbypass.go` `spawnPass`/`passErrorText`
   - `waitErr` is always nil, and logger and child output no longer reach the tail buffer.
   - A non-zero pass that printed no envelope now reports empty error text, where it used to report "exit status N" or the stderr tail.
   - The `waitErr` parameter and its branch are now dead.
   - Evidence: dobbypass.go, `passErrorText(output.Bytes(), nil)`.

6. MEDIUM · design · `internal/dobbyengine/loop.go:656` and `tick` (`passesHeld`)
   - Once a replaced binary is seen twice, no pass of any run starts until every pass in flight has ended.
   - A pass runs to its next halt or yield, through agent sessions and gates, so it can last hours.
   - One lym install therefore stalls every other run's continue, resume and first passes for as long as the longest pass in flight.
   - Before, detached passes survived the re-exec and nothing was held.
   - Evidence: the `loop.go` re-exec condition and `tick`; `passes.go` `spawn`.

No throwaway repositories were created.

Tool calls (7, one over the cap of 6):
1. grep for `QuitRecord` callers and `d.spawn` call sites: needed to judge the `quitRecord` change and how held spawns are planned.
2. `passes.go` 255-330: the planning around `spawn` and when `exitsRead` is cleared, which my context lacked.
3. `drive.go` 150-230: the driver's run loop and its defers around the new ctx check.
4. grep for clihelp finish-step registration: whether a panic skips the exit steps.
5. `clihelp/exec.go` 55-72: `onFinish` and its callers.
6. grep for cwd-dependent calls and `exec.Command` on the pass path: the working directory of the children an in-process pass starts.
7. `wire.go`, `loopkeeper.go`, `runpusher/start.go` spans: each child's Dir and whether it honours a context, which Finding 1 relies on.
