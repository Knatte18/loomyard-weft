```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, the readers, docs, tests and rules it forces, covered or not.

**Per-change list**

1. `tenting.InsideEnv`, `Confinement.Session` and `Inside`, plus the `env LYM_TENTED=1` launch line.
   - `tenting_test` and `shuttleengine/tenter_test` assert the new line: covered.
   - `claudecli` has no test asserting the operator launch argv: no test is left stale.
   - The mark's env readers are not covered:
     - reed's tmux-server env scrub (`EnvScrub` and `StripSpawnIdentity`) does not drop the mark (F2).
     - `gatecli.gateEnv` keeps it.
     - The tests that expect a spawn do not clear it (F3).
2. `RefuseHubDaemonInTent` and `RefuseHubDaemonFromSession`, with the farm listener sites moved to them.
   - Callers `pair.go:161` and `:514`, `farmssh.go:487` and `:544`, and `areaboot.go:87`: covered.
   - `hubgeom/doc.go`, the PATTERN entry and its background, and `TestRefuseHubDaemonInTent`: covered.
   - Not covered: the refusal's way forward names `lym beam start`, which starts no farm listener and no farm (F1).
3. `RefuseSpawnOutsideArea` now refuses inside a tent.
   - Callers creel `spawnDaemon` and dobby `Spawn` (`dobbygeom.go:193`); `creelcli/spawn.go` comment: covered.
   - Not covered:
     - `creelcli/doc.go:9` and `docs/overview.md:1087` still say the first verb of a hub starts its daemon, with no word on the tent (F4).
     - `areaboot_linux_test` expects an area refusal and does not clear the mark (F3).
4. `startFarmInBackground` refuses inside a tent.
   - Caller `run.go:228` logs a warning and goes on, as the commit says: covered.
   - Not covered:
     - `farmdoc.go:137` says a gate call starts the listener unless one is live; its next line, that a failed start prints its cause and the call goes on, does cover the refusal.
     - `docs/overview.md:1211` says a gate call runs `lym gate farm start` while no farm is connected, with no word on the tent (F4).
5. The `SpawnSync` tent skip.
   - Callers (`events.go`, `ownerset.go`, `heddlecli`, `tendercli`) ignore the started state: fine.
   - The dobby's tick restarts the board target (`dobbydeps.go` `restartHubPushers`): covered.
   - Its test gains a row, but the spawning rows do not clear the mark (F3).
6. `runpusher` `starter.tented`.
   - `Start`, `StartIfAhead` and `StartMilestone` callers (`loomcli`, `battencli`, `landingdeps`): a false answer is treated as not started, so nothing misreads it.
   - `runpusher/doc.go` and `TestStart` rows: covered.
7. `PATTERN.md` and `pattern/PATTERN-closed-area.md`.
   - No declared PATTERN changes are listed in this round's directive, so the "Declared PATTERN changes landed" check raises nothing.
   - The text matches the code: the farm start goes through `RefuseHubDaemonInTent` alone, which the background's general statement covers.
8. Commit messages.
   - "the farm listener at each of its starts" holds: pair, farm start and `ensureFarmListener` all route through the refusal.
   - "Code runs ... such as gate tiers, are not marked" is not shown by the code (see F3).
   - There are no `Pattern-Departure:` trailers.

**Findings**

- **F1, BLOCKING, design.** `internal/hubgeom/areaboot.go:150-151`, reached from `gatecli/pair.go:161` and `:514` and `farmssh.go:487` and `:544`.
  - The farm listener and farm start refusals name `lym beam start` from a host shell as the way forward, but `lym beam start` starts neither.
  - Evidence: the listener starts only through `startFarmListener`, which is reached from `gatecli` (`pair.go:155`, `farmroute.go:354`). A grep of `beamcli` and `dobbyengine` for a farm listener or start found none.
  - This breaks `PATTERN-refusal-way-forward`, which says a message names the way forward. The right step is `lym gate farm start` or `lym gate farm pair` from a host shell, or a gate call made there.
- **F2, MEDIUM, design.** The reed tmux server spawn, `internal/reedengine/lifecycle.go:467-474`, with the scrub built in `internal/shuttleengines/shuttleengines.go:61-73`.
  - The scrub is the stated chokepoint that keeps a spawned server from inheriting the agent session's identity. It strips only the engines' declared keys and the spawn identity, never `tenting.InsideEnv`.
  - `LYM_TENTED` appears nowhere outside `tenting` and the new call sites.
  - A tmux server started from a tented session therefore carries the mark into every pane it later opens, unconfined ones included. Those panes then refuse the creel daemon, the dobby (so `lym beam start` itself) and the farm listener, and skip every pusher.
- **F3, MEDIUM, consistency.** Tests that expect a spawn or an area refusal do not clear `tenting.InsideEnv`:
  - `internal/boardengine/spawn_linux_test.go`, rows `RegistersUnderTheHubOwner` and `UnwritableRecordDirStillSpawns`;
  - `internal/hubgeom/areaboot_linux_test.go:42`, which wants the `lym area init` refusal.

  `gatecli.gateEnv` (`run.go:965-972`) strips only the strand name, the trace ID and the prebuilt variables, so a gate call made from a marked session hands the mark on.

  Whether it reaches the test binary then rests on tenter's env policy, which this repository does not hold. The commit's claim that gate tiers are not marked rests on that policy alone, and `TestRefuseHubDaemonInTent` is the only test that isolates itself by clearing the narrowed mark.
- **F4, LOW, consistency.** These docs still describe the daemon starts as unconditional:
  - `internal/creelcli/doc.go:9`: "The first verb of a hub starts its daemon detached";
  - `docs/overview.md:1087`, the same claim;
  - `docs/overview.md:1211`: "`lym gate farm start`, which a gate call runs in the background while no farm is connected".

  None says a process inside a tent starts none.

**Tool calls**

1. A grep of the `creelcli`, `gatecli`, `boardengine` and `farmlisten` docs, to find package docs describing the changed spawns, which the manifest did not hold.
2. A grep for `claudecli` operator-launch tests and for docs naming the old refusal, to find stale asserters.
3. A grep of `gatecli/doc.go`, `creelcli/doc.go` and `boardengine/doc.go` for the farm listener and creel spawn statements.
4. A grep of `docs/`, `gatecli`, `creelcli` and the stencil packages for prose about automatic daemon starts.
5. A read of `gatecli/farmdoc.go` and `docs/overview.md` around the matched lines, to check what they claim.
6. A read of `reedengine/lifecycle.go:445-505` and `shuttleengines.go:55-75`, to check whether the tmux server spawn's env scrub would drop the mark.

I created no throwaway repositories.
