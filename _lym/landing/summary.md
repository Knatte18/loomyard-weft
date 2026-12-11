# File raddle tasks released, a beam's once its project is a beam

Raddle used to file every task it split from a Sketch as `draft`,
so each one waited for a hand release before its parent's dobby would start it.
Raddle's splits are now trusted to go straight into the parent's queue once the proposal is approved:
the filed tasks come out released, keep the `depends_on` the proposal gives them,
and start once the tasks they depend on have landed.
The proposal's approval is unchanged; nothing is filed before it.

## What changed

- `boardengine.RaddleFiling` gains `ReleaseParts`.
  With it set, `Board.FileRaddle` returns the filed part slugs as the write's released set,
  so the draft rule in the write critical section skips them and `stampReleases` gives each a release stamp.
  The parts are appended in dependency order and share one stamp, so their queue order is the proposal's order.
- New `Board.ReleaseRaddleParts(slugs)` releases, in one write, every draft task among the slugs that stands under no park,
  and writes nothing when none is left, so a retry is a no-op.
- `loomshed`'s Raddle-File row sets `ReleaseParts` for every shape but `beam`.
  For the beam shape it files the tasks draft, makes the project a beam, then calls the new `ReleaseParts` seam,
  which `loomcli` wires to `Board.ReleaseRaddleParts`.
  A failure there halts the row with the usual resume, like the other steps after the filing.
- The closing notice now says every filed task is released and starts once the tasks it depends on have landed.
- Since no filed task is a draft, the autonomy module has no draft offer to forward for one.
- Text that said raddle tasks wait as drafts is gone:
  the raddle presentation rules in `loomengine/raddletable.go`,
  the raddle agent stencil (it now compares against every *open* task another raddle run filed),
  the `loomshed` and `boardengine` package docs, the Raddle-File and FileRaddle doc comments, and the glossary's `draft` entries.
  The board skill and `docs/overview.md` held no such statement.

## Design decisions

- **The beam shape releases after the beam exists, not in the filing write.**
  A released task under a project that is not yet a beam belongs to the prime,
  so the prime's dobby could start it before the beam is created, and the run could not move afterwards.
  Holding the beam's tasks draft for the span of the beam create keeps every task under the parent that should run it.
- **A part standing under a park stays draft.**
  The board refuses any write that releases a task under a park, so releasing it would fail the whole filing.
  Such a part is left draft until the park is lifted,
  and once the park is lifted it is a draft like any other, which the autonomy module may offer.
  This is the one case where a raddle-filed task can still reach a draft offer.

## Tests

- `TestFileRaddle` in `boardengine`: the shape rows now assert each filed task is released with a release stamp.
  New rows cover a filing without `ReleaseParts` (parts stay draft)
  and a part under a parked grouping project (stays draft).
  A new subtest covers `ReleaseRaddleParts`: it releases the drafts, leaves a parked one draft, skips an unknown slug,
  and writes nothing on a second call.
- `TestRaddleFile` in `loomshed`: the beam shape's step order now includes `release_parts` after `create_beam`,
  `ReleaseParts` is set on every shape but beam, the beam releases every part,
  the notice says the tasks are released, and a failing release halts and finishes on retry.

## Merge danger

**Door:** two-way
**Blast radius:** raddle
