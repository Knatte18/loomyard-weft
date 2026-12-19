loom halted blocked at Darn-Write

```
The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/gitrepo; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/gitrepo; tier1 github.com/Knatte18/loomyard/internal/gitrepo declares 200 tests, past the 199 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose.

Full log: /home/knatte/Code/loomyard-LYMHUB/lym-idle-process-memory/.lym/verify/verify-1.log

Failure lines:

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

Log tail:

--- PASS: TestUpstreamSHA (0.09s)
--- PASS: TestGitReads/Refs (0.00s)
=== CONT  TestFirstParentReads/PathCommits/AGlobIsMatchedLiterally
--- PASS: TestFirstParentReads/PathCommits/ANeverTouchedPathHasNone (0.00s)
=== CONT  TestFirstParentReads/PathCommits/ADirectoryCountsTheChangesUnderIt
--- PASS: TestGitReads/WorktreeTreeLeavesTheIndexAlone (0.02s)
=== CONT  TestGitReads/Status/EveryChange
--- PASS: TestFirstParentReads/PathCommits/AFloorLeavesOutItselfAndEveryOlderCommit (0.00s)
=== CONT  TestGitReads/Status/APathspecLimits
--- PASS: TestFirstParentReads/PathCommits/ALimitKeepsTheNewest (0.00s)
=== CONT  TestGitReads/Status/NoUntracked
--- PASS: TestFirstParentReads/PathCommits/TheRootCommitChangesEveryPathItHolds (0.00s)
--- PASS: TestFirstParentReads/PathCommits/AGlobIsMatchedLiterally (0.00s)
--- PASS: TestGitReads/Branches (0.01s)
--- PASS: TestFirstParentReads/PathCommits/ADirectoryCountsTheChangesUnderIt (0.00s)
--- PASS: TestFirstParentReads/PathCommits (0.00s)
--- PASS: TestFirstParentReads (0.08s)
--- PASS: TestGitReads/Status/EveryChange (0.00s)
--- PASS: TestGitReads/Status/APathspecLimits (0.00s)
--- PASS: TestGitReads/Status/NoUntracked (0.00s)
--- PASS: TestGitReads/Status (0.00s)
--- PASS: TestGitReads/Diffs (0.02s)
--- PASS: TestGitReads/Commits (0.02s)
--- PASS: TestGitReads (0.11s)
--- PASS: TestPush_AFailedRecordAfterALandedTransferStillSucceeds/PushBranch (0.16s)
--- PASS: TestOwnBranchPlumbing/GitDirAndWorktreeHandlesPushUnderHeldLocks (0.08s)
--- PASS: TestOwnBranchPlumbing (0.00s)
--- PASS: TestPush_AFailedRecordAfterALandedTransferStillSucceeds/DeleteRemoteBranch (0.19s)
--- PASS: TestPush_AFailedRecordAfterALandedTransferStillSucceeds (0.00s)
PASS
lym test cost: {"processes":3402,"git_calls":3397,"tmux_servers":0,"sleep_seconds":0,"kernel":{"read_bytes":72417134,"write_bytes":24036002,"read_calls":280774,"write_calls":91086,"minor_faults":834663,"major_faults":149,"voluntary_switches":21728,"involuntary_switches":855},"user_seconds":4.588241,"system_seconds":2.684828}
ok  	github.com/Knatte18/loomyard/internal/gitrepo	1.342s
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 1.2s discovered 421 passed 421 failed 0 skipped 0 wall 3.1s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T181756Z-tier1-411099.log
gate test: started 1 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so tier5, vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 8f03d951340a4f228191de86f4ac2fc155f2f95b`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T181756Z-tier1-411099.log:
  gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/gitrepo declares 200 tests, past the 199 it declares at the merge base with the parent branch, counting top-level test functions and subtest calls; way forward: make each new test a row or an assertion of an existing table-driv...
gate test: the change touches internal/gitrepo/doc.go, internal/gitrepo/gogit.go, internal/gitrepo/gogit_test.go
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
budget findings: github.com/Knatte18/loomyard/internal/gitrepo; other failures: none; tests changed: github.com/Knatte18/loomyard/internal/gitrepo; way forward: act on each named package's budget finding line: merge the parent branch first where the line says this branch lacks the landing that set its baseline, else cut its tests to fewer, broader ones, as PATTERN-test-speed asks, or, for a cost or a test count the change must raise, state why with lym gate baseline raise <package> --reason <why>
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/lym-idle-process-memory/.lym/logs/trace-20261219T181252Z-b3fbdf38cc960bc9-383967.log

history:
- Preflight / done / 2026-12-19T18:12:49Z
- Record-Write / done / 2026-12-19T18:12:50Z
- Drift-Baseline / skipped / 2026-12-19T18:12:52Z
- Drift-Await / skipped / 2026-12-19T18:12:53Z
- Drift-Expect / skipped / 2026-12-19T18:12:55Z
- Darn-Write / stuck / 2026-12-19T18:17:57Z
