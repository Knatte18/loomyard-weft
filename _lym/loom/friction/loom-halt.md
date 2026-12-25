loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/weaverengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/weaverengine; tier1 github.com/Knatte18/loomyard/internal/weaverengine rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 432, 9.6 past the 422.4 a baseline of 352 allows, git calls 432, 9.6 past the 422.4 a baselin.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/weave-batch-gate-parent-merge/.lym/verify/verify-1.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

--- PASS: TestRun (0.01s)
--- PASS: TestRunVerify_MergesTheParentForItsCostBaselines/the_plan-level_verify_passes_on_the_merged_tree,_and_halts_with_the_merged_tip_when_the_finding_stands (0.12s)
=== RUN   TestRunVerify_MergesTheParentForItsCostBaselines/a_batch_gate_merges_the_parent_itself_and_leaves_only_a_conflict_to_the_run's_parent
--- PASS: TestRunVerify_MergesTheParentForItsCostBaselines/a_batch_gate_merges_the_parent_itself_and_leaves_only_a_conflict_to_the_run's_parent (0.20s)
--- PASS: TestRunVerify_MergesTheParentForItsCostBaselines (1.22s)
PASS
lym test cost: {"processes":432,"git_calls":432,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":20674039,"write_bytes":73709368,"read_calls":69685,"write_calls":43605,"minor_faults":108421,"major_faults":2,"voluntary_switches":2922,"involuntary_switches":46},"user_seconds":2.6035579999999996,"system_seconds":4.014797}
ok  	github.com/Knatte18/loomyard/internal/weaverengine	1.327s
gate test: budget notice: tier1 github.com/Knatte18/loomyard/internal/weaverengine rose past its cost baseline on septim: CPU seconds 7.7, 0.8 past the 6.9 a baseline of 3.9 allows; its re-run came in within it, so it passes
gate test: tier1 builds with GOFLAGS="-trimpath -p=32 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 2.6s discovered 2902 passed 2893 failed 0 skipped 9 wall 31.1s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261225T193852Z-tier1-594518.log
gate test: tier1 skipped 7 tests for a missing program or host capability (first github.com/Knatte18/loomyard/internal/gatecli TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap: tierrun_memorycap_linux_test.go:242: this host has no systemd user manager that caps a scope's memory) on the farm machine septim, so those tests did not run; way forward: give the farm the program or capability the reason names, then re-run the same command
gate test: started 7 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 120dc8ecba38addad96cd1c18f7b45e06ffb9bf1`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261225T193852Z-tier1-594518.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/weaverengine rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 432, 9.6 past the 422.4 a baseline of 352 allows, git calls 432, 9.6 past the 422.4 a baselin...
gate test: the change touches contracts/stencils/weaver/weaver-template-batch.md, docs/overview.md, internal/gatecli/closing.go, internal/gateslot/failedruns.go, internal/landingshed/finalize_batchgate.go, internal/landingshed/seam_enforcement_test.go, internal/runplan/verifyreport.go, internal/veri...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
gate test: farm skips: the farm skipped 7 tests for a missing program or host capability, and 7 of them did not run on this machine either, so this call's verdict does not cover them; way forward: take the step the lines above name
budget findings: github.com/Knatte18/loomyard/internal/weaverengine; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/weaverengine; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks a landing that lowered a cost baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/weave-batch-gate-parent-merge/.lym/logs/trace-20261225T192953Z-05e945aed65c9a04-526708.log

history:
- Preflight / done / 2026-12-25T19:29:48Z
- Record-Write / done / 2026-12-25T19:29:51Z
- Drift-Baseline / skipped / 2026-12-25T19:29:53Z
- Drift-Await / skipped / 2026-12-25T19:29:55Z
- Drift-Expect / skipped / 2026-12-25T19:29:57Z
- Darn-Write / stuck / 2026-12-25T19:38:53Z
