---
dispositions:
  - id: F2
    disposition: fixed
---

## Changes

- F2, commit `5e017f266`: in `internal/loomcli/finalize_queue_bisect_test.go`, the culprit phase takes its expected chain base from `q.primeHead()` again, not from the first parent of the chain commit under test.
  - The fact the finding left unverified: `TestFinalizeQueue_RunsLandOverOneHub` passes at tier1 with the edit, all phases.
  - Red check: with `bisectBatch` passing `chain[0].Commit` to `failAsCulprit`, `ACulpritLeaderLandsNothingAndStopsOverTheChainBase` failed at `finalize_queue_bisect_test.go:102` on the merge record.
    The break was restored and the tree was clean afterwards.
    That break does not tell the new expected value from the old one; no break of the base that `BuildChain` itself receives was run.
  - `lym gate test --guards ./internal/loomcli` passed before the commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
