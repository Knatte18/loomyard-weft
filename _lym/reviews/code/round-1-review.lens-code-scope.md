```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry, which is the decision record's `## Goal`. The record has no `Added after Discussion` entries.

**Decisions (goal points)**
- G1: lym never builds, splits or changes a desktop's tiling.
- G2: a window goes into a free tile of the tiling on its target desktop.
- G3: a full desktop passes the window to the next desktop and its tiling.
- G4: an unsplit root tile is a 1×1 tiling that takes one window.
- G5: lym never creates a desktop. When every desktop from the target on is full, the window goes untiled onto the last full desktop.
- G6: a closing window leaves its tile free, and no window moves to fill it.
- W1: plan the target before the launch from the places file, the parent's place and the free tiles.
- W2: a KWin script listens on `windowAdded`, matches by pid or unique title, sets `desktops` and output, and unloads itself.
- W3: the snap into a tile stays in the flow after the window shows.
- W4: a target that cannot be planned before the launch is placed after the window shows.
- W5: `apply.js` snaps into the leaves as they stand, with no `buildGrid`.
- W6: capacity is the leaf count, grid sizing stops and the minimum tile size goes.
- W7: the spill, the retile and the watch's regrid follow the same rule, and the desktop-creation code goes.
- W8: `docs/` describes the new rule.

**Changes → decision**
- C1: `apply.js` drops `buildGrid` and snaps by index. `apply.js` and `query.js` report the unsplit root as one tile. → G1, G4, W5.
- C2: `planner.go` plans the first free tile, passes full desktops and puts the window untiled onto the last one (`Placement.Tile`). `snapshot.go` gets `freeTiles` and `Snap`. → G2, G3, G5, W6.
- C3: removed `desktops.js`, `CreateDesktops`, `NewDesktop`, `wantsNewHome`, `missingDesktops` and the desktop-creation contract test. → G5, W7.
- C4: removed `spill.go`, `Capacity`, `GridFor`, `OtherBoltDirs`, `readOtherPlaces`, `otherHubBoltDirs` and `reedcli/retile_test.go`. → W6 and W7. Dropping the other-hub counting is forced by C2, since tile occupancy now counts every window.
- C5: `desktophook` retires `desktop.tiling` in `config.go`, the template and its tests. → W6, minimum tile size.
- C6: `arm.go`, `arm.js`, `Runner.Arm`/`Disarm`, `runLocked` keep, `ParseArmReport`, `ArmScript` and their tests. → W1, W2.
- C7: `child.go` `Arm`, `ArmVerbName`, `ArmedField` and `--armed`; `armwindowchild.go`; the `reedcli/cli.go` pre-run skip; arming in `reedcli/window.go` and `machinecli/start.go`; `OpenWindow`'s arm parameter and `OpenedWindow`; `Spawn`'s armed argument; `placewindowchild` armed. → W1, W2 (plumbing). The fix commits fb35e1c34, 99df6fb2c and 32e70237e are forced by C7.
- C8: `flow.go` disarms after the window shows and at the end; the `windowIn` check moves into `placeLocked`; the `WhenPlaced` signature changes. → W3, W4.
- C9: `retile.go` rewritten around free tiles of the home. The envelope key `overflowed` becomes `seated` in `reedcli/retile.go`, forced. → W7.
- C10: the watch's regrid becomes seating: `watch.go` `Seat`/`SeatAfterClose`, `seat.go` and the removed `--desktop` flag in `child.go` and `watchwindowchild.go`. → W7, but it conflicts with G6 (finding 1).
- C11: `docs/overview.md`, the `kwinplace` and `reedcli` `doc.go` files, `template.yaml` comments, command help and the file headers. → W8, forced by C1–C10.
- C12: test rewrites in `kwinplace`, `reedcli`, `machinecli` and `desktophook`. → forced by C1–C10.
- C13: commit 073403658, which rewraps comments. → forced, layout only.

**Decision → changes**
- G1: C1, C3.
- G2: C2.
- G3: C2.
- G4: C1, C2.
- G5: C2, C3.
- G6: C10, which only partly builds it (finding 1).
- W1: C6, C7.
- W2: C6, C7.
- W3: C8.
- W4: C6 (`ArmDesktop` returns "") and C8.
- W5: C1.
- W6: C2, C4, C5.
- W7: C3, C4, C9, C10.
- W8: C11.

No change lacks a decision, and every decision has a change.

**Findings**

1. MEDIUM — scope — `internal/kwinplace/watch.go` (`Seat`/`SeatAfterClose`), with `internal/kwinplace/seat.go` (`planSeats`/`seatUntiled`).
   - Summary: once a placed window closes, the watch moves the hub's untiled windows into free tiles, the freed tile included, and moves them on to later desktops. G6 says "no window moves to fill it".
   - Evidence:
     - The new `Seat` doc in diff 008, `watch.go`: "A tile a closed window left therefore stays free unless an untiled window takes it."
     - `seat.go` `planSeats`, diff 007 lines 136–182: each untiled hub window goes to the first free tile of its desktop or a later one.
     - `_lym/landing/summary.md:56-57` narrows the rule to "No tiled window moves to fill a freed tile".
   - Decision record `## Goal`, "Operator decision" bullet 6: "A window that closes leaves its tile free for the next window, and no window moves to fill it."
   - W7 only asks the watch's regrid to "follow the same rule". It does not license moving windows into a freed tile on a close.
   - Fix: on a close, the watch leaves the freed tile for the next opened window and moves no existing window. Either drop the watch's seating or have the parent rule on the reading.

Tool calls: none. No throwaway repository created.
