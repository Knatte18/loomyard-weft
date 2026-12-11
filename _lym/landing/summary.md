# Release a raddle-filed draft in the write that lifts its park

A raddle filing releases every task it files, except a part under a park: the board refuses to release a parked task, so that part is filed draft.
Until now nothing released it after the park lifted.
It stayed draft until someone released it by hand, and the autonomy module never offered it, since it skips every draft the raddle store lists as filed.
This change makes the board write that lifts the park release such a part, so every raddle-filed task reaches the queue.

## What changes

- `boardengine`'s write critical section calls the new `releaseUnparkedRaddleParts` before the draft rule.
  It picks each task that is draft both before and after the write and has no release stamp,
  stood under a park as loaded and stands under none after the write, and that the raddle store lists as filed.
  A part of a beam-shape filing is picked only once its project is a beam;
  the store record's new `held_for_beam` field marks such a filing.
  It clears that task's status and adds it to the write's released slugs,
  so the draft rule leaves it alone and `stampReleases` stamps its release.
  The rule covers every way a park lifts: clearing an entry's own `parked` field, clearing it on a parent project,
  and removing a parked project.
- While the raddle store cannot be read, a write lifting a park over a never-released draft task is refused with the read error wrapped,
  since the store decides whether the write owes a release.
  This matches the slug rule, which refuses a new entry while that store is unreadable.
- The cross-machine board replay merges a park as a field and releases nothing.
  A part whose filing and park lift meet only in such a replay stays draft until someone releases it by hand;
  the Park section of `internal/boardengine/doc.go` now says so.
- The package docs of `boardengine` and `loomshed`, the doc comments of `FileRaddle`, the Raddle-File producer and `offerDrafts`,
  and the notice Raddle-File sends its parent now say that a part held draft under a park is released once the park lifts.

## Design decisions

- The release runs inside the board's own write, not in the autonomy module or in a dobby tick.
  So the release lands with the lift of the park, whoever lifts it, and no autonomy level or running daemon is needed for it.
  The autonomy module still offers no raddle-filed draft: the board releases those itself.
- The release requires the task to be draft before the write too.
  A write that sets a raddle-filed task back to draft while it lifts the park in the same write does not release the task.
- A draft task the raddle store does not list stays draft when its park lifts: a draft stands for a reason, and its release stays someone else's call.
- A task released before keeps its release stamp, so a filed part set back to draft stays draft when a later park lifts.
- The replay gap is accepted rather than closed: the replay runs no other park or raddle store rule either (`internal/boardengine/doc.go`, replay section).

## Tests

`TestFileRaddle` gains `LiftingAParkReleasesTheRaddleFiledDraftsItHeld`.
Under a parked grouping project it files two parts and makes a hand-made draft task, then parks one of the parts on its own.
After the project's park is lifted, it checks three entries.
The other part is released with a release stamp.
The part with its own park is still draft.
The hand-made draft is still draft.
It then sets the released part back to draft, parks it and lifts that park, and checks it stays draft.

It also gains `LiftingAParkHoldsABeamShapesPartsUntilTheProjectIsABeam`:
a lift before the project is a beam leaves the part draft, and a lift after releases it.

## To check by hand

- A raddle store that cannot be read now blocks lifting a park over any never-released draft task, not only raddle-filed ones.
- A beam-shape store record written before this change has no `held_for_beam`.
  Confirm that no beam-shape raddle run is halted before its release step when this lands,
  since lifting a park would then release its parts before their beam exists.
- A beam that is cancelled stops being a beam, so a part still parked then stays draft after the lift and is released by hand.
- A park lift and a raddle filing that meet only in a cross-machine replay leave the part draft (`internal/boardengine/replay.go` saves without `releaseUnparkedRaddleParts`).
  Confirm the Park section's line in `internal/boardengine/doc.go` that states this matches the replay's behaviour.

## Merge danger

**Door:** one-way
**Blast radius:** board
