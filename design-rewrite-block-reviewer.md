# Give each block of lym rewrite a fresh Haiku reviewer after its worker

`rewrite-block-reviewer` · Task · enhancement, stencil · draft

Depends on: [`rewrite-trial-rest`](design-rewrite-trial-rest.md)

The rewrite instructions of `lym rewrite` know one worker per block.
The pilot `rewrite-trial-rest` showed that a second, fresh reader per block puts back facts the worker lost,
and that this helps more than a longer prompt or a higher effort.

## What to change

- After a worker finishes a block, a fresh `haiku[medium]` reviewer reads the block's diff and files and puts back lost facts.
  It changes nothing else.
- The worker stays `haiku[medium]`.
- `lym rewrite check` runs on the block after the reviewer, so that it judges the final text.
- The coordinator text starts the reviewer and counts its tokens beside the worker's.

## Where the prompts come from

Take the worker's and the reviewer's prompts as the pilot last used them, from its committed records or its report.
The reviewer's prompt holds two rules the pilot added after its `short` round:

- A vague name counts as a loss only for outside programs, commands and the standard library.
- A fact is lost also when another function states it.

The worker's template is `contracts/stencils/rewrite/rewrite-template-worker.md`.
