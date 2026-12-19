---
round: 2
focus:
  - "Card 2 (`_lym/plan/02-landingcore-finalize-steps.md`) and cards 3 to 7: how does each core `Stop` reach the ending helpers `halt`, `stuck`, `fail`, `landingHalt`, `lockEnding` and `gateEnding` in `internal/landingshed/stuck.go`? Does every changed or added signature have all its callers in that card's targets, so each card builds at its own gate, and does the card's ImpactSummary match?"
  - "Cards 8, 14, 16 and 18: which file and test package holds each new flow test, does that fit `PATTERN-test-speed`, and can the flow reach every unexported member or seam its steps need, such as `pushSleep` and `pushMaxAttempts` in package `gitrepo`?"
  - "Cards 13 and 20 to 23: for each test a card deletes, empties or narrows, read the test file whole and settle whether the named destination holds every check and row, and whether the tests that stay still have the stand-ins and seam answers they need (`newTestDeps` in `internal/landingshed/publish_test.go`, the `anchorFake` seams and `TestChangeAnchor` in `internal/fabriccli/anchor_test.go`, `TestRemover` against the choices of `remover.run` in `internal/fabriccli/remove.go`)."
  - "Cards 17 and 23: do the edits overlap the regions commit 7fb00112a changes (`push_test.go`, `push_destination_integration_test.go`, `TestOwnBranchPlumbing`, `moveTrackingRef` in `internal/gitrepo/pushdestination.go`)?"
  - "Card 12's engine builder cap: what number of fixture builders does the code hold, counted from the code itself, and does the card's cap of no higher than 65 hold against it?"
---

These are the areas where round 1's defects sit and where their fixes will add new plan text.
