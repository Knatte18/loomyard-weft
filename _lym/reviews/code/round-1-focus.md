---
round: 1
focus:
  - "internal/fabricengine/broadlocks_test.go, merge.go, pushanchored.go, internal/gitrepo/remoterefslock.go: does each lock test park its verb on the lock the hook signals, after the verb's pre-lock phase, and does the competing state written during the wait decide the verb's outcome, as the acceptance criterion asks?"
  - "internal/gitrepo/remoterefslock.go and export_test.go: HoldRemoteRefs fires the wait hook, and so does the lock holder in the test itself. Can the hook fire for the test's own hold, or for another parallel test's repository, and release or unblock the wrong waiter? Is the global hook install race-free and left installed across tests?"
  - "The unsupplied-seam test: the decision record lists it among D7's deliverables. Does the diff add or keep one (TestRunRecordVerbs_RefuseAnUnsuppliedSeam in codetipsettle_integration_test.go is untouched), and does it pin that a verb refuses before acting and names the seam?"
  - "Deleted narrow tests against D7: does each deleted test's behavior survive in a broad flow test (add rollback, hooksPath via GIT_CONFIG_GLOBAL without t.Parallel, remove archive tag and teardown child, checkout, detach, prune, cleanup)? Was any assertion that existed at the review base dropped without an equivalent, and is any critical data-loss guard (prune dirty, archive tag) now uncovered?"
  - "builderbudget_test.go: is builderCallCap set to the measured total after the cut and not looser, and does the broad rig stay inside it?"
  - "Test economy in broadflows_test.go and broadrig_test.go: tautological expectations computed through the code under test, helpers duplicating existing export_test.go helpers, and tests that could merge."
  - "cmd/lym/testonlycode_linux_test.go: is the new allowed entry for SetRemoteRefsWaitHook justified, and does the repository's gitrepo boundary test or other guard need an update for the new production symbol?"
  - "Commit messages and comments: claims in the three commit messages against the diff, and names of tooling in any new comment or doc."
---

Seed focus from the decision record's D7 and acceptance criteria and a read of the production diff and the lock tests.
