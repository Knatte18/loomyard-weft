# Approve the short round of the comment rewrite pilot

`approve-rewrite-short-round` · Note · user, stencil · done

The `rewrite-trial-rest` pilot has run its three tries of the `short` round and starts `long` only once you approve `short`.

## The step

Tell the orch, or the sampler in its pane, whether you approve `short` with try 3 and the two changed reviewer lines.

- Try 3 is `haiku[medium]` as writer, then one fresh `haiku[medium]` reviewer per block that puts back lost facts.
- The two changed reviewer lines are not tested:
  a vague name counts only for outside programs, commands and the standard library,
  and a fact is lost also when another function states it.

The orch recommends approving it.

## What to look at

The diffs are `short-try0.diff` to `short-try3.diff` in `.scratch` of the `rewrite-trial-rest` worktree.

## After the approval

The sampler sets right the losses left in the three packages, commits them and starts the `long` pilot.
The orch files a task for a reviewer step in `lym rewrite`, which the rewrite of the whole repository needs.
