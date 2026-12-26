---
round: 1
focus:
  - "internal/shedworktree/shedworktree.go Snapshot: settle whether 'detached and marker stands' is the right condition for the goal 'a HEAD detached at a chain commit', and what each combination of detached/marker yields, including a stale marker on a branch and a marker naming a branch other than the task branch."
  - "Trace every consumer of an empty Branch in the snapshot, including the tamper comparison (internal/sheddriver/drive.go worktreeChangedBy, WorktreeSnapshot.Equal) and a reused attempt (tackler.go settleExisting): settle whether RestoreDetached (internal/loomcli/arm.go resumeRestore) can move the worktree between the recorded snapshot and a later comparison, and what the run then reports."
  - "Follow a tackler verdict on a detached, dirty worktree from end to end (resume at Finalize and at any other row, escalate, hand-back): settle whether the change delivers a judged stop as the goal asks, and whether the tackler's prompt and stencils give it what it needs to act safely on a detached HEAD."
  - "internal/shedarbiter/edits.go readEdits and contracts/stencils/loom/loom-fragment-arbiter-fix.md: settle whether code, stencil and internal/shedarbiter/doc.go agree for a detached spawn (moved HEAD, checked-out branch, restored branch, uncommitted edit), and whether the stencil wording is consistent with its neighbouring rules about committing on the branch found."
  - "Search docs, package comments and stencils that describe the tackler's or arbiter's worktree snapshot or a branch requirement: settle whether any statement is now stale."
  - "Tests: settle whether the changed behaviour is exercised where it matters (the tackler taking a detached stop, the arbiter edits row, the renamed seam test), and whether the commit messages, including the Root-Cause trailer, match the diff."
---

Seeded from the diff over `6556d529..HEAD` (two commits, seven files).
The decision record holds only the imported goal, with no decisions, so scope is measured against that goal.
