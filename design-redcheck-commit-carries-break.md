# Fixer red-check rule lets a batched commit carry the deliberate code break

`redcheck-commit-carries-break` · Note · bug, burler, stencil

Imported from [issue #334](https://github.com/Knatte18/loomyard/issues/334).

## What happened

A code-review fixer sent the edits restoring its red-check breaks and its `git commit` in one message.
One restoring edit failed on a non-matching string, the commit ran anyway, and it carried the removed covered line.
A follow-up commit restored it.

The note says:

> I sent the edits restoring the red-check breaks and the `git commit` in one message.
> One restoring edit failed on a non-matching string, and the commit ran anyway with the covered line removed.
> A follow-up commit restored it.
> The restore needs its own turn, with a diff check and a test run before the commit.

## Why it is abnormal

A deliberate break of product code reached a commit, and only the agent noticing the failed edit led to the repair.

The red-check rule in `contracts/stencils/burler/burler-step-fix.md` says to restore the code before the change is committed and to check with `git diff` that only the intended changes remain.
It does not say that the restore and its check must finish in an earlier turn than the commit.
Calls sent in one message do not stop when an earlier edit fails, so an agent that batches calls can follow the order of the steps and still commit the break.

## What to do

- Say in the red-check rule that the restoring edits go in their own turn, and that the commit is sent only after their results, the diff check and a passing run of the test have been read.
- Check the other stencils that ask for a red check for the same gap.
- Consider a mechanical guard, such as comparing the committed tree against the tree the passing gate ran on.

Provenance: task `arbiter-render-first`, note `burler-code-r1.md`.
