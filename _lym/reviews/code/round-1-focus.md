---
round: 1
focus:
  - "Decision record, Goal and Design: does the change bring the whole cmd/lym tier1 run (the test binary plus its child processes) under the memory limit, and what measured figure for that whole run supports it? Compare the commit message's per-test figures with the reported 4168-4209 MB kills, and if the run is not under the limit, settle whether the figures the record asks to have reported are there."
  - "Which cmd/lym tests run the Go linker, directly or through a process they spawn? Check the diff's choice of what takes heavyMemoryTurn and what is bounded against all of them, including the record's unverified candidates (main_integration_test.go, tierpurity_test.go, spawnobservability_test.go, treesitterlink_integration_test.go), and whether each can run in the tier1 binary."
  - "Does heavyMemoryTurn actually separate the peaks it is meant to separate? Trace when TestCrossCompileLinux and the test-only code guard each run relative to t.Parallel and serial tests, whether their memory (including what stays held afterwards) can still overlap with each other or with another heavy test, and whether a test waiting on the lock can affect timeouts or parallel slots."
  - "testonlycode_linux_test.go: debug.SetGCPercent is process-wide while the test stays parallel. Settle what it affects in tests running alongside, how it interacts with any other GC setting in the binary or the environment, and whether the comments' claims about it are accurate."
  - "Do the comments, the new file and the commit message state what the code does, including the claims about memory figures, DWARF being the largest share of a link, and the two peaks never meeting? Check them against the repository's comment rules and check whether -ldflags=-w leaves TestCrossCompileLinux checking what it says."
---

Seed pass: no round has been judged. The diff is one commit touching three test files under `cmd/lym`.
The entries above are questions to settle, not findings.
