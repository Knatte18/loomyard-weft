# Plan-Write reads the snapshots as design context, and the plan gate admits refs a snapshot plan creates

`plan-ahead-plan-inputs` · Task · feature, loom, parsers, quarry, stencil · starting · Worktree-Create

Decision record: [Sketch](decision-plan-ahead-plan-inputs.md)

Depends on: [`ahead-await-merge`](design-ahead-await-merge.md)

Filed from the Sketch `pipelined-chain-planning`.

Takes: plan-ahead-check's record parser and snapshot layout, and the merged mark ahead-await-merge writes. It builds every bullet of D4.
Delivers: Plan-Write's table in internal/loomengine/plan.go and contracts/stencils/loom/loom-template-plan.md gaining the snapshot directories as inputs while the record exists and is not marked merged, as design context, never scope; the Plan-Review profile keeping B's decision record as its answer key with the snapshots as context; the stencil telling the writer to cite a dependency's created symbol by its plain glyph; the plan gate reading a ref as present when a snapshot plan creates it (a Create target's unit and member, a Rename pair's New side, a created file), passing path-missing and the glyph resolve pass, only while the record exists and is not marked merged.
Exports: A switch on the plan gate's context that sets the snapshot exemption aside, which dependency-await-realign's step 5 gate run turns off.

The part changes these packages:

- internal/loomengine (about 40 changed lines)
- internal/loomshed (about 250 changed lines)
- internal/planparser (about 120 changed lines)
- internal/planglyph (about 120 changed lines)
- contracts/stencils (about 25 changed lines)
