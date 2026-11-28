# A merge fixer's own pushed commits no longer halt its landing row

The Parent-Align and Finalize merge fixer halts its row when the task branch's remote-tracking ref moves during the fixer session,
since an unknown writer may have pushed commits nobody checked.
It excused a move only when the new remote tip was an ancestor of the task head read before the session.
The task branch's pusher sends every commit the fixer makes while the session still runs,
so a fixer that committed a fix, and whose fix passed the post-merge check, still ended `pushed` and stopped the run for a manual resume.

## Changes

- `internal/landingshed/fixerrun.go`: after the session, the run reads the task head and passes a moved remote tip that head holds.
  This covers both the fixer's own pushed commits and a tip that predates the session, such as an earlier pushed merge commit.
  A deleted remote ref, or a tip holding commits the task worktree lacks, still ends the run `pushed`.
  The halt reason and its way forward now name the task head after the session instead of the start head.
- `internal/landingshed/fixerrun_test.go`: a new row moves the remote tip to the fixer's own commit and expects a fixed end;
  the existing rows read the ancestry against the head after the session.
- `contracts/stencils/landing/landing-template-fixer.md`: the fixer prompt renders a shared editing passage that permits pushing one's own commits,
  beside its own rule that says never push.
  The rule now says it holds over that passage, since the task branch's pusher sends the fixer's commits.
- `internal/landingshed/doc.go` states the new rule.

## Design decisions

- The fix judges the remote tip against the task head after the session, not by holding the pusher off the task branch during the session.
  The commits the head holds are the ones in the task worktree, which the post-merge check judged, so their push is no foreign move;
  pausing the pusher would add a coordination point between two processes for the same result.
- The head is read only when the remote ref moved, so an unmoved ref costs no extra read.
- The fixer keeps the never-push rule rather than the shared passage's permission:
  the pusher already sends its commits, and a fixer push would race it under the same ref.

## Merge danger

**Door:** two-way
**Blast radius:** landing
