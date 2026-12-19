---
round: 1
focus:
  - "internal/reedcli/smoke_selvage_keepalive_test.go, the survival retype loop: settle whether every way a key can be lost or delayed (a partly discarded line, a dropped quote character, a late answer leaving extra lines queued) still ends in a correct pass or an informative failure, and whether the later baseline and foreground-job steps can be disturbed by it."
  - "internal/reedcli/smoke_selvage_keepalive_test.go, jobOwnsForeground and the PID-collection loop: settle whether #{pane_current_command} equal to the first word of smokeReapLaunchCmd() guarantees the job has exec'd before the second Ctrl-C on each POSIX platform the test runs on, and whether jobPIDs holds the processes the test means to see gone."
  - "Same test, the Windows branch and its comment: settle whether the stated reason for skipping the foreground wait is accurate and whether Windows behaves as it did before the change."
  - "Commit 4c3054518 message and the new comments: settle whether each causal claim in Root-Cause (both the discarded first key and the Ctrl-C reaching a not-yet-exec'd child) is supported and agrees with what the code does, against the decision record's Goal and its added Decision."
  - "Same test's doc comments and the file header: settle whether they still describe what the subtest checks, in particular that the retype loop has not loosened the claim that Selvage survives Ctrl-C at an idle prompt."
---

The diff is one test file and one commit, so round 1 can concentrate on the two new waits and the claims made for them.
The decision record rules that the fix is test-only and that no red-first test is required.
