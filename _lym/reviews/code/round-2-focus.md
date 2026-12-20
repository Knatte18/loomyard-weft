---
round: 2
focus:
  - "`internal/orchcli/start_test.go`, the `TestStart_Refusals` row for a missing shortname record, stubs `fixedOrchStrandName` and asserts the stub's own text. At the review base it removed the hub's shortname record and asserted the real refusal and `lym fabric shortname`. Does a test now reach the real `orchroute.FixedStrandName` refusal and check both `no usable shortname record` and `lym fabric shortname`, would it fail if that check broke, and is any remaining loosening covered by a `Loosened-Check:` trailer?"
  - "`_lym/landing/summary.md`, design decisions: the board entry's Idea names `orchroute.StrandOf`, while `internal/orchcli/cli.go` calls `orchroute.FixedStrandName`. Does the change description record the departure with a reason that matches the code in `internal/orchroute/walk.go`?"
  - "`_lym/landing/summary.md`, tests: the diff edits `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (tier0, `cmd/lym`). Do the description's claims about which changed tests ran or were left unrun match the latest verify?"
---
