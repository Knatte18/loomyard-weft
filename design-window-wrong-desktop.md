# A run window opened on desktop B4 while B3 had room

`window-wrong-desktop` · Note · bug, desktop, termwindow

## Seen

On Neve, 2026-11-30 at about 19:36, `tier-result-cache-back` started and its Open-Window row opened the run's terminal window on virtual desktop B4, although B3 had plenty of free room (operator).
The run's trace logs in its task worktree carry no line on which desktop was chosen or why.

## Idea

Find why the placement skipped B3: the desktop choice in `internal/kwinplace` (planner, spill) and `internal/termwindow`.
Fill the first desktop with room before spilling to the next, and log the placement's choice and its reason in the run's trace.
