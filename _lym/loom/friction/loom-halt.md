loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/reportcli; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/reportcli; tier1 github.com/Knatte18/loomyard/internal/reportcli rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 272, 59.6 past the 212.4 a baseline of 177 allows, git calls 272, 59.6 past the 212.4 a baseline.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/report-subdirectory-anchor/.lym/verify/verify-1.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

--- PASS: TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection/ReplaySetsAsideTheCommitOfARunOriginEnded (1.14s)
--- PASS: TestPushPairAnchored_LandsBothSidesAndClassifiesEachRejection (0.82s)
--- PASS: TestBoltSquash_FoldsOriginAndRealignsBothClones/OneRepository (0.90s)
--- PASS: TestBoltSquash_FoldsOriginAndRealignsBothClones (2.32s)
PASS
lym test cost: {"processes":5216,"git_calls":5216,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":139228082,"write_bytes":52135548,"read_calls":663297,"write_calls":178835,"minor_faults":1355516,"major_faults":29,"voluntary_switches":22503,"involuntary_switches":1105},"user_seconds":11.39773,"system_seconds":10.418793}
ok  	github.com/Knatte18/loomyard/internal/fabricengine	3.863s
gate test: budget notice: tier1 github.com/Knatte18/loomyard/internal/fabricengine rose past its cost baseline on septim: CPU seconds 36.5, 12.7 past the 23.8 a baseline of 15.2 allows; its re-run came in within it, so it passes
gate test: budget notice: tier1 github.com/Knatte18/loomyard/internal/reportcli rose past its cost baseline on septim: CPU seconds 2.6, 0.4 past the 2.2 a baseline of 0.8 allows; its re-run came in within it, so it passes
gate test: tier1 builds with GOFLAGS="-trimpath -p=32 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 2.0s discovered 1860 passed 1851 failed 0 skipped 9 wall 42.7s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261225T193456Z-tier1-563223.log
gate test: tier1 skipped 7 tests for a missing program or host capability (first github.com/Knatte18/loomyard/internal/gatecli TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap: tierrun_memorycap_linux_test.go:242: this host has no systemd user manager that caps a scope's memory) on the farm machine septim, so those tests did not run; way forward: give the farm the program or capability the reason names, then re-run the same command
gate test: started 5 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 120dc8ecba38addad96cd1c18f7b45e06ffb9bf1`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261225T193456Z-tier1-563223.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/reportcli rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 272, 59.6 past the 212.4 a baseline of 177 allows, git calls 272, 59.6 past the 212.4 a baseline...
gate test: the change touches docs/research/README.md, docs/research/csharp-run-trial.md, internal/fabricengine/anchoredrecords.go, internal/fabricengine/requiredseams.go, internal/gatecli/report.go, internal/reportcli/cli.go, internal/reportcli/convergence_integration_test.go, internal/reportcli/la...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
gate test: farm skips: the farm skipped 7 tests for a missing program or host capability, and 7 of them did not run on this machine either, so this call's verdict does not cover them; way forward: take the step the lines above name
budget findings: github.com/Knatte18/loomyard/internal/reportcli; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/reportcli; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks a landing that lowered a cost baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/report-subdirectory-anchor/.lym/logs/trace-20261225T192918Z-0c2891329dd4bc9a-519965.log

history:
- Preflight / done / 2026-12-25T19:29:13Z
- Record-Write / done / 2026-12-25T19:29:16Z
- Drift-Baseline / skipped / 2026-12-25T19:29:18Z
- Drift-Await / skipped / 2026-12-25T19:29:20Z
- Drift-Expect / skipped / 2026-12-25T19:29:22Z
- Darn-Write / stuck / 2026-12-25T19:34:57Z
