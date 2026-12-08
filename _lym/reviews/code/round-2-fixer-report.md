---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- **F1 (fixed), commit `acc164e36`.**
  `internal/autonomyengine/release.go`:
  - `offerDrafts` now collects every planned, not-yet-offered unit, and the new pure `dueOffers` decides which are due.
    When every collected unit has waited `offerQuietWindow`, every unit is due. This is the same as the latest `Since` having stood the window.
    When any unit has waited `offerWaitCap`, each unit whose own wait reached the window is due. Otherwise none is.
  - `offerWaitCap = 3 * offerQuietWindow` is added beside the window, with its doc.
  - The `offerQuietWindow` and `offerDrafts` docs are rewritten to say this.

  Other changes in the same commit:
  - `export_test.go` exposes `OfferWaitCap`.
  - The wait sentences in `doc.go`, the `Tick` doc in `mailbox.go` and `docs/overview.md` now state the together rule and the cap.
  - `_lym/landing/summary.md` gets the same change in its Quiet window bullet and Tests paragraph. `lym loom validate-description` passes. The file is not committed, since `_lym` belongs to the loop.

  `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`:
  - The first offer is now `{draft, blocked, lone}`.
  - The second offer is now `{draft, proj, slow}`. proj's wait starts a minute after draft's and slow's, so all three go out together. Without the fix, they went out as `{draft, slow}` and `{proj}`.
  - A staggered step is added: `early` and `late` are written four minutes apart and arrive as one offer.
  - A cap step is added: `keen` is rewritten every four minutes. `calm` goes out alone at `OfferWaitCap`, in an offer naming its slug.
  - The single-slug line assertion moves to that `calm` offer, and the forward indexes follow the new offer order.
- **F1 twin, from the self-check, commit `abac62126`.**
  The `pendingOffer` doc in `release.go` and the `relayRecord.Pending` field doc in `relay.go` described a wait on an offer's own entries alone.
  They now describe a pending offer and the start of its wait.

Gate: `lym gate test --tier 1 ./internal/autonomyengine` passed 28 of 28 after each commit.

Red-check of `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`, run through the gate with `-run` and restored afterwards; `git diff` was empty after each restore:
- **Together rule removed** (`dueOffers` never returned nil early): the test failed with offers `[[blocked lone] [draft] [draft slow] [proj] [early] [late] [calm]]`.
- **Cap removed** (`capped` never set): the test failed with offers `[[draft blocked lone] [draft proj slow] [early late]]`, with no `calm` offer.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, stale `pendingOffer` doc: fixed (`abac62126`).
- fix-consistency, LOW, stale `relayRecord.Pending` doc: fixed (`abac62126`).
- fix-affected-set, LOW, stale `pendingOffer` doc: a duplicate of the fix-consistency finding, fixed (`abac62126`).
- fix-proposal, LOW, a wait carried through an unplanned spell sets off the cap early: disputed, premise false.
  The ruling `arbiter-r1-a929b2` measures the cap on "an offer's own wait". By design, a draft that stops qualifying keeps its `Since` and its wait is not started again: the `offerDrafts` doc says so, and round 1's F2 test pins it. Its own wait has therefore passed the cap, and sending out every offer that has stood the window is what the ruling specifies.
  The proposed remedy would restart that wait, which contradicts the `offerDrafts` doc line "its wait is not started again".

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None reached this round. The arbiter's ruling `arbiter-r1-a929b2` was carried out as F1's fix.
