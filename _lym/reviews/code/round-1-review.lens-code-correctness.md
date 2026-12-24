```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the committed diff. No code was run; every case below was walked by reading.

**List: function or branch, case run, result**

*actionengine/runner.go*
- `Execute`, outcome write: mark set before the write gives "stopped by X". A failed write returns the error, and the locks end with the process. Correct.
- `heedStop`: no record gives the zero ending, a read error fails the run, and a mark gives "stopped by". Correct in itself; its place in `steps` is finding 1.
- `steps`, stop before the claim: `Stop` writes the mark with `Runner` zero, the claim keeps it, and the first `heedStop` ends the run. Correct.
- `steps`, stop between the first `heedStop` and `holdJob`: correct on Linux, wrong on Windows (finding 1).
- `steps`, stop between the second `heedStop` and the script: SIGTERM is uncaught, so the runner dies. The shell gets the parent-death signal, and the keeper kills any recorded group. Correct.
- `takeLandLock`: a failed record write only warns. Correct.

*actionengine/stop.go*
- `Stop`: recorded outcome refused; second stop keeps the first caller; failed `end` returns an error and a retry works. Correct.
- `stoppable`: unknown slug, released action, other machine. Correct.
- `reasonSuffix`: empty reason. Correct.

*actionengine/record.go*
- `LandLockHolder`: no running action, no record, dead runner, runner still waiting for the lock. All give an empty slug. Correct.

*actionengine/keeper.go*
- `outcomeOf`: zero `Ended` settles at once; missing script setting settles at once. Correct.
- `outcomeOf`: `Settings` error past 30 minutes. Wrong (finding 2).
- `judge`: every D5 row, plus unclaimed with a mark, inside and past the minute. Correct.
- `settle`, `StartNext`: launch failure, script gone from the config, back to draft. Correct.

*actionengine/report.go*
- `Reports`: draft with a pending wait or a park, and a zero settling time. Correct.
- `fillReport`: settings error, missing log, unreadable log. Correct.
- `lastLines`: empty file, file under 16 KiB, cut inside a rune. Correct.

*dobbyengine*
- `reportActions`, `tellAction`: failed orch post, failed knock-off, restart, empty memory, repeated draft episode. Correct, except an action first seen over an hour after it settled (finding 3).
- `keepActionTold`: nil map and nil `told`. Correct.
- Line renderers: empty commit, no waiting entries, no handle. Correct. No knock-off holds the script's output.
- `settleActionStep`, `noteActionStep`: settling error with a filled step. Correct.

*actioncli*
- `stopAction`: operator, orch, run's agent, board read error. Correct.
- `stopCommand` output on a second stop: wrong caller (finding 4).
- `hubPrime`, `scriptSettings`, `configuredScript`, `DobbyActions` with nil reports. Correct.

*Others*
- `selfexec.RunsInstalled`, `CanReexec`: zero watcher and failed stat. Correct.
- `relayengine`: `closingStencilOf`, `putsStepToOperator` and `dispatch` with an empty slug. No hold and no drop applies. Correct.
- `hibernatecli` and `hibernateengine`: `actionHoldingLandLock` and `readLandLock` with an unreadable board, a free lock, and a held lock with no action. Correct.
- `boardengine.WaitedOnBy`: no waiting entries, and a done one. Correct.
- `actionconfig.script`: key unset. Correct.

**Findings**

1. **LOW, design, `internal/actionengine/runner.go` (`steps`).** On Windows, a stop that lands after the first `heedStop` but before `holdJob` ends nothing.
   - `TerminateNamedJob` finds no job and returns false with no error, and `EndRecord` signals nothing there, so the verb reports success.
   - The runner then waits for the land lock without a limit, takes the parent lock and levels the prime. It sees the mark only at the second `heedStop`, so the script never runs, but landings can be held meanwhile.
   - Fix: run `holdJob` before the first `heedStop`.
   - Evidence: the step order in `runner.go` `steps`; `internal/actioncli/stop.go`, the `end` callback; `internal/proc/namedjob_windows.go`, the `ERROR_FILE_NOT_FOUND` branch; `internal/runproc/end.go`, `end`, the windows return.

2. **LOW, design, `internal/actionengine/keeper.go:106-112`.** The settings are read before the 30-minute bound is applied, so an `action.yaml` that does not load blocks the settling of a recorded success past that bound.
   - Input: result `done`, `Ended` 40 minutes ago, dobby still on the old binary, `Settings` returns an error. `outcomeOf` returns that error on every tick.
   - The action stays `running`, and its dependents and the next action wait. D5 says to settle once 30 minutes have passed.
   - It also hits a script without `replaces_lym` whenever the installed binary differs. An old dobby facing a config key only the new build knows is one way to get there.
   - Fix: read the settings only while `sinceEnd < reexecBound`.

3. **LOW, design, `internal/dobbyengine/actionreports.go:114` (`tellAction`).** An action that this dobby itself failed can go unreported.
   - `StartNext` can set `failed` late in a tick, for a script gone from the config or a runner that did not launch. The report comes only on the next tick.
   - If the dobby is down for over an hour in between, the first look finds no memory and `old` is true. `Orch` and `Operator` are then marked as told, with no line and no knock-off.
   - Evidence: `internal/dobbyengine/loop.go` `tick`, where `settleActionStep` runs before `startActionStep`; `keeper.go`, the failed branches of `StartNext`.
   - Fix: record the untold state when the step settles the action, or report again after the start step.

4. **NIT, consistency, `internal/actioncli/stop.go:54`.** A second stop prints the wrong `stopped_by`.
   - The output uses `ActorFromEnv()`, while `Stop` keeps the first caller. After an orch's stop whose `end` failed, the operator's retry prints `operator`, and the action settles as "stopped by ly:orch".
   - Evidence: `internal/actionengine/stop.go:28`.

**Tool calls**
- Read `QuestionChaseID`, the knock-off prefix and header handling, `operatorposts.go` and `slackProgramPost`. My context lacked them, and I needed to know whether an action's lines are misread as a chase or a run's knock-off. They are not.
- Read `holdOperatorHalt`, `settledStop`, the signal handlers, `state.UpdateJSON`, `KillTree`, part of the board's write section and `entryTime`. My context lacked these callees of the changed code.

No throwaway repository was created.
