loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/dobbyengine, github.com/Knatte18/loomyard/internal/reedengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/dobbyengine, github.com/Knatte18/loomyard/internal/reedengine; tier1 github.com/Knatte18/loomyard/internal/dobbyengine declares 594 tests, past the 593 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; tier1 github.com/Knatte18/loomyard/internal/reedengine declares 440 tests, past the 439 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/session-windows-and-env/.lym/verify/verify-3.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

--- PASS: TestBattenCancelFlowAcrossEveryRunShapeOverOneHub/RemoveOfABeamLeavesAPlainProject/FailedFlagClearNamesTheRerunAfterThePush (0.20s)
=== RUN   TestBattenCancelFlowAcrossEveryRunShapeOverOneHub/RemoveOfABeamLeavesAPlainProject/UnreadableBoardRefusesTheFlagAloneCancel
--- PASS: TestBattenCancelFlowAcrossEveryRunShapeOverOneHub/RemoveOfABeamLeavesAPlainProject/UnreadableBoardRefusesTheFlagAloneCancel (0.03s)
--- PASS: TestBattenCancelFlowAcrossEveryRunShapeOverOneHub/RemoveOfABeamLeavesAPlainProject (0.57s)
--- PASS: TestBattenCancelFlowAcrossEveryRunShapeOverOneHub (3.46s)
PASS
lym test cost: {"processes":3397,"git_calls":3397,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":111434562,"write_bytes":35394929,"read_calls":458124,"write_calls":121575,"minor_faults":964450,"major_faults":58,"voluntary_switches":14229,"involuntary_switches":19733},"user_seconds":11.354806,"system_seconds":4.2451430000000006}
ok  	github.com/Knatte18/loomyard/internal/battencli	13.147s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 3.5s discovered 6566 passed 6535 failed 0 skipped 31 wall 24.9s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T142134Z-tier1-470133.log
gate test: started 11 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base dd1c69214041a9ba88eccc6588bbecfcf1faf69a`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T142134Z-tier1-470133.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/dobbyengine declares 594 tests, past the 593 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-...
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/reedengine declares 440 tests, past the 439 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-d...
gate test: the change touches cmd/lym/filelength_test.go, docs/overview.md, internal/battencli/window.go, internal/beamcli/dobbydeps.go, internal/beamcli/dobbysessions.go, internal/dobbyengine/doc.go, internal/dobbyengine/loop.go, internal/dobbyengine/parked_test.go, internal/dobbyengine/pausedruns....
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
budget findings: github.com/Knatte18/loomyard/internal/dobbyengine, github.com/Knatte18/loomyard/internal/reedengine; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/dobbyengine, github.com/Knatte18/loomyard/internal/reedengine; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks the landing that set its baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
gate test: the change adds or edits tier0 tests in cmd/lym that this call does not run: TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet; way forward: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'
gate test: the change adds or edits tier2 tests in internal/reedengine that this call does not run: TestWindowsAndLayout_RealTmux; way forward: lym gate test --tier 2 ./internal/reedengine -- -run '^(TestWindowsAndLayout_RealTmux)$'
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/session-windows-and-env/.lym/logs/trace-20261223T135457Z-24361428a23a9d18-116074.log

history:
- Preflight / done / 2026-12-23T13:54:53Z
- Record-Write / done / 2026-12-23T13:54:55Z
- Drift-Baseline / skipped / 2026-12-23T13:54:58Z
- Drift-Await / skipped / 2026-12-23T13:55:00Z
- Drift-Expect / skipped / 2026-12-23T13:55:02Z
- Darn-Write / stuck / 2026-12-23T14:21:36Z
