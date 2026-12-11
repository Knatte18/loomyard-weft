```yaml
lens: guard-reach
outcome: reported
```

## guard-reach lens report

I traced each guard, refusal or branch the cards add, to see whether a real entry point reaches it and whether the site it guards recurs somewhere unguarded.

**Per guard, reachable or not:**
- **Card 1, retry when no daemon answers.** Reachable. `BrokerDial` (card 3) builds the client with a nil spawn, and `connect` then returns `connLostError` (`internal/creelengine/client.go:106-107`).
- **Card 1, retry on unknown-verb text.** Reachable. An old daemon decodes the request, ignoring the `broker` key it does not know, then runs `resolve` and then `dispatch`. `dispatch` answers `creel: unknown verb %q` (`internal/creelengine/server.go:289-295`, `:567`). A caller the old daemon cannot place is refused in `resolve` instead, and that refusal comes back at once, which is the card's own rule for other refusals.
- **Card 1, any other refusal returned at once.** Reachable.
- **Card 2, `start` refusing a non-empty `GateSpec` on a brokered runner.** Reachable. Inside a tent, weaver's run starts its batches gated (card 6). The tackler's `StartGated(spec, nil)` is ungated and correctly passes.
- **Card 2, `runningMatch` refusing several matches.** Reachable, but only through a race: two starts with the same files before either run is listed.
- **Card 2, join exits for `Ended`, absent and cap passed.** Reachable: a killed runner, a run out of scope, a stub that never finishes.
- **Card 2, `RunKind`, `Relaunch` and `JoinRun` on a runner with no broker.** Fail-loud wiring guard. Every caller checks `Brokered`, the tent mark, or comes through `pairShuttleRunner` first.
- **Card 2, `BrokerReed` pane ops returning `NoBrokerRequest`.** Reachable through `Send`, `Inject` and the other pane paths.
- **Card 4, `Access` choosing by the tent mark.** Reachable. The nil-dial refusal is a fail-loud guard.
- **Card 5, `lym shuttle join` on a runner that is not brokered.** Reachable from a host shell.
- **Card 5, `newCardFixer` empty owner.** Reachable. With an empty owner, `Registrar` returns nil and registers nothing (`internal/gatefixer/registrar.go:19-21`).
- **Card 6, `lym burler run` refusal in `runCmd`.** Reachable. The pre-run's wiring only builds engines, which touches no socket.
- **Card 7, `wireStandalone` refusal.** Reachable only when a tented process runs webster from a directory outside every hub. `ResolveMode` routes that case there (`internal/webstercli/wiring.go:99-101`).
- **Card 7, `runCmd` tented branch.** Reachable, but drops `--fresh` (finding 4).
- **Card 8, `tentedStep` in `resolvePersistentPreRun`.** Reachable before `arm`. A tented driver's `driverStep` child also reaches it.
- **Card 8, `runDriverSpawnAndWait` tented branch.** Reachable, but it fires for both driver arms and replaces the parked-driver resume (findings 1 and 3).
- **Card 8, `tentedResume` with no driver strand listed.** Reachable.
- **Card 8, `Call.Settle` with `Brokered` set.** Reachable through the `arbiter` verb in a tent.
- **Card 9, `dispatch` with `ToParent` and a nil `ParentReceiver`, and the program-sender branch.** Both are fail-loud wiring guards.
- **Card 9, `postCmd --parent` tented branch.** Reachable.
- **Card 9, `orchroute.Live` tented branch.** Reachable through loom's `decision` and `parent-review` in a tent.
- **Card 10, reedcli pre-run refusal.** Reachable, but over-reaches on verbs a broker request covers (finding 2).
- **Card 10, areacli `attach-client` and `place-window`.** Reachable: both are hidden verbs a tented pane can run. The guarded site recurs unguarded at `boot-session` (finding 5).
- **Card 10, orchcli pre-run refusal.** Reachable. Of the refused verbs, only `status`, `stop`, `watch` and `move-account` touch `c.strands`, and only `remote-control-on` calls `HubStrands`. `refresh`, `distill`, `withdraw`, `rules` and `resume-context` touch none of them, so card 10's claim holds. But `status` and `stop` are covered by a broker request (finding 2).

**Findings:**

1. **BLOCKING, consistency.** `_lym/plan/08-loom-through-broker.md`, `runDriverSpawnAndWait` bullet. The tented branch replaces the whole function with `RunKind(KindLoomDriver)` for every driver arm. But the function serves both arms:
   - an LLM run spawns through `startLLMDriverArm`;
   - a Go run spawns through `spawnGoDriver`, followed by the Go-only run-lock handshake (`internal/loomcli/start.go:459-480`).

   The dependency's `loom-driver` runner always calls `startLLMDriverArm`, per the ahead snapshot's card 8 `loom-driver` bullet. So a tented `lym loom start` of a Go-seeded run would start an LLM driver. The branch needs to check `mustUseLLMDriverArm(driver)` and refuse the Go arm naming the host shell, or route it some other way.
2. **MEDIUM, decision.** `_lym/plan/10-tented-reed-verb-refusals.md`, reedcli and orchcli bullets. D6 refuses only "a verb whose reed work no broker request covers". Card 10 also refuses verbs whose reed work `list` or `end` does cover:
   - reed's `status`, `list` and `remove`;
   - orch's `status` (`c.strands.Strands`, `internal/orchcli/status.go`) and `stop` (`c.strands.RemoveStrand`).

   The orch's own tented session is pointed at `lym orch status` by its verbs' help text (`internal/orchcli/refresh.go:75`, `distill.go:27`), so it would now hit this refusal.
3. **MEDIUM, consistency.** `_lym/plan/08-loom-through-broker.md`, `runDriverSpawnAndWait` bullet. On a live strand with the park marker present, today's path resumes the parked driver with `resumeParkedDriver` (`internal/loomcli/start.go:418-431`). It also leaves a working driver alone, or waits for a hand-back (`:433-456`). The tented branch sends every case to `loom-driver`, whose runner refuses a live driver. So a tented `lym loom start` of a parked run no longer wakes it. The parked-live case should go through `Relaunch(RelaunchLoomResume)`.
4. **MEDIUM, consistency.** `_lym/plan/07-webster-through-broker.md`, `runCmd` paragraph. The tented branch calls `RunKind(KindWebster, worktree, 0)`, and the `webster` kind's request carries no fresh flag. A tented `lym webster run --fresh` therefore silently runs a non-fresh `websterengine.Run`, where today it passes `RunOptions{Fresh: fresh}` (`internal/webstercli/run.go`). The flag needs either a refusal inside a tent, naming the host shell, or a carrying field.
5. **LOW, design.** `_lym/plan/10-tented-reed-verb-refusals.md`, areacli bullet. The guarded site recurs unguarded: `lym area boot-session` builds `reedengine.New` (`internal/areacli/inside.go:248-271`). Card 10 does not refuse it, and card 11's note does not list it, so a tented run of it fails on the refused socket grant instead of naming the host shell.
6. **LOW, consistency.** `_lym/plan/08-loom-through-broker.md`, `tentedStep` bullet. The branch forwards only `--arbiter-attempt`. A tented `lym loom step` without `--until-stop`, or with a run-id argument, becomes the host runner's `--until-stop` step of the worktree, through the snapshot's `driverStep` path. The card should state the mapping, or refuse a step that is not `--until-stop` inside a tent.

**Tool calls:**
1. `internal/creelengine/server.go` `serve` and `resolve`: the order before `dispatch`, to check the unknown-verb reach. The manifest held only `dispatch`.
2. burlercli and webstercli wiring and `webstercli` `runCmd`: the pre-run order and the flags the tented branch drops. Not in the manifest.
3. orchcli verb files grep: which verbs touch reed fields. The manifest held only the registration.
4. `internal/loomcli/start.go` `spawnOrAwaitPark` and `driverPaneProbe` sites: how the caller handles the lock, and where else strands are read. Beyond the manifest's span.
5. `internal/gatefixer/registrar.go` and `internal/lock/lock.go` `Release`: the empty-owner path, and whether a double release is harmless. Not in the manifest.

I created no throwaway repositories.
