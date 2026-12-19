---
round: 2
focus:
  - "Cards 8, 13 and 14 (`lymnet/farmserve` test helpers): for every helper, const and type that a card moves, deletes or names, settle which package (`farmserve` or `farmserve_test`) and which file holds it when each later card is dispatched, whether every caller can reach it with a matching signature (including `outcomeOf`, `waitState` and `sessionDeadline`), and whether the card's targets cover every file it changes."
  - "Card 14 against `listenersocket_integration_linux_test.go`: settle whether every subtest of `TestSocketWithAFarm` and every helper has a named destination, and whether a moved row waits under a deadline long enough for what it did before."
  - "Card 11 (`weighFacts`, `weighRoot`, `scheduler.weigh`): settle whether `s.trimmed` is cleared and `s.root.freeMB()` read on the same paths as in `scheduler.go` today, and whether table rows build the fact struct for each outcome."
  - "Card 3 (`nextFreeBackup` in `capture.go`): settle whether the caller reads only what it read before and whether the numbering rule lives in one place that a test reaches."
  - "Flow cards 19 and 20 (orchengine), 24 and 25 (orchcli): read the existing tests each one folds, case by case, and settle whether every case and helper has a destination and whether a file is left empty or holding only helpers."
  - "Cut cards 1, 7, 16, 21, 26 and 34 with the overview's Aggregate goal bullet: settle whether the plan shows the per-package line and top-level test goal is reachable, and whether each card's targets cover both the package and its `_test` package where it cuts tests."
  - "Cards 1, 2, 17, 22 and 27 call `go run ./cmd/testtiming -redundancy`: settle from the shell guard's code, without running the command, whether a run session is admitted to run it."
---

Both BLOCKING findings of round 1 arose from helper moves in `lymnet/farmserve`. The orchengine and orchcli flow row lists and the guard's admission of the redundancy call were not checked in round 1.
