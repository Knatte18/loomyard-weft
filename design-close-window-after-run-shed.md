# Close a run window right after Run-Shed, reflect friction after

`close-window-after-run-shed` · Note · enhancement, batten, loom

## Seen

With `beam.max_runs` 3 and the window tiling set to 3, four task windows can stand at once.
A landing run keeps its window open for a while, and the next run's window opens beside it.

The window lives until batten's `Worktree-Teardown` kills the pair's session.
Before that, the run walks loom's `Finalize`, which merges the task branch into its parent,
then loom's `Friction-Reflect`, an agent session,
then batten's `Land`: pull into the prime, deploy, board prune and the ready notice.
The slot frees before the window closes, so the next run starts while the old window still stands.

## Idea

- Batten gains a `Close-Window` row and a `Close-IDE` row, the counterparts of `Open-Window` and `Open-IDE`,
  each gated on the same setting as its opener.
  They run right after `Run-Shed`, before anything else.
- `Friction-Reflect` leaves the loom recipes and runs after the windows close, as a batten row:
  order `Run-Shed`, `Close-Window`, `Close-IDE`, `Friction-Reflect`, `Land`, `Worktree-Teardown`.
  It runs without a window; its work still shows in the run's records.
- A run's slot frees only once its window is closed, so the tiling never holds more windows than `beam.max_runs`.

## Open points

- Row names are durable on-disk identities: moving `Friction-Reflect` and adding rows must keep resume working
  for a run in flight at either recipe's old shape.
- Check where the dobby frees the slot today against where the window closes,
  and make the two agree.
