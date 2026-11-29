# A placement child under next never settles its window, which stays where KWin opened it

`place-window-child-never-settles` · Task · bug, termwindow, desktop · running · Code-Burler-Review

## Seen (2026-11-29, Neve, Plasma 6.6.6 Wayland)

The orch set `beam.window_placement=next` on the prime at about 11:13; each task worktree's `lym config beam --print` shows `next`.
The next run window, task `recovered-digest-keeps-renames`, opened at 11:16:32 on the orch's own desktop, not on the desktops after it.
Its trace (`.lym/logs/trace-20261129T101632Z-edde73ed63ec940c-3969447.log` in the prime) logs only `kwinplace: spawned the placement child`.
The child, `lym reed place-window --worktree recovered-digest-keeps-renames --pid 3969466`, was still running minutes later,
and its entry in `_bolt/.lym/window-places/places.json` holds `settledBy: 0`, an empty `home` and an empty `lastDesktop`.
Windows opened under `off` earlier the same day did settle, each with a home and a desktop.

## Idea

Find why the child does not settle under `next`: whether its query never sees the window (a Konsole launcher whose pid is not the window's),
or it waits on something only `next` asks for. Give the child a bound and a logged reason when it gives up,
so a window left unplaced says why in the trace.
