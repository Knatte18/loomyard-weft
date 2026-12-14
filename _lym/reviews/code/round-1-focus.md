---
round: 1
focus:
  - "internal/kwinplace/seat.go and retile.go, the `moving` set: the record's Design names no exemption for windows about to be moved, and the set is filled before it is known which of them get a tile. Settle whether a window that is in `moving` but stays where it is (desktop full, no seat found) can have another window snapped on top of it, and whether every member of `moving` is really about to leave the tile it covers, on its own desktop and on the others."
  - "internal/kwinplace/snapshot.go `freeTiles`: check which entries of `Snapshot.Windows` can now count as covering. Read what the KWin script and the snapshot types put there (panels, desktop or other special windows, maximized or fullscreen windows, windows on all desktops and how their `Desktops` is encoded) and settle whether each is counted or skipped as the record's Design asks."
  - "internal/kwinplace: find every other place that decides whether a tile is taken or a desktop is full, or that reads a tile's `windows` list, and settle whether each one a placement or retile relies on follows the new rule."
  - "internal/kwinplace/flow.go and planner.go: settle what `window.InternalID` holds on every path reaching `Plan`, and whether the placed window can still be counted as covering a tile on any of them."
  - "internal/kwinplace/recordings_test.go and the new cases in planner_test.go, seat_test.go and retile_test.go: the expected tile of a recorded state changed from 4 to 5. Settle against the recorded geometry that the new figure and the rewritten comments describe what the recording shows, and that each new case would fail without the behavior it names."
---

Seed focus only; no verdict on any of these is implied. The answer key is the decision record alone (no plan), so scope is measured against its Design section.
