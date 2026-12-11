# Reflect friction at hub level, after the run lands

`close-window-after-run-shed` · Task · sketch, batten, loom · starting · Worktree-Create

Decision record: [Sketch](decision-close-window-after-run-shed.md)

## Seen

With `beam.max_runs` 3 and the window tiling set to 3, four task windows can stand at once.
A landing run keeps its window open for a while, and the next run's window opens beside it.

The window lives until batten's `Worktree-Teardown` kills the pair's session.
Before that, the run walks loom's `Finalize`, which merges the task branch into its parent,
then loom's `Friction-Reflect`, an agent session,
then batten's `Land`: pull into the prime, deploy, board prune and the ready notice.

`Friction-Reflect` has nothing to do with the task's own change.
It reads the friction notes the run's agents left about lym and files lym problems through `lym selfreport create`;
it never changes the run's outcome.
It sits in the run only because the notes live in the task worktree, which teardown deletes.

## Idea

- `Friction-Reflect` leaves the loom recipes, so a run ends at `Finalize`.
- Batten's `Land` moves the run's friction notes out of the task worktree into a hub-level friction directory,
  each run's notes under its slug, before `Worktree-Teardown` deletes the worktree.
- The dobby runs the reflection at hub level over the collected notes of several runs, batched like the board tidy:
  one agent, so one friction seen in several runs is filed once.
- Once a reflection has covered notes and written its report, it deletes them, rather than archiving them as today,
  so the hub-level directory does not grow.
  Notes that reached the directory after the reflection began stay for the next one.

## Open points

- Whether batten also gains `Close-Window` and `Close-IDE` rows right after `Run-Shed`:
  with the reflection gone, the window stands only through `Land`, so their worth depends on how long `Land` takes.
- Check where the dobby frees a run's slot against where the window closes.
- Row names are durable on-disk identities, and a deploy gives every hub on the machine the new binary at once,
  whatever repository it serves.
  A run in flight in any hub, with `Friction-Reflect` as its current or next row, must still resume and end:
  for example, the loom recipes keep a `Friction-Reflect` row that only hands its run's notes on and reports done,
  until no run of the old shape can remain.
