---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed `queueUpkeepOrder` and the step 1b2a rewrite are made as proposed, but the test is not a table test whose want is the literal order. A literal-list test misses a swap of the two switch cases in `runQueueUpkeep`, which runs Prune before Backstop with the list still right. `TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes` drives `runQueueUpkeep` over a tier0 temp-dir store with a dead mover's mark and fails on either swap."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (commits 2b4955efc, 8c11d7486), fixed differently in its test.
  `internal/landingshed/finalize_queue.go` gains `queueUpkeep` (`upkeepBackstop`, `upkeepPrune`), `queueUpkeepOrder`, whose doc says why the backstop comes first, and `runQueueUpkeep`, which ranges over that order with the old error wrapping and keeps the nil-queue guard.
  Step 1b2a of `landUnderLock` calls `runQueueUpkeep`, so `finalize.go` goes from 1711 to 1705 lines, under its ratchet.
  The test is `TestRunQueueUpkeep_BackstopsADeadMoversRunBeforeItPrunes` in `finalize_queue_test.go`, a tier0 test over a temp-dir `landingqueue.Store`, not the literal-order table the fix proposed; the frontmatter gives the reason.
  Red-checked twice through `lym gate test --tier 0 ./internal/landingshed -- -run ...`, both restored and checked with `git diff`:
  with the order swapped in `queueUpkeepOrder`, and with the switch's case bodies swapped, it failed with `entries after runQueueUpkeep() = []; want ["landed landed c1"]`.
  The first commit's literal-order test `TestQueueUpkeepOrder_BackstopsBeforeItPrunes` failed red too (`queueUpkeepOrder() = [1 0]; want [0 1]`), then gave way to the new one.
- **F2**: `_lym/landing/summary.md` now names three pure decisions in the intro and in `## What changes`, with a `queueUpkeepOrder` bullet.
  The phase table gains a row for the dead-leader move.
  The design decision says the prune wait becomes `queueUpkeepOrder`, pinned by the new test.
  `D4 in full` stays, since the diff now carries the prune wait.
  `lym loom validate-description` passes. It is not committed: `_lym` belongs to the loop.
- **F3** (commit 8337fcb60): the `runsHubStartStates` doc reads as proposed.
- **F4** (commit 2b4955efc, grouped with F1 through `finalize.go`): the `pushParent` doc says a missing `Deps.LandLocally` or `Deps.PushSkipped` records no landing and commits the run's records, and that the latter also writes `done`.
  Lines 1097 and 1098 are joined into one sentence, shortened from the proposed text to stay under 120 characters.

`lym gate test ./internal/landingshed` passes, and `lym loom lint-comments` passes. `go vet ./internal/loomcli` passes for F3.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM: the summary intro still says two rules. Fixed as proposed: it now says three.
- fix-code-consistency, LOW: the phase table had no row for the dead-leader move. Fixed as proposed: the row is added.
- fix-proposal, LOW: the order test missed a swap of the switch's case bodies. Fixed with own change: the test now drives `runQueueUpkeep` and was red-checked against both swaps.
- fix-proposal, LOW: the `queueUpkeepOrder` prune clause was ambiguous. Fixed as proposed: it reads "the prune drops a dead run's entry only when it holds no outcome".

## Disputed

None.

## Deferred

None.

## Rulings

None.
