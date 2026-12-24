```yaml
lens: code-correctness
outcome: reported
```

Task: as the code-correctness fork, run each function and branch the diff changes with a concrete input and report what breaks.

**List (function or branch: case run: verdict)**

actionengine/runner.go
- `Execute`: claim refused → the error is returned and the record is untouched. Not started → locks are freed before the record is written. Failed or done → recorded, then freed. The final `update` fails → the error is returned and the dobby settles "without an outcome". Correct.
- `waitEnding`: err, paused, reason and all-empty. Correct.
- `holdJob` refused → fails before any lock. Correct.
- `takeLandLock`: contended then paused, acquire error. Correct.
- `takeParentLock`: unreadable pause record, `ErrPaused`, cancelled ctx, granted. Correct.
- `levelPrime`/`pull`: prime lock spent, pull refused, records stop. Correct. **Hub pause standing when the pull's git call starts: wrong (F1).**
- `confirmStart`: board gone, front task, adopt hold, script gone, HEAD error, pause. Correct on its own; see F2 for the pairing with the dobby.
- `runScript`: exit 3, timeout, shell not started, moved HEAD, ctx ended. Correct. If recording the script's process fails, it is only logged and the script runs on.
- `free`: called twice, or with nil. Correct.

actionengine/record.go
- `claim`: second claimant refused. Correct.
- `observe`: runner records its outcome and exits between the reads. Correct. **Runner claims between the reads: wrong (F3).**
- `runnerLives`: pid 0, reused pid. Correct.

actionengine/keeper.go
- `judge`: each result, 59 s and 60 s unclaimed. Correct for the observation it is given.
- `unclaimedFor`: dobby restart → a fresh minute, so settling is only later. Correct.
- `outcomeOf`: other machine, unreadable record, `KillTree` error (retried next tick). Correct.
- `settle`: another run id → no line. Correct.
- `boardReason`: hub path, over 400 characters. Correct.
- `StartNext`: none ready, failed, draft, launch error. Correct. **Standing adopt hold with the prime owned here: wrong (F2).**

boardengine
- `NextAction`: running, parked, pending, tie. Correct.
- `StartNextAction`: none ready, script gone, unstamped operator script, config unreadable. Correct.
- `SettleAction`: wrong run id, empty status, removed entry. Correct.
- `clearActionRun`, `actionSettledText`, `eventActor`: empty and short commits. Correct.
- `Store.Prune`: zero settled time, exactly 7 days, kept dependants. Correct.

dobbyengine
- `actionStep`: nil seam, settle error, pause, passes held. Correct in isolation. **Reached through `tick` under other holds, or after a failing earlier step: wrong (F4).**

battenshed and battencli
- `PrimeWaits.Lock`, `CleanPrime`, `TipLanded`, `pause`: contended, spent bound, read error, pause, cancel. Land's reasons, prefixes and sleep sequence are as before. Correct.
- `PrimeDirty`, `PullPrime`, `PrimeTipOnOrigin`, `PushPrimeTip`, `HubLock`, `CommandEnv`: same behaviour as the moved bodies. Correct.

actioncli
- `runRunner`: register error → the run stays unclaimed and fails after a minute. Correct.
- `leaveStarterScope`: no bus, refusal; the join is bounded at 5 s, below the claim minute. Correct.
- `launchRunner`: directory, log and start errors. Correct in itself, but it passes on the run-process mark (F1).
- `readBoard`, `readStanding`, `configuredScript`, `pauseCovers`: missing board, unreadable record. Correct apart from F2.

runproc: `RoleActionRunner` is spared in `EndSubject`'s pass over the subject. Correct.

**Findings**

**F1. BLOCKING, design. `internal/actionengine/runner.go`, `pull` (also `internal/actioncli/launch.go`, `launchRunner`).**
A hub pause that stands when the pull starts blocks the runner without limit while it holds the land, parent and prime locks.
- `lym beam dobby` is a run command (`internal/beamcli/cli.go:586`), so `InstallNetworkGate` sets `LYM_RUN_PROCESS` in its environment (`internal/tendercli/gate.go:56-58`).
- `launchRunner` passes on `os.Environ()` minus only the strand name, so the runner is `heldByPause` (`gate.go:141-143`) and its gate is not exempt.
- The pull's ctx carries no gate. `gateFor` then returns the installed gate with `context.Background()` (`internal/pauserecord/hold.go:352-357`), and `WaitUncovered` has no deadline. The 10-minute `pullCtx` therefore does not end the wait.
- Concrete case: both locks are free and the prime is clean, so no wait reads the pause flag. The hub is paused, and the fetch waits until the resume.
- D4 requires a pause to free both locks at once and the pull to stop after 10 minutes. A hub pause is confirmed only once the land lock is free (`internal/hibernateengine/watch.go:608`), so it is never confirmed. This is the hazard D4 names.
- Fix: read the pause right before the pull. Give the pull a context that carries a gate (`pauserecord.WithGate` on a ctx that ends on the bound or on a pause), and end a pull the pause held as "not started".

**F2. BLOCKING, design. `internal/actionengine/keeper.go`, `StartNext` (reading built in `internal/actioncli/hub.go`, `readBoard`).**
The start does not check for a standing adopt hold, so a ready action starts, gives way and starts again for as long as the hold stands.
- The dobby's `adoptHolds` is set only while another machine owns the beam (`internal/dobbyengine/handover.go:64`). Bolt's `adopt` and `adopt-fix` holds stand until the adopt's check is green (`internal/boardengine/registry.go:20-24`), so also after the prime is owned here.
- A task's start reads `owners.HoldOf` (`internal/battencli/dobbyreads.go:869`). `readBoard` reads the owners but never the holds, and neither `StartNext` nor `NextAction` checks them.
- The runner's `readStanding` does read `HoldOf` and ends "not started". The dobby settles the action as released, and the next `StartNext` starts it again.
- Each round writes the board twice, takes the land and parent locks and pulls the prime.
- D3 requires that no adopt hold stands at the start.
- Fix: put the hold into `Reading`, hold `StartNext` on it, and settle as before.

**F3. MEDIUM, design. `internal/actionengine/record.go`, `observe`.**
A runner that claims its run between the two reads is settled as failed while it lives.
- The first read finds no runner, so `runnerLives(zero)` is false. The second read holds the new claim with no result.
- `judge` (`keeper.go`, case `""`) then sees `runnerLives == false` and `Runner.PID != 0`, and returns "the runner ended without an outcome".
- The healthy run then finds the board no longer naming it and runs no script. The action stays failed until someone releases it by hand.
- The window is short, but it opens on every tick that looks at a run not yet claimed.
- Fix: when the first read names no runner, or another one than the second, judge the liveness of the second record's runner and read again, or report the run as still going.

**F4. MEDIUM, design. `internal/dobbyengine/loop.go`, `tick` (the `actionStep` call), and the comment on `actionStep` in `internal/dobbyengine/actions.go`.**
Settling is skipped under holds that should stop only the start.
- `actionStep` runs only inside `if scheduling`, so an anchor move, an adopt hold and an owed catch-up each stop the settling too.
- `drivePasses`, `tearDownLeftovers`, `settleParkedRuns` and `resumeParkedRuns` return from the tick before it on an error. One that keeps failing leaves a finished action `running`, its dependants waiting and a dead runner's stray script alive.
- D5 has the dobby settle "On each tick".
- The comment "Every hold on the starts of the prime's passes … holds the start alone" is untrue for these holds. The `AnOwedCatchUp` row calls `actionStep` directly, so it does not show that `tick` skips the step.
- Fix: settle outside the scheduling block and ahead of the steps that can return, and keep the start where it is.

**Tool calls (4 of 6)**
1. Grep for the network gate's installers, the readers of `UnderAdopt` and `HoldOf`, `scopeJoinTimeout` and `withUnread`: the context held none of these.
2. Listing of the gate types and functions in `gitexec`, `gitrepo` and `pauserecord`: needed to find the gate's wait.
3. Read of `pauserecord/hold.go`, `tendercli/gate.go`, the task start's hold read in `dobbyreads.go` and the gate installation in `cmd/lym/main.go`: one hop beyond the pull and the start.
4. Read of `heldByPause`, `runCommand`, the dobby verb's annotations, `WaitUncovered` and the `gitexec` hold: confirms F1's path.

No throwaway repository was created.
