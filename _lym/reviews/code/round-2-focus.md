---
round: 2
focus:
  - "internal/gateslot/chooser_test.go TestChooseMachine, the latest-20 history row: settle whether the row fails when the cap in runHistory.latest is removed or reversed."
  - "internal/gatecli placeTier, endWait, moveLine and the runWithSlots held path: settle whether a test drives the wait loop's move end to end, covering the cancelled request, the move line, the farm going down mid-wait, and a local grant won while the farm was a candidate."
  - "internal/gateslot/priority.go queueTicket and heldTickets: settle whether a probe can flock a new ticket between its creator's create and lock, and whether the acquire still fails the call when it does."
---

The focus names where the first round found gaps; it does not limit the review of the rest of the range.
