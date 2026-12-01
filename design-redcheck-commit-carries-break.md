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


## From issue #335

Imported from [issue #335](https://github.com/Knatte18/loomyard/issues/335).

## What happened

A Burler fixer in a code round broke production code by hand to red-check a test.
The restoring Edit did not match, because the breaking Edit had left different text from what the restore expected (a trailing space was lost).
The fixer had sent the commit in the same message as the restore, so the commit ran despite the failed Edit.
The deliberately broken file was committed, and a follow-up commit was needed to repair it.

The fixer's friction note, in substance: "Restore a red-check break in its own step and read the diff before committing."

## Why it is abnormal

A deliberately broken state reached branch history.
The red-check rule in `contracts/stencils/burler/burler-step-fix.md` says to restore before the commit and to check with `git diff` that only intended changes remain.
It does not say that the restore and that check must finish before the commit call is sent.
An agent that batches its calls into one message can send all of them at once, and then a failed restore does not stop the commit.
Nothing mechanical caught it either.

## What to do

- In the red-check rule, require the restore and the diff check to complete, and their results to be read, before the commit is sent in a later message.
- Check whether other stencils that ask for a hand-made break need the same wording.
- Consider a mechanical guard, such as a red-check verb that applies the break, runs the one test and restores the tree itself.

Provenance: task slug `dobby-parked-runs`, note `burler-code-r1.md`.


## From issue #346

Imported from [issue #346](https://github.com/Knatte18/loomyard/issues/346).

**What happened:** a code-review fixer needed a restore point for the red-check rule and made one with a temporary commit.
lym pushed that commit within the session, so it could not be reworded afterwards.
The pushed branch now holds "WIP red-check base" commits, with the real change under them.

**Why it is abnormal:** the red-check rule in `contracts/stencils/burler/burler-step-fix.md` says to break the code, run the test and restore the code, but names no way to restore.
An agent that picks a temporary commit does not expect it to be published, and lym's automatic push makes it permanent history with a misleading subject.

**What to do:** have the red-check rule name a restore method that is never pushed, such as restoring each break with Edit, or committing the real change under its final message before breaking anything.
Alternatively give lym a red-check verb that applies the break, runs the one test and restores the tree.
Related but different: the open issues on a red-check break being committed together with its restore.

Provenance: task slug `farm-tier-run`, note `burler-code-r2.md`.
