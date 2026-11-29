---
round: 1
focus:
  - "Root cause against the board entry: the entry reports a child still running minutes later with `settledBy: 0` and asks why it does not settle under `next`. Does the code bear out that the wait on an unrecorded parent is that cause, including the entry's other candidate (the window query never matching the Konsole pid), and does the `Root-Cause:` trailer name the defect the diff removes?"
  - "Bound and logged reason: trace every path on which `Flow.Place` leaves a window unplaced or gives up a wait (window wait, parent wait, lock budget, script lock, context end) through to the `place-window` caller. Does each end within a limit and put its reason in the child's trace, as the entry asks?"
  - "`placeWindow` and `placeLocked` after the change: check how `parentDeadline` behaves when the wait gives up, when the context ends, when `needsAnchor` first turns true under the lock, and when `awaitParent` returns nil but the anchor is still unknown. Can any of these loop again, skip a wait that is owed, or log a misleading waiting or give-up line?"
  - "The absent bound in `awaitParent`: it is counted from the call and keyed on `found` at the current read. What happens when the parent entry appears late, disappears after appearing, or the places file is unreadable or undecodable, and is the returned reason true in each case? Can a parent that will be recorded take longer than ten seconds to record, so the child is placed from the wrong desktop?"
  - "Tests: does what the removed `NoParentEntryFallsBackToTheCurrentDesktop` asserted still hold in the replacing tests, does each new test check what its name says, and does `TestFlow_PlaceLogsWhyItGaveUpOnTheParent` duplicate coverage or assert more log prose than the behaviour needs?"
  - "Claims in `_lym/landing/summary.md`, the commit messages and the `doc.go` text: check each against the code, including the trace timings (the entry says the trace held only the spawn line), the statement that no placement ever records a hand-opened prime window, the claim that every wait of the child has its own limit, and the merge-base test claim. Check the `## Merge danger` door and blast radius, and whether any repository doc outside the package describes the parent wait and needs the change."
---

Seed focus for round 1, drawn from the board entry under `## Goal` and the diff over the review range.
The entries are questions to settle, not findings.
