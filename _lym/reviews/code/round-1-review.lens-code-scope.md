```yaml
lens: code-scope
outcome: reported
```

Task: scope trace for the code-scope lens, covering every Goal point of the decision record and each diff change.

**Decisions** (decision record alone; the Goal's Design paragraph; the record has no `Added after Discussion` entries):
- **G1:** a tile is also taken when an open, non-minimized window on that desktop and output, held in no tile, overlaps more than half of the tile's absolute geometry.
  - Built by C1.
  - C2 is the exemption C1 needs.
  - C4 updates the free-tile check the planner relies on.
- **G2:** the package doc's rule for a free tile changes with it.
  - Built by C5.
- **G3:** a retile follows the same rule.
  - Built by C3, both the home pass in `planRetile` and the seating pass in `planSeats`, which `Retile` runs through `seatUntiled`.

**Changes:**
- **C1** (`snapshot.go`: the cover rule in `freeTiles`, the `held` set and `coversMoreThanHalf`): traces to G1.
- **C2** (`freeTiles` takes a `moving` parameter; `PlanInput.Window`, passed by `flow.go` `placeLocked`):
  - The Design names no such exemption, so C2 traces to no decision directly.
  - C1 forces it. Once C1 lands, an untiled window about to be snapped would count as covering its own target tile and push itself out.
  - The placed window is one case: `arm.js` `claim` has already put it on its target desktop.
  - The seated windows and the windows a retile sends home are the other two cases.
  - Whether the exemption is drawn too wide, over windows that end up not moving, is correctness and belongs to the other lenses. It is not unrequested scope.
- **C3** (`planSeats` and `planRetile` build `moving` and call the new `freeTiles`): traces to G3.
- **C4** (`Plan` calls `freeTiles` with `moving`): forced by C1 and C2 at the placement path that G1's Seen paragraph describes.
- **C5** (`doc.go`, three new lines on the free-tile rule): traces to G2.
- **C6** (tests: the new `TestPlan` rows, the new seat and retile cases, the `recordings_test.go` row going from 4 to 5 with its comment rewritten, and `placed` hoisted to `recordedPlaced`): forced by C1 to C4. A rule change brings its tests and the expected value it changes.

No commit in the range carries a `Pattern-Departure:` trailer.

**Findings:** none. Every change traces to G1, G2 or G3, or is forced by one that does, and every Goal point has a change that builds it.

Tool calls: none. The context already held the record, the diff, the commit log and the callers.

No throwaway repositories created.
