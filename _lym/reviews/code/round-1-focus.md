---
round: 1
focus:
  - "Scope against the board entry's `## Idea`: for each thing it asks (a reproduction from a recorded KWin snapshot, no desktop holding more lym windows than its grid tiles, every lym window on a desktop in a zone, a new window on the first desktop from its anchor with room, changes to the planner and `apply.js`), does the diff or the existing code deliver it? Does `_lym/landing/summary.md` account for each one the diff leaves untouched?"
  - "Root cause: do the `Root-Cause:` trailer and the account in `_lym/landing/summary.md` explain every observation under `## Seen`, including three windows tiled 1x3 with two loose beside them and a sixth home on B3? Check the claims on capacity, parent-wait behaviour, fixed captions and hand-moved windows against the code and whatever evidence the diff carries."
  - "Title identity: does the `ParentTitle` that `placementRequest` builds with `boardengine.ConsoleWindowTitle` equal the title the parent's window is launched with, for the prime and for a nested parent? Can the substring match in `onlyWindowTitled` select a window that is not the parent's, such as one of another hub or one whose title extends the parent's?"
  - "Anchor paths: how does `StandInAnchor`'s no-entry branch behave when the titled window is on every desktop or on none, or shares the placed window's snapshot? Do `Flow.placeLocked`, its parent wait and every other consumer of `Request` and the anchor stay consistent with the new input, and do `doc.go` and the doc comments state that behaviour accurately?"
  - "Tests: does each new or changed row in `TestStandInAnchor`, `TestFlow_Place` and `TestPlacementRequest` fail without the behaviour its name states? Is any added behaviour uncovered, and is any expected value derived the way the code derives it?"
  - "Change description: does the diff bear out each claim in `_lym/landing/summary.md`, and do its `two-way` door and blast radius match what the changed packages can break?"
---

Seed pass for round 1.
The board entry lists causes as not established, so the review should test the diff's chosen cause against the entry's observations and requested outcomes.
