---
round: 3
focus:
  - "Card 16 (_lym/plan/16-farm-packages-move.md) and card 17: the move replaces calls to `gocmdenv.Local` (callers internal/farmlisten/language.go:128 and dependencies.go:414) with an unexported function of `farmcaller`. Settle whether every root function that loses its last production caller to the move, `internal/gocmdenv#Local` included, is deleted by some card, and whether the package comment, doc comments and tests that name each one (internal/gocmdenv/doc.go, `LocalReadOnly`, `TestPins`) are carried with it."
  - "Cards 16 and 9: test files and tests split between `farmcaller` and `farmlisten`. `provision_test.go` goes to `farmcaller` and calls `connectFarm`, which stays with `run_test.go` in `farmlisten`; `TestProvisionIsSentOnlyToAFarmOfThisProtocol`, which card 9 moves to `relay_test.go`, uses `pipedFarm`, which goes to `farmcaller` with `provision_frames_test.go`. Settle whether each moved test can reach every test helper it uses from its new package, for these two and any other helper the split separates."
---

The second entry comes from an observation the last review recorded but did not raise as a finding.
