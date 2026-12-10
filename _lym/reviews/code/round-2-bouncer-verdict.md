---
verdict: CONTINUE
rationale: "Round 2 carries two BLOCKING findings, F5 (design; the new tier0 test TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes hand-writes the landingqueue.BackstopSeams that internal/loomcli fills, against D3 and PATTERN-test-stand-ins) and F6 (consistency; finalize.go shrank to 1705 lines but its ratchet entry in cmd/lym/filelength_test.go still reads 1711, so TestFileLength fails), so the decision rule says CONTINUE; all four round-1 keys (F1-F4) are resolved, and no finding is relabeled."
---

The decision rule says `CONTINUE` while the latest round has any BLOCKING finding.
Round 2 has two.

- **F5** (BLOCKING, design, new key `upkeep-test-fakes-backstop-seams`):
  the test that was added to pin the Backstop-then-Prune order builds `Deps.Backstop` from hand-written `ParentHolds`, `UpstreamLacks` and `WriteLanding`.
  In production, `internal/loomcli` fills those seams.
  It cites `PATTERN-test-stand-ins`, which is a gating entry, so its BLOCKING label stays.
  The fix is to test the pure `queueUpkeepOrder` by asserting its literal result.
  That changes the test's approach, so the ledger marks it `design-wrong`.
- **F6** (BLOCKING, consistency, new key `finalize-ratchet-not-lowered`):
  the file-length ratchet entry for `internal/landingshed/finalize.go` was not lowered after the file shrank.
  The fix is mechanical: set the entry to the file's final `wc -l`.

All four round-1 keys are resolved, as the review's `prior:` block reports.
`prune-wait-not-extracted` is settled by `queueUpkeepOrder`, and only its test's method remains open, under F5.
The review has no `## Focus departures` section, so there is nothing to ratify.
I relabeled no finding.
