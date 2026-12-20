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

# Fixer report, round 1

## Changes

- **F1, F2** (`64a402a6e`): `TestNoticeFlow_StateChangesHandBacksAndHolds` now holds a blocked stop on a live arbiter alone, then a live tackler alone, and sends it on an unreadable arbiter marker.
  `TestInnerRunFlow_SpawnsRunsHaltsAwaitsAndEnds` requires a stale done-seen marker to be gone after a running pass.
  Red checks, each with the test run and failing:
  - arbiter `return true` removed: failed at `live arbiter`;
  - tackler hold disabled: failed at `live tackler`;
  - a read error no longer skipping the arbiter hold: failed at `unreadable arbiter marker`;
  - done-seen removal disabled: failed with `done-seen marker of a running child: <nil>`.
- **F5** (`6e5a8b869`): removed `noticeHarness.pause`, `cancelFake.takeMarkerErr`, `tacklerErr`, `claimErr`, and `fakeOwners.setErr`, `lost`.
  `tackler`, `tacklerFound` and `arbiterErr` stay, since F1's steps set them.
- **F4** (`14f322e06`): the owned-elsewhere read moved into the wiring test, whose failed catch-up case now asserts one catch-up and no reconcile.
  `TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone` and the three `catch_up_` rows are deleted, with `Loosened-Check:` lines.
  Red checks of `TestBattenCLI_ActsOnEachMovedRule`:
  - owner leave-out disabled: failed on `OtherRuns:1`;
  - catch-up error swallowed: failed on a `nil` refusal;
  - reconcile run on a failed catch-up: failed on `reconcile 1 times`.
- **F6** (`35f9266f8`): dropped the unused string parameter of `stopStalls` and `runStalls`, and reduced `fetchEnd` to `unreachable`.
  Red check: with `fetchEnd` returning `kind == fetchLocal`, the `fetchEnd` rows of `TestBeamAndCatchUpRules` failed on `Local` and `Other`.
- **F3** (`6bffc7d6c`, `142d6b12a`): two commits with no file change record the `Loosened-Check:` lines for the dobby cut.
  The second corrects the first, after the self-check.

The farm stopped taking this hub's runs during the round, on a lym build mismatch, so the gate calls from F5 on ran with `--host local`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `TestTidyPrompt` trailer omits the claude edit directive: fixed (`142d6b12a`).
  It left unchecked whether each test of the dobby-cut message with a named holder is held as strictly.
- fix-proposal, MEDIUM, `OwnsAnything` trailer names `TestRun_CatchUp`, which does not drive it: fixed (`142d6b12a`).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
