```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal F1 carried out (move windows past a desktop's capacity to later desktops), as implemented.

1. **BLOCKING**: `spill.go` `planSpill` picks destinations by current occupancy only, and `Retile` runs it before sending windows home, so a moved window can take the place of a window homed there.
   - Capacity is 3. d1 holds three windows homed on d1 plus an unhomed U. d2 holds two windows homed on d2. W is homed on d2 and sits on d3.
   - `spill` moves U to d2. `planRetile` then counts U in `otherWindows` for d2, which leaves room 2 for three members. `trimToRoom` drops W with `reasonFull`.
   - Before the change, W went home. This breaks "Retile puts each open window of the hub back on its home desktop".

2. **BLOCKING**: `flow.go` `placeLocked` spills before `Plan`, so excess windows can take the new window's home or its first desktop with room.
   - d2 is overfull. d3 is the placed window's home and holds two windows.
   - The excess moves to d3. `Plan` then finds the home full, sets `Overflowed` and sends the new window further on, creating a desktop if d3 is last.
   - Under `next`, the same happens to the first desktop after the anchor. The board entry asks that a new window go to the first desktop from its anchor with room.

3. **MEDIUM**: in `Retile`, the pre-spill also moves windows that the retile was about to take off the overfull desktop anyway.
   - The last desktop d3 holds three windows homed on d3 and one drifted window homed on d1, which has room.
   - `planSpill` finds no later desktop, so `spill` calls `CreateDesktops`, moves the drifted window to the new desktop and builds grids there and on d3. The retile then moves it to d1.
   - The result is a needless empty desktop, and the window is listed under both `overflowed` and `retiled`.
   - With a later desktop available instead, that desktop's grid is rebuilt for a window that leaves again at once, which leaves an empty zone.

4. **LOW**: `spill` logs and swallows `errScriptLockBusy` from its applies. `RegridAfterClose` and `Place` therefore never retry the move, although `watch.go` says "A regrid that fails because a lock stayed taken is tried again a few times".
   - When only the spill's apply meets the busy lock and the rest succeeds, the desktop stays over capacity with no retry.

Tool calls: none; the context held everything this lens needed.
