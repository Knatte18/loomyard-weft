# A task's window placement ignores its forked beam.yaml and logs its mode

A task worktree's window under `desktop.window_placement: next` opened on the active desktop and stayed there.
No script was loaded before the launch and none moved the window afterwards.
The machine's window command then arranged the window, which it does only for a window the placement did not move.

The cause was the task's own `_lym/config/beam.yaml`.
A task's records fork from its parent's, so that file held the prime's `beam.window_placement: off` as it stood when the task forked.
The prime's value was removed later, but the per-task lookup reads a task worktree's own files first.
The task therefore still resolved the mode `off`, and the window was left where it opened.
The window was recorded there, with its home desktop kept, and neither the pre-launch planner nor the placement child logged a line about it.

## What changes

- `internal/dobbyengine`: a board entry's place reads `beam.window_placement` from its `run_settings` alone, never from its worktree's own files.
  The beams, projects and prime above it decide otherwise, else the template, whose `""` hands over to the machine's `desktop.window_placement`.
  The account keys already resolve this way.
  Running task worktrees follow the new rule at their next window, with no repair.
  `lym config beam --set window_placement=…` run in a task worktree no longer counts.
  The refusal of a bad value now names the task's or project's `run_settings`, or `lym config beam` in a beam or the prime.
- `internal/kwinplace` and `internal/reedcli`: every plan is logged with its mode and the key and place that set it,
  such as `beam.window_placement of <task>` or `desktop.window_placement of the machine`.
  A window under the `off` mode now logs that it stays where it opened, both before its launch and once it shows.
  These lines go to the trace logs of the window's worktree, beside the plans of the other modes.

## Design decisions

- `off` is the only path that moves no window and returns no error, so the archived trace of that window settles the cause.
  It holds no plan line and no warning, only the window command's lines.
- The free-tile rule is unchanged.
  The home desktop's lower tiles read as free because their windows had been arranged by the window command, never tiled by KWin, under the same `off` mode.
  A window the placement tiles is held by its tile, so a second window of a worktree goes into a free tile of its home desktop.
- The other per-task keys keep reading a task's own files.
  Only the window's desktop is a display preference that the operator expects to follow the prime at once.

## Tests

`TestLookupTaskSettings` gains two rows for a board entry whose worktree file sets `off`.
In one the prime's `next` decides; in the other the entry's `run_settings` decide.
Both fail on the previous lookup, which answered the forked `off`.

## To check by hand

- On a KDE Plasma desktop with `desktop.window_placement: next`, open a second window of a task worktree whose `beam.yaml` holds `window_placement: off`.
  It should open on the task's home desktop, and the worktree's trace should log a plan that names `desktop.window_placement of the machine`.

## Merge danger

**Door:** two-way
**Blast radius:** termwindow
