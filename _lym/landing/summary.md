# stencilstore: resolve fragments in rubrics, Bouncer and arbiter stencils

Rubrics, the Bouncer's stencils and the arbiter's stencils can now include a fragment with the bare
`{{template "<name>"}}`, and a fragment can include one more.
This lets text shared between these prompts live in one stencil.
It is one step of the study in `docs/research/one-instruction-per-job.md`.

`ReadRubric`, the Bouncer's reads that render a prompt or a parent text, and `internal/shedarbiter`
now go through `stencilstore.ReadForEngine`, so they resolve engine blocks as well as fragments.
`NewBouncer` still checks `RubricStencil` and `SeedStencil` with plain `stencilstore.Read`,
so a missing or too deeply nested fragment does not fail construction.
No shipped stencil text changes.

## Design decisions

- **Depth.**
  A stencil's fragment may include one more fragment, and that second one includes engine blocks alone.
  Anything deeper is refused, naming the including fragment and a way forward.
  The rule lives in `internal/stencilstore`, so every caller of `ReadForEngine` and `ReadSet` gets the second level,
  including those that used these functions before this change.
  `internal/seatengine` now refuses only an include that `stencilstore` left unresolved.
- **Engine of a rubric.**
  `ReadRubric` takes an engine argument.
  A Burler review round reads the rubric for that round's review model,
  falling back to `shuttle.engine` when the model choice names none.
  The other seats of the round get the same text, including an assistant on another engine.
  The profile built before the first round reads it for round 1's model.
- **Texts for the run's parent.**
  The Bouncer's escalation, decision and parent-notice texts are read with no engine, since it does not know the parent's.
  They may include fragments but no engine block.

## Check by hand

- Only `ReadRubric`, the Bouncer and `internal/shedarbiter` moved to `ReadForEngine`.
  Other callers of plain `stencilstore.Read`, such as those in `internal/orchengine/prompt.go`,
  `internal/autonomyengine` and `internal/parentdirective`, still resolve no fragment.
- `TestLoomRubrics` in `contracts/stencils/rubric_test.go` checks the marker allowlist on a rubric's raw text.
  A marker that a fragment brings into a rubric is therefore outside that check.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
