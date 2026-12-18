loom halted blocked at Code-Bouncer

```
bounce budget exhausted for Code-Bouncer; Code-Burler-Fix routed here stuck: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/farmlive. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose. Full log: /home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/.lym/verify/verify-15.log Log tail: om/Knatte18/loomyard/internal/testkit/envkit	3.950s --- PASS: TestEnforcement_FabricVocabulary/tree-scan (3.97s) --- PASS: TestEnforcement_FabricVocabulary (3.97s) === RUN   TestEnforcement_LocationLiterals === RUN   TestEnforcement_LocationLiterals/tree-scan --- PASS: TestEnforcement_LocationLiterals/tree-scan (0.14s) === RUN   TestEnforcement_LocationLiterals/predicate === RUN   TestEnforcement_LocationLiterals/predicate/EmptyAddressOf --- PASS: TestEnforcement_LocationLiterals/predicate/EmptyAddressOf (0.00s) === RUN   TestEnforcement_LocationLiterals/predicate/BareWithField --- PASS: TestEnforcement_LocationLiterals/predicate/BareWithField (0.00s) === RUN   TestEnforcement_LocationLiterals/predicate/SliceOfPointers --- PASS: TestEnforcement_LocationLiterals/predicate/SliceOfPointers (0.00s) === RUN   TestEnforcement_LocationLiterals/predicate/MapOfPointers --- PASS: TestEnforcement_LocationLiterals/predicate/MapOfPointers (0.00s) --- PASS: TestEnforcement_LocationLiterals/predicate (0.00s) --- PASS: TestEnforcement_LocationLiterals (0.14s) PASS lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":70711055,"write_bytes":899467,"read_calls":14721,"write_calls":426,"minor_faults":0,"major_faults":0,"voluntary_switches":0,"involuntary_switches":0},"user_seconds":8.021303,"system_seconds":0.408773} --- PASS: TestLaunchSpecLiterals_AreListed/RealModule (1.08s) --- PASS: TestLaunchSpecLiterals_AreListed (0.01s) PASS lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":40738715,"write_bytes":9889182,"read_calls":13348,"write_calls":1811,"minor_faults":0,"major_faults":0,"voluntary_switches":0,"involuntary_switches":0},"user_seconds":4.525227,"system_seconds":0.362098} ok  	github.com/Knatte18/loomyard/internal/lymcwd	7.803s ok  	github.com/Knatte18/loomyard/internal/shuttleparity	4.888s gate test: tier0 builds with GOFLAGS="-trimpath -p=4", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone gate test: tier0 guard host local wait 1.4s discovered 201 passed 201 failed 0 skipped 0 wall 11.8s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261218T175138Z-tier0-3597850.log gate test: started 15 test binaries in guard tier0 gate test: --gate "code-burler-fix" lints no comments, so this call checked none; check them with `lym loom lint-comments --base c24da7b619d274cdafbb034f4e25e552bde5dd5b` gate test: failure report, every failure of this call: tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261218T175119Z-tier1-3597850.log:   gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/farmlive took 81.4s on septim and 64.1s on neve in its re-run, over its budget of 60s, the default; slowest tests: TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn 64.1s, TestAReleaseOfTheServersMachineInstallsOnTheMachi... gate test: the change touches PATTERN.md, cmd/lym/daemonwakeups_test.go, cmd/lym/farm.go, cmd/lym/farmroute_enforcement_test.go, cmd/lym/hubfacts.go, cmd/lym/hubfacts_integration_test.go, cmd/lym/networkmodule_test.go, docs/gate-farm.md, docs/languages.md, docs/overview.md, docs/rust-hub.md, interna... gate test: failed runs: tier1 (exit 1); the exit code is tier1's budget findings: github.com/Knatte18/loomyard/internal/farmlive; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/farmlive; way forward: act on each named package's budget finding line: cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost the change must raise, state why with lym gate baseline raise <package> --reason <why> gate test: the change adds or edits tier0 tests in cmd/lym that this call does not run: TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor; way forward: lym gate test --tier 0 ./cmd/lym -- -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor)$' This round's own fixer report (/home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/_lym/reviews/code/round-1-fixer-report.md) was written before this gate ran. Rewrite it to reflect the repair you are about to make.; way forward: run "lym loom resume" in the task worktree: the resume grants the row one more budget; a goto keeps the spent budget and grants none
```

producer: Code-Bouncer
state: blocked
anomaly: bounce-budget-exhausted
history_entries: 32
trace_file: /home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/.lym/logs/trace-20261218T175143Z-ede28f194b01231a-3841078.log

history:
- Preflight / done / 2026-12-18T12:27:09Z
- Record-Seed / done / 2026-12-18T12:27:11Z
- Ahead-Check / done / 2026-12-18T12:27:47Z
- Ahead-Await / done / 2026-12-18T12:27:48Z
- Drift-Baseline / skipped / 2026-12-18T12:27:50Z
- Parts-Write / skipped / 2026-12-18T12:27:52Z
- Parts-Plan-Write / skipped / 2026-12-18T12:27:53Z
- Plan-Write / done / 2026-12-18T12:55:50Z
- Plan-Bouncer / stuck / 2026-12-18T12:56:39Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T13:05:51Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T13:10:33Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-18T13:11:03Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T13:19:59Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T13:23:14Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-18T13:24:20Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T13:27:26Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T13:27:42Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-18T13:28:06Z
- Dependency-Await / reroute / 2026-12-18T14:54:19Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T15:04:39Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T15:07:50Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-18T15:09:01Z
- Plan-Bouncer / done / 2026-12-18T15:10:31Z
- Dependency-Await / done / 2026-12-18T15:10:43Z
- Drift-Await / skipped / 2026-12-18T15:10:44Z
- Drift-Expect / skipped / 2026-12-18T15:10:46Z
- Weave / done / 2026-12-18T16:57:01Z
- Drift-Verify / skipped / 2026-12-18T16:57:05Z
- Code-Bouncer / stuck / 2026-12-18T16:57:34Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T17:03:47Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T17:51:39Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-18T17:51:43Z
