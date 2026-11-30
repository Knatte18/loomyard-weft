# Run windows land on the orch desktop or spill past the run desktop

`run-windows-wrong-desktop` · Note · bug, desktop, termwindow

## Seen (operator, 2026-11-30)

Runs started from the loomyard orch, whose window is on desktop B2, should open on B3.
Some open on B2, and some on B4.

## Causes found in code

- A placement that gives up leaves the window where KWin opened it, the active desktop, with no retry:
  the window does not show within 10 s (`internal/kwinplace/flow.go:78, 250-253`), the placement lock is not free within 120 s (`flow.go:81, 273-291`, likely when many windows open at once),
  or every desktop counts as full (`planner.go:654-656`).
- The parent wait falls back to the current desktop as anchor: after 180 s, or 10 s when the parent has no places entry (`flow.go:224-228, 310, 318-321`; `parentwait.go:34-53`).
- A desktop counts as full at `Rows*Cols` windows, and the count takes every normal window on it, browsers, VS Code and other hubs included (`planner.go:610-619, 636-639`).
  At 1920x1080 the grid is 1x3 (`planner.go:471-473, 488-493`), so B3 fills fast and runs spill to B4.
- A stale `Home` or `LastDesktop` in `places.json` overrides the orch's current desktop (`planner.go:512-517, 621-623`).
- `desktop.window_command`, run after placement, can snap the window into the active desktop's grid (`internal/reedcli/placewindowchild.go:92-94`).

## Idea

- A run window always goes to its beam's run desktop; a failed placement retries instead of staying on the active desktop.
- Count only lym's own windows toward a desktop's capacity, so B3 does not overflow on foreign windows.
