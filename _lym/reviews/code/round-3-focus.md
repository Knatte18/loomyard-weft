---
round: 3
focus:
  - "internal/kwinplace/flow.go, Flow.Place: does f.afterPlace (desktophook.AfterPlacement, which runs desktop.window_command) still run for a window the placement put in a grid (run.placedOn non-empty)? The board entry names that command as a cause that snaps a run window into the active desktop's grid, and the parent ruled the fix in scope. Check too that a window left where it opened, and mode off, still get the command, and that req.WhenPlaced still runs."
  - "Do Place's doc comment, the package doc in internal/kwinplace/doc.go and the window_command and window_wait_ms comments in internal/desktophook/template.yaml state when the command runs under placement as the code does it?"
  - "internal/kwinplace/flow_test.go, the TestFlow_Place assertions on the after-place call and event order: do they expect no after-place call for a placed window, and does at least one row still assert the call for an unplaced window (mode off, or one that never appears)?"
---

The entries cover the one design behaviour still open.
