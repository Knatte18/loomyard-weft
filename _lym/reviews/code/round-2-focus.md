---
round: 2
focus:
  - "Window close: the operator decision reads \"A window that closes leaves its tile free for the next window, and no window moves to fill it\". Settle whether any path started by a close still moves a window (Flow.SeatAfterClose and Flow.Seat in internal/kwinplace, Request.WhenPlaced, the watch-window verb in internal/reedcli), whether anything left over from such a path is unreachable from a main package, whether the retile run by hand still works, and whether the package docs, docs/overview.md and _lym/landing/summary.md describe what the code does."
  - "Mode next with the anchor on the last desktop, in Plan (internal/kwinplace/planner.go): settle which desktop and tile the window gets when that desktop has free tiles and when it is full, whether it takes a home, and whether the tests in internal/kwinplace/planner_test.go and flow_test.go still reach the untiled case and check what their names say."
  - "Armed script lifetime: in Runner.Arm (internal/kwinplace/runner.go), settle whether a script whose report is not armed and whose unload fails stays recorded for a later run to unload. In armHandedWindow (internal/reedcli/armwindowchild.go), settle whether the verb's lock waits, script runs and leftover unloads, including those under context.WithoutCancel, end inside the opener's armTimeout."
  - "Retired desktop keys tiling.min_tile_height and tiling.min_tile_width: settle whether every package that lists or loads the desktop config's keys, internal/configreg among them, agrees with their retirement and its tests pass."
  - "Text consistency: settle whether the comments in internal/reedcli/window.go, internal/machinecli/doc.go and internal/desktophook/window.go match the new placement rule on when the window command runs, and whether the blast radius under ## Merge danger in _lym/landing/summary.md covers what the diff can break, the terminal openers and the desktop config load included."
---

The entries cover the areas where round 1 left questions open.
