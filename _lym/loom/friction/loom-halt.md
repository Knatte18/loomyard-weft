loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/hardencli; the change under test edits no test or fixture file of them; tier1 github.com/Knatte18/loomyard/internal/hardencli rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 340, 5.2 past the 334.8 a baseline of 279 allows, git calls 339, 5.4 past the 333.6 a baseline of .... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/tent-out-1-exits/.lym/verify/verify-2.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

=== RUN   TestSandboxVerbs/list_shows_the_hubs_later_commands_made,_in_the_order_they_were_made
--- PASS: TestSandboxVerbs/list_shows_the_hubs_later_commands_made,_in_the_order_they_were_made (0.00s)
=== RUN   TestSandboxVerbs/clear_ends_a_process_naming_the_root,_removes_the_hubs_and_leaves_a_directory_beside_the_root
--- PASS: TestSandboxVerbs/clear_ends_a_process_naming_the_root,_removes_the_hubs_and_leaves_a_directory_beside_the_root (0.05s)
=== RUN   TestSandboxVerbs/every_verb_is_refused_in_a_worktree_with_no_seed_and_in_a_darn_worktree
--- PASS: TestSandboxVerbs/every_verb_is_refused_in_a_worktree_with_no_seed_and_in_a_darn_worktree (0.00s)
=== RUN   TestSandboxVerbs/a_worktree_holding_a_root_but_no_hardener_seed_may_clear_it_and_may_not_make_or_list
--- PASS: TestSandboxVerbs/a_worktree_holding_a_root_but_no_hardener_seed_may_clear_it_and_may_not_make_or_list (0.02s)
--- PASS: TestSandboxVerbs (1.44s)
PASS
lym test cost: {"processes":340,"git_calls":339,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":10215366,"write_bytes":2980828,"read_calls":47481,"write_calls":9614,"minor_faults":88905,"major_faults":2,"voluntary_switches":930,"involuntary_switches":218},"user_seconds":1.11333,"system_seconds":0.6577569999999999}
ok  	github.com/Knatte18/loomyard/internal/hardencli	1.485s
gate test: tier1 builds with GOFLAGS="-trimpath -p=4 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host local wait 36.2s discovered 43487 passed 43392 failed 0 skipped 95 wall 186.3s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261222T162952Z-tier1-2630737.log
gate test: tier1 skipped 2 tests for a missing program or host capability (first github.com/Knatte18/loomyard/internal/gatecli TestNextestJUnitContract: junit_integration_test.go:172: cargo is not on PATH) on this machine, so those tests did not run; way forward: give this machine the program or capability the reason names, then re-run the same command
gate test: started 285 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base c0bd9b42420a3859744d28d58af7467f35fab529`
gate test: failure report, every failure of this call:
tier1 (exit 1), log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261222T162952Z-tier1-2630737.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/hardencli rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 340, 5.2 past the 334.8 a baseline of 279 allows, git calls 339, 5.4 past the 333.6 a baseline of ...
gate test: the change touches PATTERN.md, cmd/lym/destructiveguard_test.go, cmd/lym/filelength_test.go, cmd/lym/gitrepoboundary_test.go, cmd/lym/main.go, cmd/lym/removestrand_test.go, cmd/lym/sandbox_coverage_test.go, cmd/lym/stencilseedgate_test.go, cmd/lym/uncontainedwrite_test.go, contracts/specs...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
budget findings: github.com/Knatte18/loomyard/internal/hardencli; other failures: none; tests changed: none; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks the landing that set its baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
gate test: the change adds or edits tier0 tests in cmd/lym that this call does not run: TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestShuttleStop_RemoveStrandOnlyInAllowedPackages; way forward: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet|TestShuttleStop_RemoveStrandOnlyInAllowedPackages)$'
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/tent-out-1-exits/.lym/logs/trace-20261222T153913Z-8eb82ed33ed9248c-1459889.log

history:
- Preflight / done / 2026-12-22T15:39:07Z
- Record-Write / done / 2026-12-22T15:39:10Z
- Drift-Baseline / skipped / 2026-12-22T15:39:13Z
- Drift-Await / skipped / 2026-12-22T15:39:16Z
- Drift-Expect / skipped / 2026-12-22T15:39:19Z
- Darn-Write / stuck / 2026-12-22T16:29:54Z
