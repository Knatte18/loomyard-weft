# Measure both hub stores after the first daily compaction

`compaction-after-figures` · Note · research

Depends on: [`git-repo-compaction`](design-git-repo-compaction.md)

Once the change from git-repo-compaction is installed and a pair removal has run its first daily compaction, record for loomyard/.git and loomyard-weft/.git the `git count-objects -vH` figures and the number of local `refs/tags/archive/` tags.

Before figures (2026-12-08): warp 3 793 loose objects (29.09 MiB), 97 210 packed in 12 packs (115.56 MiB), 6 archive tags, 1 past 30 days. Weft 9 042 loose objects (100.29 MiB), 868 133 packed in 16 packs (309.01 MiB), 1 938 archive tags, 828 past 30 days.

The first run repacks geometrically while other pairs are live, so unreachable objects of the dropped tags go only once a run finds the hub idle.