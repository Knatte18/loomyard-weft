# Approve the long round and the settings of the comment rewrite

`approve-rewrite-long` · Note · user, stencil · done

The `rewrite-trial-rest` pilot has run `long` on three blocks and asks you to approve `long` and the settings for the whole repository.

## The step

Tell the orch, or the sampler in its pane, whether you approve:

- `long` as a round of the rewrite;
- ordinary files: a `haiku[medium]` writer, then a fresh `haiku[medium]` reviewer per block, `--target 75000 --rate 3.1`;
- files over about 25.8 KB: one `sonnet[medium]` alone, without a reviewer;
- the writer prompt as it stands;
- the orch's proposal that the Sonnet worker takes `short` and `long` in one pass over a large file, tried on one file first.

## What to look at

The `long` diffs stand uncommitted in the `rewrite-trial-rest` worktree.
