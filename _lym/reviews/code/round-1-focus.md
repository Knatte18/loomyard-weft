---
round: 1
focus:
  - "Commit guard placement: the record asks that a task-branch commit adding a path under a root `_lym` or `.lym` be refused before it lands, extending the existing commit-guard tests. `internal/landingshed/straylymdirs.go` checks at Finalize. Is that the guard the record means, does every route that lands a task branch pass it (including a batched or queue-leader landing of another task's head), and were the right existing tests extended with no new test file?"
  - "`strayLymStop` path selection: settle what it halts on against the record's `adds a path`. Cover modified and deleted paths, the `os.Lstat` test of the worktree instead of the task head tree, case folding, the branch-point base after parent merges, a path the parent already tracks at its root, and the unwired-seam early return (are the seams wired in production?)."
  - "Halt way forward: can an operator or agent follow the `git rm`, commit and `lym loom resume` text as written, including for untracked or ignored copies left in the worktree, quoted paths, and the queue state the halt leaves behind?"
  - "Shell-guard pattern `strayLymDirsPattern` in `internal/shellguard/straylymdirs.go`: check ordinary write, create and move spellings against what the record asks and what the comment says is let through (quoted destination with spaces, a redirect or destination followed by comments or further redirects, `git mv`, `cp -t`, move or copy out of the directory, false denials of removes and reads). Do the tests run the pattern for each claimed form?"
  - "Coverage of the stray root: `withStrayLymDirs` sets it in `NewRunner` alone. Does every agent session in an anchored hub get the row, the orch, brokered and standalone shapes included, and do both engines' settings, notices and manifests carry it? Is a session whose working tree differs from the runner's told `worktreeRoot` guarded at its own root?"
---

Seed for round 1, taken from the decision record and a read of the non-test diff.
These are places to look, not findings.
