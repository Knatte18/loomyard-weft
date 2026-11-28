# landingshed: stop halting when a fixer's own commits reach origin

The merge fixer run that `Parent-Align` and `Finalize` share could halt after the fixer succeeded.
The task branch's pusher sends the fixer's commits while its session is still running.
The run excused a moved remote tip only when the task head read *before* the session held it,
so the fixer's own commits read as a foreign move and the row stopped until someone resumed it.

The run now reads the task head *after* the session and passes a remote tip that this head holds.
It still ends `pushed` when the remote ref was deleted,
or when its new tip holds commits that the task head lacks.
The `pushed` halt reason and its way forward now name the head read after the session.

The fixer prompt (`landing-template-fixer.md`) also settles a contradiction.
Its "Never push" rule now says it holds over the shared editing passage rendered above it,
which permits pushing one's own worktree's commits.

Closes #297

## Design notes

- The test is whether the task head holds the remote tip, not who pushed it.
  A commit that is in the task worktree passes even if the fixer pushed it itself or someone else did.
- On a fixed end, the landing gate has passed over the head that holds those commits.
  Any other end still halts the row on its own reason.
- The pusher is not paused during fixer sessions.
- The task head is read only when the remote ref moved and still has a tip.
  A failed read there is returned as an error, and the spent turn stays recorded.

## To check

- The tests fake the remote tip, the task head and the ancestry query.
  They do not cover a live fixer session with the pusher running beside it.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
