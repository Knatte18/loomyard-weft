loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/tools/deploy; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/tools/deploy; tier1 github.com/Knatte18/loomyard/tools/deploy declares 16 tests, past the 15 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; tier1 github.com/Knatte18/loomyard/tools/deploy rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 94, 87 past the 7 a baseline of 5 allows, git calls 94, 87 past the 7 a baseline of 5 allows; way forw.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/deploy-gate-before-install/.lym/verify/verify-1.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

--- PASS: TestSignedDeploy_InstallsAndSignsOnlyAfterAGreenReleaseGate/GreenGate (0.14s)
Signed release of c2ecc1b0c70d2735d65409c3c03a985d4fbac47a into /srv/lf/8hds/tmp/lym-1001/rvvtq/TestSignedDeploy_InstallsAndSignsOnlyAfterAGreenReleaseGateGree3035823537/001/state/lym-release
--- PASS: TestSignedDeploy_InstallsAndSignsOnlyAfterAGreenReleaseGate/GreenGateWithNoLymInstalled (0.14s)
--- PASS: TestSignedDeploy_InstallsAndSignsOnlyAfterAGreenReleaseGate (0.00s)
PASS
lym test cost: {"processes":94,"git_calls":94,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":61017283,"write_bytes":46052664,"read_calls":15588,"write_calls":2250,"minor_faults":89200,"major_faults":3,"voluntary_switches":4581,"involuntary_switches":1687},"user_seconds":0.492152,"system_seconds":0.326166}
ok  	github.com/Knatte18/loomyard/tools/deploy	0.198s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 2.0s discovered 1391 passed 1382 failed 0 skipped 9 wall 20.0s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T163452Z-tier1-2290672.log
gate test: tier1 skipped 7 tests for a missing program or host capability (first github.com/Knatte18/loomyard/internal/gatecli TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap: tierrun_memorycap_linux_test.go:248: this host has no systemd user manager that caps a scope's memory) on the farm machine septim, so those tests did not run; way forward: re-run the same command with --host local; a call whose times are compared with farm runs is not repeated that way alone, as lym gate timed-host-rule says
gate test: started 2 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base e6b0dc58ba80d6e06b88460479f3b8910a65d50e`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T163452Z-tier1-2290672.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/tools/deploy declares 16 tests, past the 15 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-driven tes...
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/tools/deploy rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 94, 87 past the 7 a baseline of 5 allows, git calls 94, 87 past the 7 a baseline of 5 allows; way forw...
gate test: the change touches docs/gate-farm.md, docs/overview.md, internal/gatecli/farmdoc.go, internal/lymdirs/dirs.go, pattern/PATTERN-lym-files.md, pattern/PATTERN-test-speed.md, tools/deploy/doc.go, tools/deploy/main.go, tools/deploy/release.go, tools/deploy/release_test.go, tools/deploy/releas...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
gate test: farm skips: the farm skipped 7 tests for a missing program or host capability, and 7 of them did not run on this machine either, so this call's verdict does not cover them; way forward: take the step the lines above name
budget findings: github.com/Knatte18/loomyard/tools/deploy; other failures: none; tests changed: github.com/Knatte18/loomyard/tools/deploy; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks the landing that set its baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/deploy-gate-before-install/.lym/logs/trace-20261223T162912Z-7a19cc31f53652cd-2180533.log

history:
- Preflight / done / 2026-12-23T16:29:08Z
- Record-Write / done / 2026-12-23T16:29:10Z
- Drift-Baseline / skipped / 2026-12-23T16:29:12Z
- Drift-Await / skipped / 2026-12-23T16:29:14Z
- Drift-Expect / skipped / 2026-12-23T16:29:15Z
- Darn-Write / stuck / 2026-12-23T16:34:54Z
