# Burler fixer gates only changed packages and misses repository-wide guards

`fixer-gate-repo-guards` · Note · bug, burler, gate, stencil

Imported from [issue #447](https://github.com/Knatte18/loomyard/issues/447).

## What happened

A burler code fixer (round 1) gated only the packages it changed.
The gate runs passed while the tree broke a repository-wide guard that lives in another package.
The friction note:

> The gate runs over the changed packages passed while the tree broke the file-length guard, which lives in `cmd/lym`.
> Only a self-check fork caught it.
> A fixer that gates the changed packages alone misses the repository-wide guards.

## Why it is abnormal

A green gate is what the fixer relies on before it hands the round back.
Here only a self-check fork stood between a broken guard and the next step.

## What to do

Have the fixer's gate step include the packages that hold repository-wide guards (here `cmd/lym`) next to the changed packages, either in the fixer's instructions or by having `lym gate test` add them.

Provenance: agents-never-write-autorun-files/burler-code-r1.md
