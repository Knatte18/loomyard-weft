# End the culprit-leader test before the fixer and drop its fake

`spentFixerSeats` stood in for `internal/seatengine`, a module of this repository, which `PATTERN-test-stand-ins` bars.
This test-only change in `internal/loomcli` removes the fake.

- The shared `deps` helper of the queued-Finalize tests now sets `FinalizeFixAttempts` to 0 and no fixer seats,
  so a run whose gate fails ends in the landing stop.
  The test sets the struct field directly, since `LoadConfig` refuses a value below 1.
- The culprit phase is renamed `ACulpritLeaderLandsNothingAndStopsOverTheChainBase`.
  It still checks that nothing of the batch lands, that the merge record names the chain base
  and that the failure log names the run over the first chain commit.
  It now also requires exactly two gate runs, both detached.

To check by hand:

- No test in `internal/loomcli/finalize_queue_bisect_test.go` now shows a culprit leader going on to its fixer.
  The culprit phase's assertion for it read `runs`, a field of the deleted fake.
  This loss is accepted as the price of removing the fake.

## Merge danger

**Door:** two-way
**Blast radius:** tests
