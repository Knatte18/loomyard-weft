# Fixer red-check rule lets a batched commit carry the deliberate code break

`redcheck-commit-carries-break` · Note · bug, burler, stencil

## Seen

The red-check rule in `contracts/stencils/burler/burler-step-fix.md` says to break the code, run the test, restore the code before the change is committed and check with `git diff` that only intended changes remain.
It does not say that the restore and its check must finish, with their results read, before the commit call is sent.
It names no restore method either.
Two faults follow (issues #334, #335, #346):

- Calls sent in one message do not stop when an earlier one fails.
  Twice a fixer sent its restoring edits and its `git commit` together;
  a restoring edit did not match (once a trailing space the breaking edit had lost), and the commit ran with the deliberate break in it.
  A follow-up commit repaired it, and only the agent noticing the failed edit led to that.
  (tasks `arbiter-render-first`, `dobby-parked-runs`, notes `burler-code-r1.md`)
- A fixer that needed a restore point made it with a temporary commit.
  lym pushed the commit within the session, so it could not be reworded.
  The pushed branch holds "WIP red-check base" commits, with the real change under them.
  (task `farm-tier-run`, note `burler-code-r2.md`)

## Idea

- In the red-check rule, require the restore and the diff check to finish, and their results to be read, before the commit is sent in a later message.
- Name a restore method that is never pushed: restore each break with Edit, or commit the real change under its final message before breaking anything.
- Check the other stencils that ask for a hand-made break for the same gap.
- Consider a mechanical alternative: a red-check verb that applies the break, runs the one test and restores the tree itself,
  or a guard comparing the committed tree against the tree the passing gate ran on.
