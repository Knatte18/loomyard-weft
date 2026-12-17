```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: for each guard, refusal or branch a card adds, can a real entry point reach it, and does the guarded site recur unguarded elsewhere?

**Per guard: reachable or not**
- Card 9, `farmlisten.Run`'s error on duplicate channel names or frame types: reachable only through wiring. It is a fail-loud wiring guard, as the card says. No finding.
- Card 9, `hub.control` dropping a frame no channel claims: reachable. The guarded site recurs unguarded; see finding 2.
- Card 9, `Receive` arriving before `Open` (a pushed release answered by `FrameProvisionState`): reachable whenever a farm is pushed a release. See finding 2.
- Card 9, an empty `Options.Machine` (a listener that still reports its release): reachable when `runFarmListen` cannot read the name. Held.
- Card 11, `ServeRole` ending with exit 2 on an unknown `RoleEnv`: reachable through the environment. Held.
- Card 11, the `farmstart.Jobs` refusal of a job that asks for a guard or a prebuild: reachable, but the state that triggers it is not defined; see finding 1.
- Card 12, `servedLanguages` panicking when no languages were handed in: reachable only through wiring. `RunMode` calls `UseLanguages` first, and both TestMains hand languages in. The outside users of `farmserve` (`hubview`, `viewcli`, `machinecli`, gatecli's farmlink test) call `ReadPeerRuns`, `StatusDirs`, `OwnUserServeArgs`, `IDFiles` and `RunningExit`, none of which reaches `servedLanguages` (language.go:95–101, 213, 222). Held.
- Card 12, a hand-built `ramRoot` with nil `Jobs`: it is asked only about files in the prebuilt store. Card 14's own-user options leave `Jobs` unset over a fresh RAM root, where no such file exists. Not reachable in production. Held.
- Card 12, a nil `TempDir` as an error: reachable only through a hand-built `Options` that leaves it out. The card names the builders that set it. Held as far as I read.
- Card 12, `ToolFloors` with an empty floor or a line that does not parse: reachable through test options. Held.
- Card 18, the order in `sshdLacks` (lookups, then `no_new_privs`, then the subordinate range): every branch is reachable. Inside a farm run that lacks `newuidmap`, the reason is the plain lookup error, which `missingToolSkip` matches, so the farm still reruns the test. Held.
- Card 2, `children_other.go`'s no-ops: never reached on Linux, as the card intends. Held.

**Findings**

1. MEDIUM · consistency · `_lym/plan/11-farm-starter.md` (Intent, `Jobs` refusal; also card 10's `Guards` and card 15's claim)
   - Summary: the stand-in refuses "a job that asks for a guard", but no card defines that state. Card 10's `Guards` also carries the pipe wait and the sample period. If the stand-in is built to refuse any non-zero `Guards`, it refuses every request that sets `PipeWaitDelay`, and many tests the plan keeps on the stand-in do. That breaks card 15's claim "A request these tests send asks for no guard" and D3's acceptance that the moved tier1 tests pass with their assertions unchanged.
   - Fix: name the trigger as `Watching || MemoryGuarding`, and say the stand-in honours or ignores `PipeWaitDelay` and `SamplePeriod`.
   - Evidence: `internal/farmwire/runmessages.go:101-112` (the guard fields); `internal/farmserve/runner.go:221-228` (all of them go into `gaterun.Guards`). Requests that set `PipeWaitDelay`:
     - `internal/farmserve/runner_integration_linux_test.go:140` (the base request of `TestRunnerMode`);
     - `internal/farmserve/ramroot_integration_linux_test.go:163` and `:278`;
     - `internal/farmserve/runsession_integration_linux_test.go:76`;
     - `internal/farmlisten/socket_integration_linux_test.go:74` and `:105`, which card 15 moves beside the server.

2. MEDIUM · design · `_lym/plan/09-link-channels.md` (Intent, `Receive` before `Open`, and "drops a frame none claims")
   - Summary: the farm's answer to a pushed release (`FrameProvisionState` naming why it is down) reaches the record only through the `ProvisionChannel` that claims that frame type. A listener wired with no provision channel drops it, and the down cause of the release push goes unrecorded. Yet the overview's `channels-by-name` decision says releases stay the listener's own.
   - Fix: the listener keeps recording the release-down answer itself, or `Run` refuses an `Options` with no channel that claims `FrameProvisionState`.
   - Evidence: card 9's own Intent text on `Receive` before `Open`, on `hub.control` dropping unclaimed frames, and on `ProvisionChannel` claiming `FrameProvisionState`; `00-overview.md`'s Shared Decision `channels-by-name` ("leases, runs and releases stay the listener's own").

**Tool calls**
1. Grepped runmessages.go and runner.go for the guard and prebuild fields: I needed the request fields that card 10's `Guards` carries.
2. Read runmessages.go:95-125 and runner.go:205-250: I needed how the request's guard fields reach `gaterun.Attempt`.
3. Grepped the farm tests for requests that set guard fields: I needed whether the tests the plan keeps would reach the stand-in's refusal.
4. Read the memory-guard row in runsession_integration_linux_test.go: I needed to confirm that row belongs to the oversized-result check, which card 14 moves out.
5. Listed the `farmserve` symbols used outside the package: I needed whether any lym-process caller reaches the `servedLanguages` panic.
6. Traced the callers of `servedLanguages` and `lackingPackages`: same reason, for the panic guard's reach.

I created no throwaway repository.
