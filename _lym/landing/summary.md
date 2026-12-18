# Rubrics, Bouncer and arbiter stencils include fragments, two deep

A rubric, a stencil the Bouncer renders and the arbiter's stencils were read with the plain `stencilstore.Read`,
which resolves no `{{template "<name>"}}` include.
So a rubric could not share a fragment with the writer it checks, and the Bouncer and arbiter texts could not share one with anything.
This change reads them through `stencilstore.ReadForEngine`, each for the engine of the seat it renders for,
and lets a fragment include one more fragment.

## What changes

- **Fragments nest two levels.**
  `ReadForEngine` and `ReadSet` write a fragment's own fragments in place, with their engine blocks.
  A fragment of a fragment includes engine blocks alone; one more level is refused,
  naming the fragment that includes it and the way forward.
  Before, a fragment's own include was left as an unresolved action, which failed later at the fill.
- **A missing fragment names its own includer.**
  The "includes stencil X, which does not exist" refusal moved from the expansion loop into `readInclude`,
  so a missing fragment two levels down names the fragment that includes it, not the top stencil.
  `ReadSet` now gives the same refusal for a missing block.
- **`shedadapters.ReadRubric` takes an engine** and reads through `ReadForEngine`.
  The Bouncer passes the seed's engine to the seed prompt's rubric and the judge's engine to the judge prompt's.
- **The Bouncer** reads its seed, judge and verify templates and the parent-review fragment for the engine of the pass that runs them.
- **The arbiter** reads `loom-template-arbiter` and its edit-scope fragment for the engine its prompt is rendered for.
- **The Burler review row's `Rubric` seam** now receives the round's review model choice.
  The recipe resolves its engine, or `shuttle.engine` when the choice names none, and reads the rubric for it.
  The build-time read uses the first round's review choice the same way.

## Design decisions

- **The escalation texts are read for no engine.**
  The escalation brief, its decide fragments, the decision fragment and the notice are read by whoever settles the escalated round,
  whose engine the Bouncer does not know.
  They are read with an empty engine through a named constant, `parentTextEngine`:
  they may include fragments, and an engine block in them is refused with the existing "no engine was named" error.
  No shipped escalation text includes an engine block today.
- **One rubric text per Burler round.**
  A round's reviewer, its assistant and its cluster lenses share the profile's one rubric string,
  so the rubric is rendered for the reviewer's engine and an assistant on another engine reads the same words.
  No shipped rubric includes an engine block today.
- **The other plain `stencilstore.Read` callers are unchanged.**
  The change covers the three readers that kept a rubric, a Bouncer text or an arbiter text from including a fragment;
  the other producers that still read with `Read`, such as those in `internal/orchengine` and `internal/autonomyengine`, are left for the changes that need them.
- **The `NewBouncer` readability probe stays a plain `Read`.**
  It only checks that the named stencils exist and discards the bytes.
- The rubric contract test reads each shipped rubric with no engine, since it seeds only the rubric itself;
  a rubric that later includes a fragment needs that test to seed the fragment too.

## Tests

- `TestReadForEngine` gains a row where a fragment includes a fragment with an engine block, and a row refusing a third level.
- `TestReadSet` gains a row where a block carries its own fragment in place.
- `TestReadRubric` gains a row whose rubric includes a fragment that carries a marker and an engine block, and reads every row for an engine.
- The Burler review producer test asserts that the `Rubric` seam receives the round's review model choice.

## Docs

- The `stencilstore` package doc gains a Fragments section.
- `pattern/PATTERN-stencil-ownership.md` states how rubrics and escalation texts are read, and the two-level nesting.
- The study `docs/research/one-instruction-per-job.md` and its index entry record this outcome; the study stays open.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
