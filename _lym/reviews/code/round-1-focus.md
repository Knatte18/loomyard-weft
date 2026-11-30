---
round: 1
focus:
  - "internal/reedengine/downforcekill_integration_test.go against the removed DownForceKillsSighupImmunePaneChildren step in internal/reedcli/smoke_teardown_test.go: compare assertion by assertion, including the pre-down check on the late child's file, and settle whether every removed check is still held no looser, with the Loosened-Check trailer rule in mind."
  - "The new force-kill test's payload script: settle whether the test fails if Down's force-kill or its reap of the remaining session members is broken. Trace when SIGHUP reaches each process, when the trap handler runs relative to both snapshots, whether the late child can be forked late enough or early enough to escape what the test claims to pin, and whether proc.IsAlive answers the same question the removed processGone helper did."
  - "The new test's setup (newColdScratchEngine, AddStrand, calling paneProcessTreePIDsLocked outside the engine lock, unquoted temp paths in the shell command): settle whether it isolates and cleans up its tmux server and leftover processes on failure, and whether its file name, build tag and tier gate follow PATTERN.md's test rules."
  - "reedengine's reapTimeout field: search every Engine construction path, including struct literals in tests, for one that leaves it zero, and every teardown wait for one that still reads a constant or that the change description's list gets wrong. Check the reapExitTimeout and reapTimeout doc comments against what the code does."
  - "TestSmokeTeardown and TestSmokeStatusStrandAcrossDriverSeeds now that their steps run in parallel: settle whether any step still shares state (hub, tmux server or socket, environment, working directory, the built lym binary, package globals, helpers capturing the outer t), and whether cleanup order per hub is still right."
  - "Comments, file headers and repository docs that describe the old shape (shared hub, serial steps, where the force-kill is covered, including tools/sandbox/SANDBOX-REED-SUITE.md and the helpers in internal/reedcli/smoke_test.go): settle whether any is now stale or any helper is left without callers."
  - "The board entry under Goal asks to replace sleeps and polling waits in the two slow tests with event waits, or split them into parallel rows: settle whether the diff covers that for both tests."
  - "_lym/landing/summary.md: check each claim against the diff and commit messages, including the measured figure, any claim of improvement without before and after figures, and the Merge danger door and blast radius."
---

No round has been judged yet.
These entries come from reading the decision record, the change description, the commit messages and the diff of the review range.
