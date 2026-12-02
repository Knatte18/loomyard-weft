---
round: 2
focus:
  - "Card 3's `keepParentAsks` copy step: read every caller of `RecordParentAsk` and `ParentReviewFilesOf` in `internal/shedadapters` and `internal/burlerengine`, and settle whether any existing test row that drops a done ask's live report still passes under the card's rule."
  - "Card 3's tests: settle whether any tier0 test file the card creates or widens spawns a process, against `cmd/lym/tierpurity_test.go` and `pattern/PATTERN-test-speed.md`."
  - "Card 6's `Fabric.FindLanding`: settle how many git processes one call spawns on a parent with a long first-parent history, and whether the card bounds the walk."
  - "Card 7's new `landingshed.Deps` func seams: settle whether every nil-able seam is registered where `internal/testkit/envkit` lists nil-legal seams, and which test fails if one is not."
  - "Card 7's Finalize rows against the decision record's 2026-11-26 entry and `internal/landingshed/finalize.go`: settle whether each row's order and its claimed landing path are reachable in the code."
  - "Card 7's `writeIndexRow` against a protected-branch refusal: settle which step rewrites the landing record and index row after the parent's pusher reports the refusal and before teardown's archive tag."
  - "Package doc lists (`internal/reportcli/doc.go`, `internal/shedrun/doc.go`) and `docs/overview.md`: settle whether each list the cards extend is itself a card target."
---

Round 1 found no ledger key that recurs; these entries name where fresh reading is most likely to find defects.
