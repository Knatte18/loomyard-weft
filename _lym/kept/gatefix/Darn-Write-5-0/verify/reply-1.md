Every failure in the report is fixed in one `fix:` commit.
`lym gate test --gate darn-write` then exited 0, the tree is clean and the comment lint is ok.

## Fixed

- `slackcli` `TestBarLine/AFailedWiringDrawsOnlyTheAwayWord`:
  the test's own machine wiring received the injected error.
  The error is now set after that call, so only the worktree wiring fails.
- `reedengine` `TestPinGeometryOptionsLocked` (the listed subtests):
  the expected calls still held the unsets of the three removed state-job options.
  The lists and counts now match the pins, still by exact equality.
- `cmd/lym` `TestCLIForm_EveryCommand`:
  `reed watchdog`'s `Long` was over the cap.
  I removed the bar-push sentence, which the `reedcli` package doc already covers.

## Left, not in the report

A targeted tier0 run of `./internal/slackcli ./internal/reedengine ./cmd/lym` failed on two guards.
The `darn-write` gate skips both by their `//lym:only` markers.
Neither comes from my edits.

- `cmd/lym` `TestTierPurity_UntaggedTestsSpawnNothing`:
  `internal/reedcli/barpush_test.go:85` has a literal `time.Sleep` of 1s or more in a tier0 file.
- `cmd/lym` `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
  `internal/fabriccli/fabric.go` has 1036 lines under a ratchet entry of 1037, so the entry needs lowering to 1036.
