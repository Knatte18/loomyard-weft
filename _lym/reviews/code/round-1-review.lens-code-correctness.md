```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff changes through concrete inputs.

**Cases run**
- `coversMoreThanHalf`, window over exactly half of a tile (`AWindowOverHalfOfTwoTilesLeavesBothFree`, frame x=50): 5000 &gt; 5000 is false, so the tile is not covered. Correct; the record asks for more than half.
- `coversMoreThanHalf`, frames that miss the tile (disjoint, edge-touching or zero-area): width or height ≤ 0, so false. Correct.
- `coversMoreThanHalf`, zero-area tile: 0 &gt; 0 is false. Correct.
- `freeTiles` with nil `taken` and nil `moving`: reading a nil map is safe in Go. Correct.
- `freeTiles`, minimized untiled window covering a tile: skipped before `open` and `covering` are filled. Correct.
- `freeTiles`, window a tile on another desktop holds, frame over this desktop's tile 0: `held` is true, so it covers nothing. Correct by the record's "held in no tile".
- `freeTiles`, window on all desktops (query.js leaves `desktops` empty; `logPlaced` reads empty as "all"), standing untiled over tile 0: `slices.Contains(nil, desktop)` is false, so it never covers. Wrong; finding 2.
- `freeTiles`, window whose `Output` is not the tiling output but whose frame spills over a tiling-output tile by more than half: counted, because only geometry is checked. Edge case; finding 4.
- `freeTiles`, window in `moving` that a tile of this desktop already holds: the tile still reads as taken through `tile.Windows`. The behaviour is unchanged by the diff, but the new doc line claims otherwise; finding 3.
- `Plan` called from `arm.go` before launch with `Window` empty: `moving[""]` is set, and no window has an empty id. Harmless and correct.
- `placeLocked`: `window.InternalID` comes from `windowIn` after the `!open` return, so it is never empty. Correct.
- `planSeats`, d1 full with untiled hub window W; d2 has one tile with untiled hub window H standing over it: W overflows to d2 and gets tile 0, because H is in `moving`. H then finds no free tile and stays, and W is snapped onto the tile H covers. Wrong; finding 1.
- `planSeats`, one desktop with one free tile; untiled hub windows H1 (stacking 1, off any tile corner) and H2 (stacking 2, over tile 0 with its frame offset from the corner): `CurrentOrder` puts both last, H1 first by stacking. H1 takes tile 0 and H2 stays over it. Wrong; finding 1.
- `planRetile`, home d2 with one tile; A (order key 1) sits untiled on d1 and B (order key 2) sits untiled on d2 over tile 0, both homed on d2: free on d2 is [0] with both excluded. A gets tile 0; B is reported `reasonFull` and stays put. A is moved and snapped onto B's tile. Wrong; finding 1.
- `planRetile` across desktops: C is homed on a full d3 and stands untiled over tile 0 of d2; a d2 member D sits off-tile. C is excluded from covering on d2, so D gets tile 0, while C stays on d2 as `reasonFull`. Wrong; finding 1.
- The retile apply and the later seating requery are unchanged by the diff. No new failure or error path was added; `freeTiles` returns no error.

**Findings**

1. MEDIUM, design — `internal/kwinplace/seat.go:229` and `internal/kwinplace/retile.go:230` (`moving` filled before seats or tiles are assigned).
   - `planSeats` and `planRetile` mark every candidate window as moving before knowing which ones get a tile.
   - A candidate that gets no tile stays where it is, untiled, over the tile it covers, and that tile is still handed to another window.
   - This repeats the reported fault (a window snapped onto a tile another open, untiled window covers) whenever a desktop runs out of tiles. The summary concedes it under Design decisions. The record's Design names no such exemption.
   - Evidence: `seat.go:229` and `:241`; `retile.go:230`, `:238` and `:240`–`:242`; `snapshot.go:122`.
   - Fix: drop a window from `moving` once it is known to stay. For example, assign seats or tiles to the windows that do not cover a tile first, then recompute; or recompute free tiles with every unassigned window counted as covering.

2. MEDIUM, design — `internal/kwinplace/snapshot.go:122`.
   - A window on all desktops never covers a tile: query.js reports an empty `desktops` for it, and `slices.Contains(window.Desktops, desktop)` is false.
   - The record counts a window "on that desktop", and an all-desktops window is on every desktop.
   - The doc line "while it is on desktop" (`snapshot.go:102`) is also wrong for such a window.
   - Evidence: query.js window loop (`ids` built from `w.desktops`); `flow.go:364` and `:373`, where an empty `Desktops` reads as "all".

3. LOW, design — `internal/kwinplace/snapshot.go:105`.
   - The doc says the windows in `moving` "take up none", but a moving window that a tile holds still takes that tile through `tile.Windows` (`snapshot.go:128`).
   - Only covering is exempted. Either the doc overstates it, or a held moving window still blocks its own tile.
   - Evidence: `snapshot.go:105` and `:128`.

4. LOW, design — `internal/kwinplace/snapshot.go:103` and `:122`.
   - The record's Design limits covering windows to the tiling output, but the code relies on geometry alone and never checks `window.Output`.
   - A window that KWin assigns to another output but whose frame spills over a tiling-output tile by more than half counts as covering.
   - The doc's claim that "a window on another output overlaps no tile" does not hold for such a window.
   - Evidence: `snapshot.go:103` and `:117`–`:124`; `Window.Output` at `snapshot.go:50`.

I made no tool calls and created no throwaway repository.
