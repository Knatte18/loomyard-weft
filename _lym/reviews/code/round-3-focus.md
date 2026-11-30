---
round: 3
focus:
  - "internal/kwinplace/retile.go (planRetile, gridOrder), internal/kwinplace/planner.go (Plan) and internal/kwinplace/apply.js: after a retile, can any desktop still hold more of the hub's windows than its grid's rows times cols, or any hub window on a touched desktop sit outside a zone? Check several overfull desktops at once, no later desktop with room, and the last desktop being the overfull one."
  - "The move of windows past capacity to later desktops: which windows are chosen, and can a move take the room of a window already placed there, of a window being placed, or of a window still on its way to its home desktop? Can a window the operator moved by hand be moved against what the board entry asks?"
  - "Stability across repeated reports and retiles: once a window is moved off a full desktop, do its places entry and home agree with where it now sits, or can a later report or retile move it back or move it again?"
  - "The tests in internal/kwinplace for the over-capacity move, including those over the recorded runs under the neve-query-over-capacity and neve-apply-over-capacity recordings: do they assert that no desktop's applied zones exceed capacity and that every recorded hub window is named in some desktop's zones, with expected values independent of the code under test?"
  - "_lym/landing/summary.md and the commit messages of the review range: does the diff bear out each claim, including what is listed as not covered, the Merge danger door and blast radius now that windows can change desktop, and any doc comment that says windows past capacity get no zone?"
---
