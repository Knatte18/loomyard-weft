loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/tools/retro; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/tools/retro; tier1 github.com/Knatte18/loomyard/tools/retro rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 17, 0.2 past the 16.8 a baseline of 14 allows. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/retro-reads-every-account/.lym/verify/verify-1.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

--- PASS: TestStencils_NameGoValues (0.11s)
--- PASS: TestStencils_NoUnboundedAskOperator (0.15s)
--- PASS: TestStencils_NoSkillLoadInstructions (0.23s)
--- PASS: TestStencils_ClaudeTermsOnlyInClaudePlaces (0.35s)
--- PASS: TestRetroScript_WritesTheFiguresOfEachRun (0.53s)
PASS
lym test cost: {"processes":17,"git_calls":15,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":1031880,"write_bytes":84451,"read_calls":5733,"write_calls":307,"minor_faults":28753,"major_faults":163,"voluntary_switches":444,"involuntary_switches":1563},"user_seconds":0.13309,"system_seconds":0.067504}
ok  	github.com/Knatte18/loomyard/tools/retro	0.575s
--- PASS: TestJobTexts_JobPhraseOnlyInItsOwner (1.63s)
--- PASS: TestClaudeTermsOnlyInClaudePlaces_SpecsAndGoLiterals (2.98s)
PASS
lym test cost: {"processes":0,"git_calls":0,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":26584287,"write_bytes":2208298,"read_calls":6187,"write_calls":1646,"minor_faults":0,"major_faults":0,"voluntary_switches":0,"involuntary_switches":0},"user_seconds":2.237373,"system_seconds":0.200537}
ok  	github.com/Knatte18/loomyard/contracts/stencils	3.197s
gate test: tier1 ran github.com/Knatte18/loomyard/tools/retro past its cost baseline, and the change touches it; running it once more alone with the test cache off
=== RUN   TestRetroScript_WritesTheFiguresOfEachRun
=== PAUSE TestRetroScript_WritesTheFiguresOfEachRun
=== CONT  TestRetroScript_WritesTheFiguresOfEachRun
--- PASS: TestRetroScript_WritesTheFiguresOfEachRun (0.47s)
PASS
lym test cost: {"processes":17,"git_calls":15,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":1031672,"write_bytes":84443,"read_calls":5715,"write_calls":306,"minor_faults":28671,"major_faults":156,"voluntary_switches":478,"involuntary_switches":1142},"user_seconds":0.126278,"system_seconds":0.060572999999999995}
ok  	github.com/Knatte18/loomyard/tools/retro	0.497s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 1.7s discovered 159 passed 159 failed 0 skipped 0 wall 10.4s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T173028Z-tier1-2973153.log
gate test: started 2 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 317a2bdcd5178fd6ee37182f4bdf650f03a64624`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261223T173028Z-tier1-2973153.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/tools/retro rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 17, 0.2 past the 16.8 a baseline of 14 allows; way forward: cut its tests to fewer, broader ones, as PA...
gate test: the change touches contracts/stencils/retro/retro-template-task.md, docs/research/README.md, docs/research/retro/retro-20261223-153109/report.md, tools/retro/figures.jq, tools/retro/retro.sh, tools/retro/retro_integration_test.go
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
budget findings: github.com/Knatte18/loomyard/tools/retro; other failures: none; tests changed: github.com/Knatte18/loomyard/tools/retro; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks the landing that set its baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/retro-reads-every-account/.lym/logs/trace-20261223T172701Z-e6a5f1f2d56c74a1-2936804.log

history:
- Preflight / done / 2026-12-23T17:26:58Z
- Record-Write / done / 2026-12-23T17:27:00Z
- Drift-Baseline / skipped / 2026-12-23T17:27:01Z
- Drift-Await / skipped / 2026-12-23T17:27:03Z
- Drift-Expect / skipped / 2026-12-23T17:27:04Z
- Darn-Write / stuck / 2026-12-23T17:30:29Z
