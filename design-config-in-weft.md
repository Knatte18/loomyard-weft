# Keep each beam's config in its weft and drop the hub config layer

`config-in-weft` · Note · enhancement, config, dobby, reconcile, fabric

## Decision (operator, 2026-12-10)

Every system file specific to one branch lives in that branch's weft.
A beam's config, P0's included, lives in the beam's own weft, beside the rest of what belongs to it.
The hub layer, the per-module files in Bolt's `_lym/config/`, is removed:
P0 is the root beam, and every beam under it inherits what it sets.

- A worktree's config is the chain from its own weft up through each parent beam's weft to P0, then the machine and local layers.
  This holds for every module, not only the per-task beam keys that `0ea9c2bf6` moved onto the chain.
- Move every value the hub layer holds into P0's weft config, as `0ea9c2bf6` moved the per-task beam keys,
  with a `[reconcile notice]` line, then drop the hub files.
- Remove `beam.hub_max_runs`: P0's `max_runs` caps the runs of the whole hub, the beams under it included.
- A self-driven beam on another machine has no parent worktree on disk.
  It reads each parent's config from that parent's pushed weft branch, fetched as the machine fetches Bolt today;
  the parent's pusher pushes a config change to its weft at once.
- Keep config that is about the hub and no branch, such as the board's labels in `board.yaml`, where it is,
  and list each such module in the change description.

## Seen

The loomyard prime held `max_runs: 3` in its local layer while the hub file said 6 and the machine layer held `hub_max_runs: 6`:
setting the run cap took three layers to find.
