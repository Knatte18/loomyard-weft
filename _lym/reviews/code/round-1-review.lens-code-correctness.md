```yaml
lens: code-correctness
outcome: reported
```

Task: run every function and branch the diff adds or changes on concrete inputs, through the code-correctness lens.

**Cases run**

- `tenting.Inside`: unset gives false and `"1"` gives true. Any non-empty value, `"0"` included, also reads as inside. Correct for the one value the code writes.
- `Confinement.LineWithEnv`:
  - Session with nil env gives `-- 'env' 'LYM_TENTED=1' 'sh' -c …`. Correct.
  - Session with entries puts the mark before them. Correct.
  - Session with `Tenter == ""` returns the line unchanged, with no mark. Correct, since nothing is confined.
- `Confinement.Argv`:
  - Session with nil env: the clone of nil is nil, a new map is made and the mark set. Correct.
  - Session with `{"X": ""}`: `-u X` comes before `LYM_TENTED=1`. Correct.
  - The caller's map is not changed, because it is cloned. Correct.
  - Session false leaves earlier behaviour as it was. Correct.
- `CheckLine` on a Session confinement: the check start also carries the mark, which is harmless. Correct.
- `operatorLaunchInTenter`: the switch on with tenter found gives an argv carrying the mark, and the outer `launch.Env` is untouched. Correct.
- `Runner.checkTenterStart` and `launchInTenter`: Cmd and ResumeCmd are both marked, and an exit-only or empty line is left alone. Correct.
- `RefuseHubDaemonInTent`: no mark gives nil; the mark gives an error naming the daemon and a way forward. The control flow is correct, but the way forward is wrong for the farm daemons (F1).
- `RefuseHubDaemonFromSession`: a narrowed session wins first; then the tent check runs. Correct.
- `RefuseSpawnOutsideArea`: a tented process is refused before any area read, so the dobby and creel daemon are refused. Correct.
- `runFarmStart`: a tented process with a live listener goes on to the foreground SSH start; one with none is refused. Correct.
- `runFarmPair` and `startFarmListener`: a tented process is refused unconditionally before anything starts. The flow is correct, but the way forward is wrong (F1).
- `startFarmInBackground`: in a tent with the listener live and a farm connected, no start would be due, yet it refuses. The caller then logs a Warn on every gate call (F2).
- `run.go` farm block: in a tent with no live listener, `ensureFarmListener` refuses, a line is printed and the tiers run locally. Correct.
- `SpawnSync` in a tent returns nil and spawns nothing. Its callers (heddle, tender, ownerset, the event recorder) all take nil. Nothing is told or logged (F3).
- `starter.start`:
  - Tented with ifAhead returns false, nil and reads nothing, so no `settleLevelEntry` runs. Only the dobby, which is unconfined, calls with ifAhead, so this is correct.
  - Tented for the board target: false, and the dobby's `restartHubPushers` covers `BoardTarget` through `StartIfAhead`. Correct while a dobby runs.
- `StartMilestone` in a tent writes the milestone and PushNow to the ledger, then the start answers false. The callers (`statuscommit`, commit-records' `pusher_started`) ignore or report false faithfully. Correct.
- `TestRefuseHubDaemonInTent` clears both variables in each row. Correct.
- Tests elsewhere that expect a spawn, or a refusal other than the tent's, assume the mark is absent and do not clear it (F4).

**Findings**

F1. MEDIUM · design · `internal/hubgeom/areaboot.go:150-151`
The tent refusal always names `lym beam start` as the way forward. For the farm listener and the farm start that is wrong, because no `lym beam start` or dobby path starts a farm listener or a farm start.
- Evidence: the listener is started only in `gatecli`, at `pair.go:513`, `farmroute.go:349` and `farmssh.go:487`. A grep of `internal/beamcli` and `internal/dobbyengine` found no farm listener or start.
- Fix: let the caller supply the way forward. For the farm, name `lym gate farm start` (or a re-run of the gate call) from a host shell outside any tent; `lym gate farm pair` names that same verb run from a host shell.

F2. LOW · design · `internal/gatecli/farmssh.go:544`
`startFarmInBackground` refuses before it reads the listener and computes `due` (lines 547-561). In a tent, every gate call with a live listener therefore logs `gate test: cannot start the farm's server over SSH` (`run.go:228-229`), including the normal case where no start was due.
- Fix: move the tent check to after `if !due { return nil }`.

F3. LOW · design · `internal/boardengine/spawn.go:31` and `internal/runpusher/start.go:172`
Inside a tent, `SpawnSync` and `starter.start` skip the pusher silently: no log line, and nil or false to the caller.
- With no dobby running, for example an operator's `lym claude` session with no beam up, board writes and run commits stay unpushed and nothing says why.
- Fix: log once, naming the dobby's tick as what will push.

F4. LOW · design · `internal/hubgeom/areaboot_linux_test.go:42` and the spawning rows of `internal/boardengine/spawn_linux_test.go`
These tests do not clear `tenting.InsideEnv`. A test binary that inherits `LYM_TENTED=1` would make `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` fail, because the tent refusal comes before `lym area init` is named. It would also make `RegistersUnderTheHubOwner` and `UnwritableRecordDirStillSpawns` fail, with zero records.
- When this happens: gate tiers re-set inside tenter only the variables they list (`gaterun/child_unix.go:40`, `gateslot/pool.go:630`), so the mark reaches a test binary only if the hub's tenter policy keeps `LYM_TENTED`. I could not see that policy from this worktree.
- Fix: `t.Setenv(tenting.InsideEnv, "")` in those tests.

No throwaway repositories were created.

Tool calls:
1. `internal/loomcli/wiring.go:222-245` and `internal/battencli/commitstatus.go:165-190`, to see how `StartMilestone` callers treat false; not in the manifest.
2. A grep of `reedengine` and `tmuxkit` for `-e`, `update-environment` and `set-environment`, to see whether a client's mark reaches tmux panes; not in the manifest.
3. A grep for `StartPush()` callers, to see what a false start makes `statuscommit` and commit-records do; one hop beyond call 1.
