---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal extracts one pure function over all already-read facts. That would read the driver lock, owner and parked state of every run before judging it, so a run left out by its entry or state would no longer be left out unread, and its warnings would change. The fix extracts the pre-read part as slotPrecheckOf, a pure function of the entry, its presence and the run's state, and HubSlots reads the driver lock, owner and parked state only for a run it leaves open. The temp-dir table drops the ended, gone, pawl and cancelled rows the pure table covers and keeps the counting row and the leave-outs that need a read; a fork's finding then restored the cancelled row so HubSlots' use of the precheck stays pinned."
  - id: F2
    disposition: fixed
    reason: "The two comments and the summary line carry the reason and no count; the summary's wording was then tightened to read without self-contradiction."
---

## Changes

- `internal/battencli/dobbyreads.go`: added `slotPrecheck` and `slotPrecheckOf`; `HubSlots` calls it before it reads any lock or owner (F1).
- `internal/battencli/hubslots_test.go`: new tier0 table `TestSlotPrecheckOf_JudgesFromTheEntryAndTheState`; the temp-dir table keeps the counting row, the own-run row, the owned-elsewhere row, the done-no-lock row and one cancelled row (F1).
- `internal/battencli/hubtemplates_integration_test.go`, `internal/battencli/teardownpush_integration_test.go`: comments carry the reason and no template count (F2).
- `_lym/landing/summary.md`: the `slotPrecheckOf` bullet, the design decision, the serial-phase sentence (three templates), and the measurement table. The after rows are two tier0 and two tier1 runs of `73711cf82`, taken under a machine load of about 40, twice the before runs. The 10 s target is still unmet and the summary says so.
- Commits: `73711cf82` (F1, F2) and `7b3cf29fa` (the restored cancelled row). The summary lives under `_lym`, so it is not committed.

Red-checks:

- `TestSlotPrecheckOf_JudgesFromTheEntryAndTheState/ACancelledRunLeavesOut`: removing the cancelled clause from `slotPrecheckOf` made it fail; restored.
- `TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone/ACancelledRunWithItsPairKeptIsLeftOut`: replacing `HubSlots`' leave-out test on the precheck with `if false` made it fail; restored.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, summary line count pinned and misplaced: fixed, the sentence is removed.
- fix-consistency, LOW, serial-phase sentence reads as self-contradicting: fixed, reworded to "so the serial phase builds three templates".
- fix-proposal, MEDIUM, `HubSlots`' use of the precheck no longer pinned after the rows moved: fixed, the cancelled row is back in the temp-dir table and red-checked.
- fix-proposal, LOW, the line count pinned in the summary: duplicate of the consistency finding, fixed with it.
- fix-affected-set: no findings; it left the serial tests without `t.Setenv` or `t.Chdir` unchecked for the three-template count.

## Disputed

None.

## Deferred

None. The tier1 figures needed two granted tier1 calls; both ran and passed, and the decision record's grant was not read, so whether they fall inside it is unverified.

## Rulings

None.
