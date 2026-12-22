---
round: 2
focus:
  - "`internal/gitrepo/pushdestination.go`, `moveTrackingRef`: does HEAD merge onto commit `7fb00112a` without a conflict, keeping that commit's in-process tracking-ref write, and does the function still choose the same move for each case? Check with `git merge-tree --trivial-merge 255c945f48646f30b8c6296984d00b969416bd0a HEAD 7fb00112a`."
  - "`internal/fabriccli/remove_test.go`, `TestRemover`, against `remover.run` in `internal/fabriccli/remove.go`: does a test hold that a failed origin reconcile or a failed local board read returns before the teardown?"
  - "`internal/gitrepo/flows_integration_test.go`, `TestRemoteRefsLockFlow`: do the numbers of concurrent writers and child push processes match those of the tests the flow replaced, and where one is lower, what measured cause is recorded?"
---
