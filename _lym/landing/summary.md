# Release a raddle-filed draft in the write that lifts its park

A raddle filing releases every task it files, except a part under a park: the board refuses to release a parked task, so that part is filed draft.
Until now nothing released it after the park lifted.
It stayed draft until someone released it by hand, and the autonomy module never offered it, since it skips every draft the raddle store lists as filed.
This change makes the board write that lifts the park release such a part, so every raddle-filed task reaches the queue.

## What changes

- `boardengine`'s write critical section calls the new `releaseUnparkedRaddleParts` before the draft rule.
  It picks each task that is draft both before and after the write,
  stood under a park as loaded and stands under none after the write, and that the raddle store lists as filed.
  It clears that task's status and adds it to the write's released slugs,
  so the draft rule leaves it alone and `stampReleases` stamps its release.
  The rule covers every way a park lifts: clearing an entry's own `parked` field, clearing it on a parent project,
  and removing a parked project.
- While the raddle store cannot be read, a write that lifts a park over a draft task is refused with the read error wrapped,
  since the store decides whether the write owes a release.
  This works the same way as the slug rule, which refuses a new entry while that store is unreadable.
- The package docs of `boardengine` and `loomshed`, the doc comments of `FileRaddle`, the Raddle-File producer and `offerDrafts`,
  and the notice Raddle-File sends its parent now say that a part held draft under a park is released once the park lifts.

## Design decisions

- The release runs inside the board's own write, not in the autonomy module or in a dobby tick.
  So the release lands with the lift of the park, whoever lifts it, and no autonomy level or running daemon is needed for it.
  The autonomy module still offers no raddle-filed draft: the board releases those itself.
- The release requires the task to be draft before the write too.
  A write that sets a raddle-filed task back to draft while it lifts the park in the same write does not release the task.
- A draft task the raddle store does not list stays draft when its park lifts: a draft stands for a reason, and its release stays someone else's call.

## Tests

`TestFileRaddle` gains `LiftingAParkReleasesTheRaddleFiledDraftsItHeld`.
Under a parked grouping project it files two parts and makes a hand-made draft task, then parks one of the parts on its own.
After the project's park is lifted, it checks three entries.
The other part is released with a release stamp.
The part with its own park is still draft.
The hand-made draft is still draft.

## To check by hand

- Beam shape: such a filing holds its parts draft until Raddle-File's step 4 makes the project a beam and releases them.
  Suppose a park over those parts lifts after the filing wrote the raddle store but before step 4 ran, for example while the run is halted at a failed beam step.
  Then the lift releases them before their beam exists, and the parent can start them.
  Confirm that this window is acceptable.
- A raddle store that cannot be read now blocks lifting a park over any draft task, not only raddle-filed ones.

## Merge danger

**Door:** two-way
**Blast radius:** board
