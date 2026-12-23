loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/lymnet/farmserve; the change under test edits the test or fixture files of github.com/Knatte18/lymnet/farmserve; tier1 github.com/Knatte18/lymnet/farmserve declares 246 tests, past the 244 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults/.lym/verify/verify-3.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

--- PASS: TestRunnerMode/TheFilterAndTheCoreLimitBoundEveryCommand (0.10s)
--- PASS: TestRunnerMode (0.01s)
--- PASS: TestStartProbes/AClosedPortConnectThatHangsRefuses (0.22s)
--- PASS: TestStartProbes (0.02s)
--- PASS: TestRun/AKeptOffHubIsRefusedAtItsProvisionAndClosedOnceTheKeepOffIsRemoved (1.00s)
--- PASS: TestRun (0.00s)
--- PASS: TestFarmEntryServesItsCommandWordsAlone/ForwardEndsOnceThePolicyDropsThePeer (1.01s)
--- PASS: TestFarmEntryServesItsCommandWordsAlone (0.01s)
--- PASS: TestRunSession/AnApprovalThatRaisesTheSumGrowsThePoolAndGrantsTheLeaseThatWaited (1.16s)
--- PASS: TestServerDialsTheNextCandidateAndFollowsAMovedListener (2.24s)
--- PASS: TestRunSession/TheRunnersTimeoutIsInItsResult (3.01s)
--- PASS: TestRunSession/AnOverdueRunnerThatIgnoresItsEndIsKilled (5.01s)
--- PASS: TestRunSession (0.02s)
PASS
ok  	github.com/Knatte18/lymnet/farmserve	5.494s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 1.7s discovered 3847 passed 3831 failed 0 skipped 16 wall 27.5s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T155124Z-tier1-1498064.log
gate test: tier1 skipped 13 tests for a missing program or host capability (first github.com/Knatte18/loomyard/internal/gatecli TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap: tierrun_memorycap_linux_test.go:248: this host has no systemd user manager that caps a scope's memory) on the farm machine septim, so those tests did not run; way forward: re-run the same command with --host local; a call whose times are compared with farm runs is not repeated that way alone, as lym gate timed-host-rule says
gate test: started 8 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base a1be032b15239fa5de2e948c1fd7196dab7768e9`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T155124Z-tier1-1498064.log:
  gate test: budget finding: tier1 github.com/Knatte18/lymnet/farmserve declares 246 tests, past the 244 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-driven test o...
gate test: the change touches docs/gate-farm.md, internal/gatecli/closing.go, internal/gatecli/detachfixer.go, internal/gatecli/doc.go, internal/gatecli/farmattempt.go, internal/gatecli/farmattempt_test.go, internal/gatecli/farmchoice.go, internal/gatecli/farmchoice_test.go, internal/gatecli/farmdoc...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
gate test: farm skips: the farm skipped 13 tests for a missing program or host capability, and 13 of them did not run on this machine either, so this call's verdict does not cover them; way forward: take the step the lines above name
budget findings: github.com/Knatte18/lymnet/farmserve; other failures: none; tests changed: github.com/Knatte18/lymnet/farmserve; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks the landing that set its baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
gate test: the change adds or edits tier1 tests in internal/gatecli that this call does not run: TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks; way forward: lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks)$'
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/farm-faults-are-infra-faults/.lym/logs/trace-20261223T152859Z-c58687fca76b3211-1224137.log

history:
- Preflight / done / 2026-12-23T15:28:54Z
- Record-Write / done / 2026-12-23T15:28:57Z
- Drift-Baseline / skipped / 2026-12-23T15:28:59Z
- Drift-Await / skipped / 2026-12-23T15:29:01Z
- Drift-Expect / skipped / 2026-12-23T15:29:04Z
- Darn-Write / stuck / 2026-12-23T15:51:26Z
