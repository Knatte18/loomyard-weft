# A window placed inside an area does not move

`area-window-placement-off` · Task · bug, termwindow · running · Code-Burler-Review

## Seen (2026-12-05, board tidy after area-host-exits landed as 9f6480156)

`area-host-exits` places windows with the built-in `window_placement`, which is `off`,
so `lym area place-window` records the window without moving it,
while the `closed-area` decision record's D13 says the placement child places the window.
The checks that need a live Konsole and KDE session are not automated.

## Idea

Turn placement on for a window placed through the area, or state in D13's place that it stays off, and say how the live check is run.