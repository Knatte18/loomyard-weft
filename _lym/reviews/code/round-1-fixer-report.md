---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Code review, round 1: fixer report

All findings are fixed and committed.
The guard gate over the changed packages passed, and so did the pull tests of `internal/battencli` and `internal/fabricengine` in tier1.

## What changed

- **F1:** `ErrPrimeMerging` is new in `internal/battenshed/deps.go`, and the `Pull` closure in `internal/battencli/land.go` wraps `*fabricengine.ErrMergeInProgress` with it.
  `landProducer.pull` waits out that error with the prime lock free, honours a pause, and halts after `PrimeWaitBound` with a way forward.
  `TestLand_Outcomes` has two new rows, and the fixture takes a sequence of pull errors.
  `docs/overview.md` and the change description name the wait.
  - Red check: with the wait disabled in `pull`, both new rows failed, one with `Call() = "stuck"; want "done"` and one with a single pull and no sleeps.
- **F2, F3:** `readWarpAhead` reads the reflog and the upstream under the remote-refs lock in a new `readTrackingValues`, then reads the head again.
  No test was added: nothing reaches a point between these reads.
- **F4:** the spent-bound message of `TipLanded` says that a commit no landing made is pushed or reconciled in the prime by hand.
  The fact the finding left unverified: `pattern/PATTERN-refusal-way-forward.md` binds `internal/weaver*`, `internal/shed*` and `internal/loom*`, so not `internal/battenshed`; the guard tests passed.
- **F5:** the row `TipNotYetRecordedReadsLevel`, the ledger set-up and its imports are gone, and the rows are renamed.
  The commit carries a `Loosened-Check` line for the removed row.
- **F6:** the pull help text and `docs/overview.md` name the rewound case.

From the self-check:

- The merge wait's bound now starts at the first merge met, so time spent on the prime lock no longer counts against it.
- `TestLandDeps_PullWithAnOwedLandingPush` is renamed to `TestLandDeps_PullOfAPrimeHoldingALanding`, and has a row `MergeStandingInThePrime` that covers the error wrap.
  - Red check: with the wrap disabled, that row failed with `errors.Is(..., ErrPrimeMerging) = false; want true`.
- Two comments on the poll interval name every wait that uses it.

## Self-check

- fix-code-correctness, MEDIUM, the merge wait's bound starts too early: fixed. Same finding as the one from fix-proposal.
- fix-code-correctness, LOW, nothing tests the error wrap: fixed.
- fix-code-consistency, LOW, stale comments on the poll interval: fixed.
- fix-code-consistency, LOW, stale test name: fixed.
- fix-proposal, LOW, the merge wait's bound counts the prime lock wait: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
