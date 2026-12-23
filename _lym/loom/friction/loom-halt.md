loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/slackcli, github.com/Knatte18/loomyard/internal/slackengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/slackcli, github.com/Knatte18/loomyard/internal/slackengine; tier1 github.com/Knatte18/loomyard/internal/slackcli declares 70 tests, past the 67 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; tier1 github.com/Knatte18/loomyard/internal/slackengine declares 331 tests, past the 330 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack/.lym/verify/verify-3.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

--- PASS: TestDobbyRuns_ReadsEveryRunOfOneHubAndTheRelaysRunState/RelayRunStateReadsWhetherTheEscalatedRoundOfAnAwaitingBouncerHoldsADecision (0.00s)
=== RUN   TestDobbyRuns_ReadsEveryRunOfOneHubAndTheRelaysRunState/UnreadableChildRecipeFailsTheWholeListing
--- PASS: TestDobbyRuns_ReadsEveryRunOfOneHubAndTheRelaysRunState/UnreadableChildRecipeFailsTheWholeListing (0.00s)
--- PASS: TestDobbyRuns_ReadsEveryRunOfOneHubAndTheRelaysRunState (0.99s)
--- PASS: TestDobby_ReexecsOntoAReplacedBinary (2.66s)
PASS
lym test cost: {"processes":1279,"git_calls":1278,"tmux_servers":0,"sleep_seconds":2,"kernel":{"read_bytes":250441881,"write_bytes":218125518,"read_calls":215059,"write_calls":50325,"minor_faults":375188,"major_faults":14,"voluntary_switches":10556,"involuntary_switches":9148},"user_seconds":4.650841,"system_seconds":2.248634}
ok  	github.com/Knatte18/loomyard/internal/beamcli	7.613s
--- PASS: TestHookCommands_RunUnderTheirShell/Plugin_TimeoutKillsTheForkedChild (5.00s)
--- PASS: TestHookCommands_RunUnderTheirShell (0.02s)
PASS
lym test cost: {"processes":74,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":37927149,"write_bytes":16484090,"read_calls":23136,"write_calls":11863,"minor_faults":68458,"major_faults":117,"voluntary_switches":781,"involuntary_switches":264},"user_seconds":7.091875,"system_seconds":1.3030410000000001}
ok  	github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine	8.896s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 1.8s discovered 8564 passed 8544 failed 0 skipped 20 wall 13.3s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T193219Z-tier1-365378.log
gate test: started 14 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 96a7c48473a06b9a3688e74f7792b04af2b3ff2f`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T193219Z-tier1-365378.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/slackcli declares 70 tests, past the 67 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-drive...
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/slackengine declares 331 tests, past the 330 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-...
gate test: the change touches contracts/orchrole/orch-role.md, contracts/orchrole/role-slack.md, docs/hub-view.md, docs/overview.md, docs/slack-app.md, internal/beamcli/autonomytoggle.go, internal/beamcli/autonomytoggle_test.go, internal/beamcli/dobbydeps.go, internal/beamcli/dobbydeps_integration_t...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
budget findings: github.com/Knatte18/loomyard/internal/slackcli, github.com/Knatte18/loomyard/internal/slackengine; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/slackcli, github.com/Knatte18/loomyard/internal/slackengine; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks the landing that set its baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/away-for-auto-and-slack/.lym/logs/trace-20261223T190316Z-79ceb6f47288989b-77389.log

history:
- Preflight / done / 2026-12-23T19:03:13Z
- Record-Write / done / 2026-12-23T19:03:15Z
- Drift-Baseline / skipped / 2026-12-23T19:03:17Z
- Drift-Await / skipped / 2026-12-23T19:03:18Z
- Drift-Expect / skipped / 2026-12-23T19:03:19Z
- Darn-Write / stuck / 2026-12-23T19:32:20Z
