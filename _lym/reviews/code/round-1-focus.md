---
round: 1
focus:
  - "internal/verifytree/verify_crash_integration_test.go: the rows now share one scratch repo and verify directory. Does each row's assertion still depend only on that row's run (log path and numbering, log contents, markers, record, dirty check), and can any row pass or fail because of what an earlier row left?"
  - "internal/verifytree/verify_crash_integration_test.go: the decision record's Scope says a failed step ends its flow. Check how this table's loop behaves on a failed row against that rule and against the pause-hold table in verify_integration_test.go."
  - "internal/verifytree/verify_integration_test.go: the pause-hold rows share one worktree. Can a row leave a Verify goroutine, shell command, stray file, git index state or HEAD-tree-dependent state that changes what a later row checks, including when a row fails?"
  - "internal/verifytree/verify_integration_test.go: compare the old TestVerify_DropsStrandName and pause-hold rows with TestVerify_CommandEnvAndPauseHold. Are all rules still checked, and does setting the two environment variables for the whole table change what any pause row tests?"
  - "Scope: are there other tests or subtests anywhere in internal/verifytree that still build a repository or worktree each and could be folded as the decision record asks?"
  - "Are there remaining references elsewhere in the repository to the names TestVerify_PauseHold or TestVerify_DropsStrandName, or comments describing the old parallel, per-row-repository arrangement?"
  - "Commit message and _lym/landing/summary.md: do the claims hold against the code (git calls per scratch repo, the before and after figures and their source as the Measure section specifies, the wall-time statement, rows' assertions unchanged)?"
---

Seeded from the committed diff (one commit, two test files, no production code) measured against the decision record.
The change shares fixtures between previously isolated rows, so the entries centre on state leaking between rows and on coverage kept.
