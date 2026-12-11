# Raddle files its tasks released instead of as drafts

Raddle filed every task of an approved proposal as a draft,
so each one waited for a hand release before it could run.
Its splits are now trusted enough to skip that step:
once the proposal is approved, each filed task is released with the `depends_on` the proposal gives it,
and starts once the tasks it depends on have landed.
Two exceptions: a task under a park is filed draft,
and a beam-shape filing releases its tasks only once the project is made a beam.
Approval itself is unchanged, and nothing is filed before it.

## What changes

- `boardengine.RaddleFiling` gains `ReleaseParts`.
  With it set, `FileRaddle` releases every filed part that stands under no park in the same write that files it,
  and stamps each release.
  The write's critical section learns a `raddleFiled` result that carries the released slugs.
- The beam shape files its parts draft (`ReleaseParts` false), so no task starts before its beam exists.
  Raddle-File's step 4 makes the project a beam and then calls the new seam `RaddleFileDeps.ReleaseParts`,
  wired to the new `Board.ReleaseRaddleParts`.
  That releases every listed draft under no park in one write, and writes nothing when none is left.
- `RaddleState.PartsReleasedHash` records the proposal whose parts were released,
  so a resume after a halt at the notice or at the entry's end does not release again,
  while a later proposal in the same run still releases its own parts.
- The notice to the parent now says every filed task is released, bar one under a park,
  and starts once the tasks it depends on have landed.
  The proposal's presentation rules in `loomengine/raddletable.go` now say every task lands released
  and starts once the tasks it depends on have landed, and that a beam's tasks are released once its project is made a beam;
  they do not name the park exception.
- The autonomy module's draft offer skips every draft the raddle store lists as filed,
  on its own or as a member of a project it would offer through.
  `offerDrafts` now reads the raddle store on every tick,
  and a store that fails to read fails the whole offer step, so no draft of any origin is offered while it fails.
- The raddle stencil, `docs/overview.md`, the weaving glossary and the package docs of `boardengine`, `loomshed` and `autonomyengine`
  drop the statements that raddle's tasks wait as drafts.

## Design decisions

- A part under a park is filed draft, because the board refuses to release a parked task.
  It stays draft after the park lifts until someone releases it by hand, and the autonomy module never offers it.
  A release that follows the lifting of the park is left as follow-up work.
- The release stays in the filing write rather than waiting for the parent to read the steps warning.
  So a filed task's run may already have started when the parent reads a warning
  that its body names a step a run's session is refused;
  the comment above that loop in `internal/loomcli/raddlewiring.go` says so.

## To check by hand

- Parked parts: `unparkedParts` in `internal/boardengine/raddlefile.go` files a parked part draft,
  and nothing releases it once its park lifts.
  Confirm that a hand release of such a part is acceptable until the follow-up lands.
- Steps warning timing: in `raddleFileDeps` in `internal/loomcli/raddlewiring.go`
  the steps warning reaches the parent after the filing has released the tasks.
  Confirm that a run starting before the parent moves the named steps is acceptable.
- Beam shape, store-write window: between the board save and the write of `store.json`,
  a beam-shape filing's draft parts are not yet listed in the raddle store.
  If that store write fails and the run stays idle, the autonomy module could offer them once its quiet window passes.
- A resume after a release that landed but whose `PartsReleasedHash` mark failed calls `ReleaseParts` again,
  which re-releases any part set back to draft in that gap.

## Merge danger

**Door:** two-way
**Blast radius:** board
