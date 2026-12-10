---
dispositions:
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- **F5** (commit `e6cf7dcdc`, trailer commit `33aa384e1`):
  `internal/landingshed/finalize_queue_test.go` replaces `TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes` with `TestQueueUpkeepOrder_BackstopsBeforeItPrunes`.
  The new test asserts `slices.Equal(queueUpkeepOrder(), []queueUpkeep{upkeepBackstop, upkeepPrune})`.
  The store, mark and `BackstopSeams` setup is gone.
  The `slices` and `landingqueue` imports stay.
  The file header's last line now reads that it pins the order of the queue upkeep a parent lock holder makes.
  `_lym/landing/summary.md` names the new test in its phase table and in the Design decisions line, which now says the test pins that order.
  Red-checked: with `queueUpkeepOrder` reversed, the tier0 run of the test failed with `queueUpkeepOrder() = [1 0]; want [0 1]`.
  The slice was then restored, and `git diff` showed only the intended changes.
  The removed queue-state assertion is recorded in a `Loosened-Check` trailer in an empty follow-up commit.
- **F6** (commit `3e0090656`): `cmd/lym/filelength_test.go` lowers the `internal/landingshed/finalize.go` entry from 1711 to 1705, which equals `wc -l internal/landingshed/finalize.go`.
- Tier0 of `./internal/landingshed` and `./cmd/lym` passed (1641 passed, 0 failed), `TestFileLength` included.
  `lym loom lint-comments` and `lym loom validate-description` report ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, the dispatch in `runQueueUpkeep` has no test at any tier and the summary does not list it as given up: fixed.
  The summary's "Given up, with no test over real git left" paragraph now ends with the dispatch of the upkeep order in `runQueueUpkeep`.
  `lym loom validate-description` reports ok.

## Disputed

None.

## Deferred

None.

## Rulings

None.
