# Plan rows read the snapshots of dependencies a run plans ahead of

A run that plans ahead of dependencies that have not landed yet holds a snapshot of each dependency under `_lym/loom/ahead/<slug>/`: the dependency's approved plan and the record it was planned from.
Until now nothing after the plan-ahead check read those snapshots.
The plan writer never saw them, and the plan gate checked every card against the tree alone,
so a card that edits a file or member a dependency has not built yet failed `path-missing` or `glyph-not-found`.

This change makes the Plan rows read the snapshots while the plan-ahead record (`_lym/loom/plan-ahead.json`) exists and is not marked merged.
Once the record is marked merged, the dependencies' work is in the tree and every check runs against the tree alone, as before.

## What changes

**Plan checks (`internal/planparser`, `internal/planglyph`).**
`Plan` gains an `Ahead *AheadScope` field, set by a caller after parsing in the way `Part` is.
`AheadCreates` builds the scope from the dependencies' parsed plans:
each Create target, each Rename pair's New side (a `plan:` handle read as the glyph it names), the files they name, and the package of each created Go member.
`path-missing` reads a path the scope creates as present, and `resolvePass` keeps a ref the scope creates out of the status check, as it does a Create target.
`Plan.Reparse` keeps the scope.

**Plan gate (`internal/loomshed`).**
`ValidatePlan`, which the Plan-Write gate, the lens-review plan gate and `lym loom validate-plan` share, reads the snapshot plans and sets the scope while the record stands unmerged.
`PlanContext.SkipAheadSnapshots` sets that exemption aside, so a caller can check a plan against the merged tree alone even before the record is marked merged.
`AheadSnapshotDirs` returns the snapshot directories under those same conditions.
A snapshot that holds no plan file adds nothing.
A snapshot plan that does not parse is a gate error whose way forward is `lym loom goto --to Ahead-Check`, which takes the snapshots again.
`internal/loomengine` gains anchor-path forms of the plan-ahead record, lock and snapshot paths, which the gate needs since it holds an anchor path rather than a location.

**Plan-Write prompt (`internal/loomengine`, `contracts/stencils`).**
`PlanTable` takes the snapshot directories, and the plan template's new optional `ahead_snapshots` marker renders them through the new `loom-fragment-plan-ahead` stencil.
The paragraph names each snapshot directory as design context, never scope.
It tells the writer to cite what a dependency creates by its plain glyph or path, `<unit>#<Member>` for the dependency's `plan:<unit>#<Member>`.
With no snapshots the marker renders nothing and the prompt keeps its earlier bytes.
The loom wiring fills the argument from `AheadSnapshotDirs` each time the Plan-Write table is built.

**Plan review.**
The Plan-Review rubric still names the run's own record as the answer key.
It now says the snapshots are context that license no card's scope, and that a card naming what a snapshot plan creates is no finding for naming something the tree lacks.
`contracts/specs/loom-plan-checks-spec.md` states the exemption under `path-missing` and `glyph-not-found`.

## Design decisions

- `PlanTable` takes the snapshot directories from its caller rather than reading the plan-ahead record itself.
  The record's one parser lives in `internal/loomshed`, which imports `internal/loomengine`, so `loomengine` cannot call it.
- The reviewer's context is added to the rubric stencil that the Plan-Review profile names, not to the recipe row's inline instructions.
  The rubric is what both the Plan-Bouncer and the Plan-Burler-Review rounds read.
- The exemption is applied in `ValidatePlan` only.
  The rework gate runs after the dependencies have merged.
  Dispatch validation also runs after they merge, and so do the per-batch checks.
  The split-plan part gate and the Parts-Plan-Write prompt do not read the snapshots in this change, so a plan-ahead run whose plan is split into parts still checks its part plans against the tree alone.
- The new gate tests run in the offline tier.
  They need no git, subprocess or built binary, so the offline tier is the lowest tier that fits them.
- Besides the packages the scope names, the change touches `internal/loomcli` (the Plan-Write wiring) and `internal/shuttleparity` (a call site that passes no snapshots) for the new `PlanTable` argument.

## Tests

- `TestValidatePlan_AheadSnapshots` covers a card that edits a file a snapshot plan creates.
  The gate passes it while the record is unmerged.
  It reports `path-missing` once the record is marked merged and the tree lacks the file, and passes it when the tree has it.
  It also reports `path-missing` with the exemption set aside and with no record.
  The test also checks `AheadSnapshotDirs` in each case.
- `TestValidatePlan_AheadSnapshotRead` covers a snapshot with no plan file and one whose plan does not parse.
- `TestAheadCreates` and `TestValidate_AheadScope` cover the scope and `path-missing`, and `TestValidateFormat_AheadScope` covers the resolve pass against a real quarry fixture.
- `TestPlanTable` gains a case for the snapshot paragraph with and without snapshot directories, and the stencil marker tests pin the new fragment and the marker's place in Step 1.

## Merge danger

**Door:** two-way
**Blast radius:** loom
