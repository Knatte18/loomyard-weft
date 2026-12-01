# Window placement skips a desktop that still has room in its grid

`placement-skips-free-desktop` · Note · bug, termwindow, desktop

## Seen (2026-12-01)

Under `beam.window_placement: next`, a run's new window went to desktop 4 while desktop 3 still had room in its tiling grid.
The operator found the placement unreliable enough to turn it off: the prime's `beam.window_placement` is now `off`,
so a new window opens where KWin puts it and `desktop.window_command` (the operator's own tiling script) places it, as before placement.

## Idea

Find why placement judges a desktop full that has room: the grid count against `desktop.tiling`'s minimum tile size, the windows it counts per desktop, and where it starts from the parent orch's desktop.
Add a test with a recorded desktop layout that has room, which the placement must fill before the next desktop.
