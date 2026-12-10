---
round: 2
ledger:
    - key: prune-wait-not-extracted
      rounds:
        - 1
      status: resolved
    - key: summary-overstates-d3-d4-carried
      rounds:
        - 1
      status: resolved
    - key: runshub-start-states-doc-stale
      rounds:
        - 1
      status: resolved
    - key: pushparent-doc-dropped-no-landing
      rounds:
        - 1
      status: resolved
    - key: upkeep-test-fakes-backstop-seams
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: finalize-ratchet-not-lowered
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised four findings, and all four are resolved in round 2.

- prune-wait-not-extracted (r1 F1): the Backstop-then-Prune order is now the pure function `queueUpkeepOrder` in `internal/landingshed/finalize_queue.go`, which `runQueueUpkeep` calls.
  How it is tested opened a new key.
- summary-overstates-d3-d4-carried (r1 F2): `summary.md` now names `queueUpkeepOrder`.
  The review notes two sub-BLOCKING wording drifts, "D2 and D4 in full" and two rules versus three in `report.md`.
  They sit in untouched hunks, so it raised neither.
- runshub-start-states-doc-stale (r1 F3) and pushparent-doc-dropped-no-landing (r1 F4): resolved.

Round 2 opened two keys.

- upkeep-test-fakes-backstop-seams (r2 F5): `TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes` in `internal/landingshed/finalize_queue_test.go` hand-writes the `landingqueue.BackstopSeams` functions that `internal/loomcli/landingdeps.go` fills.
  That breaks D3 and `PATTERN-test-stand-ins`.
  The fix replaces it with a literal-order test of `queueUpkeepOrder` and updates the summary line that names the test.
- finalize-ratchet-not-lowered (r2 F6): `cmd/lym/filelength_test.go` still lists `internal/landingshed/finalize.go` at 1711, but the file now has 1705 lines.
  The entry has to equal the final line count.
