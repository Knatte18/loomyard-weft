loom halted blocked at Darn-Write

```
The gate merged the parent branch's tip cf5f990c5b3460879e98cba105eb0b44a78f185c and ran again on the merged tree.

The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/gitexec, github.com/Knatte18/loomyard/internal/lock, github.com/Knatte18/loomyard/internal/runpusher; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/gitexec, github.com/Knatte18/loomyard/internal/lock, github.com/Knatte18/loomyard/internal/runpusher; tier1 github.com/Knatte18/loomyard/internal/gitexec declares 49 tests, past the 48 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; tier1 github.com/Knatte18/loomyard/internal/lock declares 21 tests, past the 20 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; tier1 github.com/Knatte18/loomyard/internal/runpusher declares 46 tests, past the 45 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-ac39a7/.lym/verify/verify-2.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

ok  	github.com/Knatte18/loomyard/internal/loomcli	8.350s
--- PASS: TestSyncFlow/NothingPendingNeverContactsOrigin (7.20s)
--- PASS: TestSyncFlow (8.91s)
PASS
lym test cost: {"processes":2841,"git_calls":2841,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":111498421,"write_bytes":98007853,"read_calls":404553,"write_calls":129870,"minor_faults":751398,"major_faults":163,"voluntary_switches":13358,"involuntary_switches":9456},"user_seconds":10.837024,"system_seconds":4.230491}
ok  	github.com/Knatte18/loomyard/internal/boardengine	12.037s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 1.9s discovered 5403 passed 5396 failed 0 skipped 7 wall 54.6s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T163936Z-tier1-2365927.log
gate test: started 11 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base cf5f990c5b3460879e98cba105eb0b44a78f185c`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T163936Z-tier1-2365927.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/gitexec declares 49 tests, past the 48 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-driven...
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/lock declares 21 tests, past the 20 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-driven te...
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/runpusher declares 46 tests, past the 45 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-driv...
gate test: the change touches cmd/lym/filelength_test.go, cmd/lym/main.go, internal/beamcli/dobbydeps.go, internal/boardengine/board.go, internal/boardengine/pushreplayflow_test.go, internal/boardengine/sync.go, internal/boardengine/syncflow_test.go, internal/fabricengine/bolt.go, internal/fabriceng...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
budget findings: github.com/Knatte18/loomyard/internal/gitexec, github.com/Knatte18/loomyard/internal/lock, github.com/Knatte18/loomyard/internal/runpusher; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/gitexec, github.com/Knatte18/loomyard/internal/lock, github.com/Knatte18/loomyard/internal/runpusher; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks the landing that set its baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
gate test: the change adds or edits tier0 tests in cmd/lym that this call does not run: TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet; way forward: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-ac39a7/.lym/logs/trace-20261223T162017Z-264965ecfe7f690d-2014832.log

history:
- Preflight / done / 2026-12-23T16:20:14Z
- Record-Write / done / 2026-12-23T16:20:16Z
- Drift-Baseline / skipped / 2026-12-23T16:20:18Z
- Drift-Await / skipped / 2026-12-23T16:20:19Z
- Drift-Expect / skipped / 2026-12-23T16:20:20Z
- Darn-Write / stuck / 2026-12-23T16:39:37Z
