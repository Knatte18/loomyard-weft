---
round: 2
focus:
  - "internal/loomcli/pawlwiring.go, dropForkedAccounts: configengine.Unset writes the worktree beam.yaml before fabricengine.CommitRecordsPaths commits it. Does every halt between the write, the commit and fabricengine.MarkBeam leave a state a re-run completes, with the removal committed on the beam's records branch? Does a re-run with nothing to drop, including a pair with no beam.yaml, succeed without a spurious commit or a failing git add, and does a test hold the failed-commit path?"
  - "internal/loomcli/pawlwiring.go, dropForkedAccounts, and the third Design-decisions bullet of _lym/landing/summary.md: the pair exists from Worktree-Create while the drop waits for the first mark in Beam-Up, and internal/hubgeom/buttons.go pairIsBeam takes an unmarked pair of a beam project as a beam. What happens to beam.account or beam.task_account set by the operator in that window, and do the code, its comments and the change description state it truthfully?"
  - "internal/landingshed/finalize.go, worktreeOwnBeamKeys and the comment above configChangeNotice: the notice skips beam.account and beam.task_account. Does the skip's reach, on a beam's landing and on a task's landing, match the answer key, and does the stated reason hold for each landing it covers (compare docs/reference/claude-accounts.md on a task's own worktree files)?"
---
