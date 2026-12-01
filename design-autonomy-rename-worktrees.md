# Autonomy rename left unattended in every worktree's beam.yaml

`autonomy-rename-worktrees` · Note · bug, reconcile, config

Imported from [issue #317](https://github.com/Knatte18/loomyard/issues/317).

After `bc7ba275d` (rename `beam.autonomy` level `unattended` to `full`) landed and deployed on one machine at 09:57 local, DOBBY refused `beam.autonomy` for every run in flight, so their notices carried `autonomy: false`.

The change says reconcile rewrites the hub's `beam.yaml` once per hub, and a per-machine marker rewrites the local `beam.yaml` of every worktree but the prime.
Neither happened, and no reconcile notice reached the orch.
`autonomy: unattended` stayed in `_lym/config/beam.yaml` (the worktree layer, a symlink into each `-weft` records worktree) of the prime and of five task worktrees: farm-core-connect, landing-batch-gather-window, severe-halt-post-stall-chase, hub-wide-max-runs, stale-overview-help-leftovers.

DOBBY's refusal named `lym config beam --set autonomy=...` "in that worktree, or in the task's run_settings".
The orch fixed it by hand with `lym config beam --layer worktree --set autonomy=full` in each of those worktrees (and a `--layer local` override first).

Expected: the migration rewrites the worktree-layer `_lym/config/beam.yaml` of every task worktree, or the reconcile notice names each file with its command.
