# A run desktop retiles itself as windows open and close

`run-desktop-auto-retile` · Note · enhancement, desktop, termwindow

## Seen (operator, 2026-11-30)

The run desktop (B3) should adjust its tiling itself to the number of windows on it.

In code, a new window re-grids only its target desktop inside its own placement (`internal/kwinplace/flow.go:342-349`).
When a window closes nothing re-grids; `lym reed retile` (`internal/reedcli/retile.go:39-71`) runs only by hand and never spills a window to another desktop.
The grid size comes from the screen alone (at most 2x5, `planner.go:471-473, 488-493`), not from the number of windows.

## Idea

- Retile a run desktop whenever a lym window opens or closes on it, with the grid chosen from the window count.
