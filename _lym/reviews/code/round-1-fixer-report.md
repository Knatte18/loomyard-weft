---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "No HeldUnderPark list was added: the lift releases only a draft with no release stamp. A released task keeps its stamp when set back to draft (internal/boardengine/queue.go stampReleases only sets it). The proposed list would release a held part again after it had been released once, set back by hand and re-parked, and it needed a store write after the filing."
  - id: F4
    disposition: fixed
---

## Changes

- F1 (`c2cd899cc`, comments completed in `c6bee18da`):
  `RaddleStoreEntry` has a new `HeldForBeam` field (`held_for_beam`), which `writeRaddleStore` sets for a filing with a project and without `ReleaseParts`.
  `releaseUnparkedRaddleParts` skips such a part while the filing's project is no beam.
  The fact the fix key left unverified holds: `beam create` calls `SetOwners` with `Beam: true` (`internal/beamcli/create.go:206`), which sets `Task.Beam`, and step 4 runs it before `ReleaseParts`.
  The docs the fix key names are corrected, as are `board.go` and the `offerDrafts` comment.
- F2 (`c2cd899cc`): `releaseUnparkedRaddleParts` skips a draft that has a release stamp.
  So a write lifting a park over such a draft is also no longer refused while the raddle store is unreadable.
- F4 (`a89e1400f`): the notice's tail is reworded as the fix key gives it.
- `_lym/landing/summary.md` describes the new rules, and its "To check by hand" list no longer names the window F1 closed.

Red-checked in tier 0, with both new guards removed from `releaseUnparkedRaddleParts`:

- `TestFileRaddle/LiftingAParkReleasesTheRaddleFiledDraftsItHeld` ran and failed: `entry plan-a status = <nil>; want draft, since it was released before and set back by hand`.
- `TestFileRaddle/LiftingAParkHoldsABeamShapesPartsUntilTheProjectIsABeam` ran and failed: `entry plan-a status = <nil>; want draft, since its beam is not made yet`.

The final gate over `internal/boardengine`, `internal/loomshed` and `internal/autonomyengine` passed.

## Self-check

- fix-code-correctness, LOW, a beam-shape store written before this change has no `held_for_beam`: deferred, see below.
- fix-code-consistency, LOW, the `offerDrafts` comment still claimed every park lift releases: fixed.
- fix-code-consistency, LOW, `board.go` said "not made yet" where the code means "is no beam": fixed.
- fix-proposal, LOW, a parked part of a cancelled beam stays draft after the lift: fixed differently.
  The hold stays, since releasing the part would start it under the parent.
  The `offerDrafts` comment and the change description now say it stays draft.

## Disputed

## Deferred

- Self-check finding on beam-shape stores written before this change.
  Reason: a run filed by an earlier binary and halted before its release step has no marker, so a park lifted then releases its parts before their beam exists.
  A marker on the other shapes instead would stop the release of parts that earlier project-shape filings left draft under a park,
  and reading the shape from the stored proposal adds a compatibility path to the board.
  Closing it: the parent or operator confirms that no beam-shape raddle run is halted before its release step when this lands.
  The change description lists this under "To check by hand".

## Rulings
