```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's added and changed functions and branches.

**List: function or branch, case run, result**

- `lifecycle.begin`/`check`/`noted`/`notes`: busy key, closing, idle with and without an action, stop. Correct.
- `checkAction` and the argument builders: unknown name, empty slug, stale ask, owned-elsewhere run, bad row, severity, duration or machine. Correct.
- `checkMachine`/`readFarm`: one unreadable per-task value. Finding 6.
- `childEnv`: session names, farm names, child-marker prefix. Correct.
- `runAction`: begin, findings write, start and register failures. Correct. Verb exits 1 with an `ok:false` envelope: **finding 1**. Publish-then-register order: finding 5.
- `verbRefusal`: the parsing itself is correct; its caller hands it the wrong bytes (finding 1).
- `serveEnd`: ended flight, autonomy key, record present. Correct. Record absent: finding 5.
- `flight`/`finish`/`recordOutcomes`/`NewServer` restore: correct order (outcome written before the hold ends). Key reuse: finding 4.
- `serveAction`, `serveHeader`, `serveAutonomy`, `writeAutonomy`: bad level, busy, level already set, write outlasting the wait. Correct.
- `SetAutonomy`, `autonomySetter`, the `beamcli` click: already-set, start failure, override. Correct.
- `farmPanel.Render`/`connectedRow`: unpaired, one machine, several machines. Correct. `readFarmState` with a dead listener: finding 3.
- `devFiles.*`, `serveStatic`, `ServeHTTP` dev refusal, `loadLayouts`: missing file, `..` name, POST in dev mode. Correct.
- `startingState`, `listenForMode`, `setHanded`, `setActions`, `setOutcomes`: fresh, kept identity, dev and plain. Correct.
- `watchServer`/`stopServer`: replaced with an action in flight, exec failure, no-exec return, SIGTERM. Correct.
- `handToServer`/`awaitActionsAndEnd`: other mode, cap reached. Correct, except finding 7.
- `moveAnchor` view wait, `ViewActions`: **finding 2**.
- `runproc.Remove`, `ReadPushed`, `OriginRecordsPushedAt`, `GateHostOverrides`, `ReadFarmThrottle`, `FarmMachinesOfHub`: missing file or ref, bad value. Correct.
- `readRuns` owned-elsewhere branch, `pushedRecords`, `circlingActions`, `readRows`, `readAsks`, `readHeader`, `readDaemon`: correct.
- `view.js` draft hold and finding rows, `dev.js`: correct.

**Findings**

1. **BLOCKING, design.** `internal/hubview/runaction.go:105`: every verb refusal is lost.
   - The line is `refusal := verbRefusal(stdout.Bytes(), cmd.Wait())`.
   - Go evaluates the call operands left to right, so `stdout.Bytes()` is taken before `cmd.Wait()` runs. At that point the child has just started and the slice is empty. It is also read while the copy goroutine writes the buffer, which is a data race.
   - A refusing verb therefore shows "the verb ended with exit status 1 and gave no refusal; the server log holds its output". The log does not hold it, since stdout goes to the buffer (`runaction.go:131`).
   - A successful verb that ends in `exec.ErrWaitDelay` is reported as a refusal for the same reason.
   - This breaks D9's "its refusal ... is shown under the item".
   - The tier1 tests only check for a non-empty refusal that also appears in the body, which the generic text satisfies (`actions_linux_integration_test.go`, the `decision` case; the farm and header tests likewise).
   - Fix: call `waitErr := cmd.Wait()` first, then pass `stdout.Bytes()`; make one of those tests assert the verb's own refusal text.

2. **MEDIUM, design.** `internal/fabriccli/anchor.go` (`moveAnchor`, the loop after the `passesInFlight` loop): a dobby pass can be cut.
   - The pass wait finishes, then the view-action wait runs for as long as a child lives, and passes are not read again.
   - A dobby pass that starts during that wait is ended mid-way by `EndDobbies`. Before this change, the end followed the pass wait after only the parent lock.
   - Fix: wait in one loop until both readings are empty in the same iteration.

3. **LOW, design.** `internal/hubview/farm.go:183` (`readFarmState`): the bind cause never shows.
   - The listener record is read only `if live`, so a listener that exited on a failed bind gives the zero record.
   - `DownReason` then says "no farm listener is live ... the next `lym gate test` call starts one" instead of `BindCause`.
   - `gatecli` reads the record whether or not the listener is live (`farmroute.go:129` and `:75`, `farm.go:675`).

4. **LOW, design.** `internal/hubview/runaction.go` (`recordOutcomes`) and `server.go` (`NewServer` restore): a stale refusal carries over.
   - Outcomes are keyed by `kind/slug/ask` and never dropped, and they survive a re-exec.
   - A refusal from one halt of a run therefore shows under a later, different halt of that run.
   - A switch's refusal likewise stays until another action on the same switch.

5. **LOW, design.** `internal/hubview/runaction.go:90-97` with `serveEnd`: an end can report done while the child runs.
   - The flight, with its pid, is published before `runproc.Register`.
   - An end posted in between finds no record, and `EndRecord` returns no error and ends nothing (`runproc/end.go:253`).
   - The answer is still "end of <action> done", because `serveEnd` ignores the empty ended list.

6. **LOW, design.** `internal/viewcli/farm.go` (`readFarm`): one bad value disables the whole farm panel.
   - A single task whose `run_settings` `beam.gate_host` is invalid makes `GateHostOverrides`, and so `ReadFarm`, fail.
   - The panel then shows only the cause, and `checkMachine` refuses every throttle switch. The farm and throttle controls are lost over an unrelated override list.

7. **NIT, design.** `internal/viewcli/open.go` (`awaitActionsAndEnd`): when the cap fires with `State.Actions` empty, the refusal reads "still waits for these actions: ;" and names nothing.

Outside my lens: in dev mode `serveStatic` and `devFiles.parse` go through `os.DirFS`, which follows symlinks out of the dev directory.

Tool calls (3):
- `grep` of `runaction.go` and `runproc/end.go`: exact line numbers, and `end()`'s behaviour with no matching record, which the manifest lacked.
- `grep` of the `DownReason` callers and `TaskSettingChainFromBoard`: how other readers treat a dead listener, and the chain head order, neither in the manifest.
- `grep` of `readListener` and `BindCause`: whether a non-live record carries a cause, one hop beyond the manifest.
