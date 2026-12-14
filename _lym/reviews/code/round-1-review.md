---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/seat.go#planSeats
    summary: planSeats and planRetile exempt every candidate window from covering before they know which ones get a tile, so a window left where it is can have another window snapped onto the tile it covers
    fix: "In internal/kwinplace/seat.go planSeats, wrap the seat assignment (the taken map and the desktops loop) in a loop. After each pass, delete from moving every window that got no seat, reset taken and seats, and plan again; stop when a pass leaves no window of moving unseated. moving only shrinks, so the loop ends. In internal/kwinplace/retile.go planRetile, do the same around the per-desktop loop: reset going and the reasonFull entries of unplaced, delete each member reported reasonFull from moving, and plan again until no member of moving is reasonFull. Keep the leftReason entries of unplaced from the first loop. Update the summary's design-decision bullet that accepts the gap. Add one row to TestFlow_SeatUntiled (internal/kwinplace/seat_test.go): d2 has its one tile covered by an untiled hub window that cannot be seated, and a hub window from a full d1 must not be snapped into that tile. Add a matching case to TestFlow_Retile (internal/kwinplace/retile_test.go): two windows homed on a one-tile d2, the second untiled over that tile and left reasonFull, and the first must not be snapped there."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/snapshot.go:122
    summary: A window on all desktops, which the query reports with empty desktops, never covers a tile, though the record counts any window on that desktop
    fix: "In internal/kwinplace/snapshot.go freeTiles, count a window as on desktop when len(window.Desktops) == 0 || slices.Contains(window.Desktops, desktop). Reword the doc line at snapshot.go:102 so it says a window on every desktop covers tiles on each. Add a TestPlan row in internal/kwinplace/planner_test.go: planWindow(2) with no desktops and a frame over tile 0 of d1, expecting d1 tile 1. Unverified: that KWin's scripting API gives an empty desktops list for a window on all desktops. The query.js loop copies w.desktops as-is, and flow.go logPlaced reads an empty list as all, but KWin's own source was not read."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedcli/retile.go:95
    summary: The operator help of retile still states the old free-tile rule, that a tile is free when no open, non-minimized window sits in it, though the record says a retile follows the new rule
    fix: "In internal/reedcli/retile.go, in the Long help text, add after the sentence at line 95: Nor is it free while an open window that is not minimized and that no tile holds stands over more than half of it. Keep the help's existing line width."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/kwinplace/snapshot.go:105
    summary: The freeTiles doc says the windows in moving take up no tile, but a moving window a tile holds still takes that tile through the tile's windows list; only covering is exempted
    fix: "In internal/kwinplace/snapshot.go, change the doc line at 105 to: moving names the windows the caller is about to put into a tile, which cover no tile."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/snapshot.go:122
    summary: The record limits covering windows to the desktop's output, but freeTiles checks geometry alone, so a window KWin puts on another output whose frame spills over more than half of a tiling-output tile counts as covering
    fix: "Give freeTiles a tilingOutput parameter and also require window.Output == tilingOutput before appending the frame to covering. Pass in.TilingOutput from Plan (planner.go:163) and tilingOutput from planSeats (seat.go:241) and planRetile (retile.go:238). Replace the doc line at snapshot.go:103 with one saying that only a window on the tiling output covers a tile."
---

### [MEDIUM] Windows exempted from covering may stay put and have another window snapped over them

**Location:** `internal/kwinplace/seat.go:229`, `internal/kwinplace/retile.go:230`

**Issue:** Both planners add every candidate to `moving` before assigning tiles, and `freeTiles` (`snapshot.go:122`) then ignores each candidate's frame.
A candidate that finds no free tile stays untiled where it is, yet the tile it covers has already been handed to another window.
For example, in `planRetile`, A and B are homed on a one-tile d2, and B stands untiled over that tile.
A gets tile 0, B is reported `reasonFull` and stays, and A is snapped onto B's place.
In `planSeats`, an untiled hub window over d2's only tile, which cannot be seated, has a window from a full d1 snapped onto it.
This is the defect the board entry reports, recurring whenever a desktop runs out of tiles.
The record's Design names no exemption, and the change description's design decisions accept this gap.
The exemption for the placed window in `Plan` holds, since that window is always moved.

### [MEDIUM] A window on all desktops never covers a tile

**Location:** `internal/kwinplace/snapshot.go:122`

**Issue:** `query.js` reports `desktops` from `w.desktops`, and the package reads an empty list as all desktops (`flow.go` `logPlaced`).
`slices.Contains(window.Desktops, desktop)` is false for an empty list, so such a window never covers a tile, though it stands on every desktop.
The record's Design counts any open, non-minimized window on that desktop.

### [LOW] The retile help still states the old free-tile rule

**Location:** `internal/reedcli/retile.go:95`

**Issue:** The help reads "A tile is free when no open window that is not minimized sits in it."
Its own line 105 uses "sits in no tile" to mean held by no tile, so the help leaves out covering windows.
`doc.go` was updated but this operator-facing statement of the same rule was not.

### [LOW] The freeTiles doc overstates the moving exemption

**Location:** `internal/kwinplace/snapshot.go:105`

**Issue:** The doc says moving windows "take up none", but `snapshot.go:128` still counts a tile taken when its windows list names a moving window.
Only the cover rule skips them.

### [LOW] Covering ignores the window's output

**Location:** `internal/kwinplace/snapshot.go:122`

**Issue:** The record's Design counts a window "on that desktop and output".
The code relies on absolute geometry alone and never reads `Window.Output`.
A window whose output is another screen but whose frame spills over more than half of a tiling-output tile counts as covering, and the doc line at `snapshot.go:103` claims this cannot happen.

## Focus verdicts

- `moving` set: settled as defective for seating and retile (F1); correct for `Plan`, where the placed window is always moved.
- `freeTiles` entries:
  - `query.js` reports normal windows only, so panels and the desktop window never reach the snapshot.
  - Minimized windows are skipped.
  - Maximized and fullscreen windows that no tile holds count, which the Design asks for.
  - Windows on all desktops are wrongly skipped (F2).
- Other deciders: `apply.js` makes no decision on whether a tile is free. `homeread.go` and `CurrentOrder` read a tile's windows list only for order and homing, not for whether a tile is free. Every caller of `freeTiles` passes `moving`.
- `window.InternalID`:
  - `placeLocked` reads it from `windowIn` after the `!open` return, so it is never empty.
  - `arm.go` leaves it empty before launch, and no window has an empty id.
  - The placed window never covers a tile.
- Recordings and new cases:
  - In run f62ded807de3, `a00b4684` covers 565×400 of tile 4 (573×480), and the placed `f485327c` stands over tile 5, so 5 is right and the comments match.
  - Each new row fails without its behavior: the `held` check, the `moving` exemption, the minimized skip, the desktop filter and the strict more-than-half test.

## Rejected

- No scope findings: every change traces to the Design or is forced by one that does (lens code-scope).
