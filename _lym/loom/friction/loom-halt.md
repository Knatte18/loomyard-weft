loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/boardengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/boardengine; tier1 github.com/Knatte18/loomyard/internal/boardengine rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: CPU seconds 25.1, 1.6 past the 23.5 a baseline of 15.0 allows, the CPU allowance holding 1s of slack for.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/run-note-default-project/.lym/verify/verify-1.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

=== CONT  TestOriginReconcileFlow/ReconcileOfEndedRuns/A_hub_reconcile_reads_each_pair's_own_run_record_and_tears_down_the_pairs_of_entries_origin's_board_ended/A_teardown_that_refuses_the_pair's_uncommitted_work_reports_its_error_on_the_entry
--- PASS: TestOriginReconcileFlow/ReconcileOfEndedRuns/A_hub_reconcile_reads_each_pair's_own_run_record_and_tears_down_the_pairs_of_entries_origin's_board_ended/A_teardown_that_refuses_the_pair's_uncommitted_work_reports_its_error_on_the_entry (0.00s)
=== CONT  TestOriginReconcileFlow/ReconcileOfEndedRuns/A_hub_reconcile_reads_each_pair's_own_run_record_and_tears_down_the_pairs_of_entries_origin's_board_ended/A_run_record's_entry_whose_code_branch_origin_no_longer_has_is_stopped_and_not_torn_down
--- PASS: TestOriginReconcileFlow/ReconcileOfEndedRuns/A_hub_reconcile_reads_each_pair's_own_run_record_and_tears_down_the_pairs_of_entries_origin's_board_ended/A_run_record's_entry_whose_code_branch_origin_no_longer_has_is_stopped_and_not_torn_down (0.00s)
--- PASS: TestOriginReconcileFlow/ReconcileOfEndedRuns/A_hub_reconcile_reads_each_pair's_own_run_record_and_tears_down_the_pairs_of_entries_origin's_board_ended (1.10s)
--- PASS: TestOriginReconcileFlow/ReconcileOfEndedRuns (0.00s)
--- PASS: TestOriginReconcileFlow (0.00s)
--- PASS: TestSyncFlow/NothingPendingNeverContactsOrigin (7.06s)
--- PASS: TestSyncFlow (7.93s)
PASS
lym test cost: {"processes":2856,"git_calls":2856,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":115622817,"write_bytes":109707473,"read_calls":413082,"write_calls":134428,"minor_faults":753925,"major_faults":18,"voluntary_switches":12577,"involuntary_switches":666},"user_seconds":13.395216,"system_seconds":11.666841}
ok  	github.com/Knatte18/loomyard/internal/boardengine	10.704s
gate test: tier1 builds with GOFLAGS="-trimpath -p=32 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 2.1s discovered 1997 passed 1997 failed 0 skipped 0 wall 38.3s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261225T193458Z-tier1-563351.log
gate test: started 3 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 120dc8ecba38addad96cd1c18f7b45e06ffb9bf1`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261225T193458Z-tier1-563351.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/boardengine rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: CPU seconds 25.1, 1.6 past the 23.5 a baseline of 15.0 allows, the CPU allowance holding 1s of slack for...
gate test: the change touches contracts/stencils/loom/loom-fragment-run-limits.md, contracts/stencils/sampler/sampler-template-agent.md, docs/overview.md, internal/boardcli/cli.go, internal/boardcli/doc.go, internal/boardcli/verbs_test.go, internal/boardengine/board.go, internal/boardengine/doc.go, ...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
budget findings: github.com/Knatte18/loomyard/internal/boardengine; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/boardengine; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks a landing that lowered a cost baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/run-note-default-project/.lym/logs/trace-20261225T192943Z-58465fde5afda599-524877.log

history:
- Preflight / done / 2026-12-25T19:29:39Z
- Record-Write / done / 2026-12-25T19:29:41Z
- Drift-Baseline / skipped / 2026-12-25T19:29:43Z
- Drift-Await / skipped / 2026-12-25T19:29:45Z
- Drift-Expect / skipped / 2026-12-25T19:29:46Z
- Darn-Write / stuck / 2026-12-25T19:34:59Z
