loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/loomshed; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/loomshed; tier1 github.com/Knatte18/loomyard/internal/loomshed rose past its cost baseline on septim: CPU seconds 7.2, 0.1 past the 7.1 a baseline of 4.7 allows. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/halt-note-flattens-stop-report/.lym/verify/verify-1.log

Log tail:

n_Citations/NonCitationsPassUntested (0.00s)
=== CONT  TestValidateLoomDiscussion_Citations/GlyphDeclaredTwiceIsAmbiguous
--- PASS: TestValidateLoomDiscussion_Citations/GlyphDeclaredTwiceIsAmbiguous (0.00s)
=== CONT  TestValidateLoomDiscussion_Citations/MissingPathMarkedNew
--- PASS: TestValidateLoomDiscussion_Citations/MissingPathMarkedNew (0.00s)
=== CONT  TestValidateLoomDiscussion_Citations/FileWithTrailingSlashFails
--- PASS: TestValidateLoomDiscussion_Citations/FileWithTrailingSlashFails (0.00s)
--- PASS: TestRaddleFile/EachShapeFilesOnceWithItsStepsInOrder/project (0.04s)
--- PASS: TestRaddleFile/EachShapeFilesOnceWithItsStepsInOrder (0.00s)
--- PASS: TestRaddleFile (0.03s)
--- PASS: TestValidateLoomDiscussion_Citations/EmptyIndexTestsNoPath (0.03s)
--- PASS: TestVerifyGate_TerminalOnlyForARunnerCrash/a_runner_crash_line_is_terminal (0.47s)
--- PASS: TestVerifyGate_TerminalOnlyForARunnerCrash (0.00s)
--- PASS: TestRedFirstGate_HoldRunsNothingUntilACommitOrTheRecordLands (1.13s)
--- PASS: TestCleanGate/an_untracked_file_fails_naming_it (0.18s)
--- PASS: TestVerifyGate_Scenario/passes_without_running_on_a_verified_tree (0.22s)
=== RUN   TestVerifyGate_Scenario/fails_naming_the_paths_of_a_dirty_tree
--- PASS: TestCleanGate/a_modified_tracked_file_fails_naming_it (0.21s)
--- PASS: TestVerifyGate_Scenario/fails_naming_the_paths_of_a_dirty_tree (0.03s)
--- PASS: TestVerifyGate_Scenario (1.24s)
--- PASS: TestValidateLoomDiscussion_Citations/StagedRootEntryIsTracked (0.16s)
--- PASS: TestValidateLoomDiscussion_Citations (0.35s)
--- PASS: TestCleanGate/a_clean_tree_passes (0.25s)
--- PASS: TestCleanGate/an_ignored_file_passes (0.55s)
--- PASS: TestCleanGate (0.00s)
PASS
lym test cost: {"processes":823,"git_calls":823,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":254409618,"write_bytes":120356372,"read_calls":107049,"write_calls":27122,"minor_faults":400760,"major_faults":12,"voluntary_switches":28427,"involuntary_switches":18475},"user_seconds":4.8014,"system_seconds":3.078087}
ok  	github.com/Knatte18/loomyard/internal/loomshed	25.242s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 2.1s discovered 1220 passed 1220 failed 0 skipped 0 wall 63.3s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261218T195732Z-tier1-2739938.log
gate test: started 2 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base ef2ddaa2b1ebc6e8a353371eb20d84ef633935f3`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261218T195732Z-tier1-2739938.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/loomshed rose past its cost baseline on septim: CPU seconds 7.2, 0.1 past the 7.1 a baseline of 4.7 allows; way forward: cut its tests to fewer, broader ones, as PATTERN-test-speed asks, until it costs no more than its baseline...
gate test: the change touches internal/loomshed/verifygate.go, internal/loomshed/verifygate_test.go, internal/shedengine/doc.go, internal/shedengine/run.go, internal/shedengine/run_routing_test.go, internal/shedengine/shed.go, internal/shedengine/status.go
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
budget findings: github.com/Knatte18/loomyard/internal/loomshed; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/loomshed; way forward: act on each named package's budget finding line: cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost the change must raise, state why with lym gate baseline raise <package> --reason <why>
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/halt-note-flattens-stop-report/.lym/logs/trace-20261218T194838Z-64d44302f06ee38b-2598255.log

history:
- Preflight / done / 2026-12-18T19:48:27Z
- Record-Write / done / 2026-12-18T19:48:32Z
- Drift-Baseline / skipped / 2026-12-18T19:48:39Z
- Drift-Await / skipped / 2026-12-18T19:48:52Z
- Drift-Expect / skipped / 2026-12-18T19:49:01Z
- Darn-Write / stuck / 2026-12-18T19:57:33Z
