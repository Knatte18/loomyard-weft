# Measure the lym process load once reed status bars are pushed

`reed-bar-load-after` · Note · research

`reed-status-bar-cost` landed in 59ce71b62. Once its `lym` is installed on Neve, measure the load again with the same number of runs in flight as before (about eight on Neve).

Before figures, taken on Neve on 2026-12-07 with the old binary, 20 calls each, wall and CPU (user+sys) per call:

- `lym fabric sync-status`: 27 ms wall, 36 ms CPU
- `lym slack bar --dir <prime>`: 47 ms wall, 46 ms CPU; with an empty dir 21 ms wall, 26 ms CPU
- `lym beam autonomy-bar --dir <prime>`: 47 ms wall, 60 ms CPU; with an empty dir 40 ms wall, 49 ms CPU
- `lym claude statusline default`: 44 ms wall, 58 ms CPU

The old bar ran the first three as `#()` jobs per attached client at every 5 s redraw.
The landing removed those three verbs: the watchdog's bar push goroutine now sets the fields as tmux options.

## Since (board tidy, 2026-12-07)

`claude-statusline-cost` landed in 31ac2c92c: a launch's Claude status line command now prints a cached line from `statusline/<launch>` in the machine-wide Claude account directory,
and `exec`s `lym claude statusline` only once that line falls due, half the account sample spacing after it was written.
Install a `lym` holding both landings before the after figures, so they show both changes.

After: count the lym processes reed starts per minute (expect none from the bar) and the watchdog's CPU time,
count the `lym claude statusline` calls per session per minute,
and note any lym processes still started per refresh.
