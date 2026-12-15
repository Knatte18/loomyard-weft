# Drop Parent-Align from arras and tapestry, with a guard pass on Weave

The study `docs/research/parent-align-worth.md` read 21 landed arras runs and 34 tapestry runs.
Every conflict Parent-Align resolved came back at Finalize's merge about 25 minutes later.
9 of the 13 commits its fixer made fixed guard tests the task broke itself:
Parent-Align's gate was the first gate of an arras run to run those tests, and Weave had no guard pass.
This change removes the row from arras, and so from tapestry, which runs arras's rows inline.
It gives Weave a guard pass first, so the task's own guard breaches are still caught before Code-Review.

## What changes

### Weave's guard pass

- The Implementer entry (`internal/shedrecipe/entries_implementer.go`) reads a `guards` element in the row's `gates` list.
  The element carries `name`, `attempts`, `fixer` and `guards`, each required, with `fixer` and `guards` read as on Darn-Write's verify element.
  It is taken out of the list before weaver or webster is built, so the implementer never sees it.
- Once the implementer reports Done, and after the format step, the row runs the guard key's call once.
  The pass is a gate entry whose own closure always passes, handed to `Env.GateFixer` with the guard tests as its guard pass.
  So it reuses `gatefixer.WrapRowGate`: a failure goes to a cold fixer alone, within the element's attempts, and the fixer's records live in the row's visit directory, so a restarted driver finds a running fixer.
- A failure the fixers leave is posted to the run's parent, and the row stays Done: Finalize's gate runs the same tests again.
  `loomshed.WithGuardPassOnDone` is the producer wrapper.
- `arras.gate_fixer` (default `opus[high]`) holds the fixer's model-spec, and an empty value turns the pass off.
  A hub whose `gate.yaml` declares no `darn-guards` key runs no pass, as on Darn-Write.
- The fixer's prompt body is the new stencil `gatefix-body-guards`, wired in loomcli's fixer body table.
- `arras-recipe.yaml`'s Weave row carries `guards` with `attempts: 1`, `fixer: arras.gate_fixer` and `guards: darn-guards`.

### Parent-Align removed

- `arras-recipe.yaml`: the row is gone, Weave's `on_done` is `Drift-Verify`, and the header comments describe the line without it.
- `internal/landingshed`: the `ParentAlign` producer, the `parent-align` fixer mode, the over-cap halt, `FixerAttempts.AlignFrom` and the `HoldsWork` and `CodeReviewOff` seams are gone.
  The parent merge step that Finalize, Ahead-Await and Dependency-Await share (`readMergeBefore`, `parentMergeTip`) now lives in `parentmerge.go`, with a new `TestParentMergeTip` over its tip choices.
  `HandsBack` and `EscalateHalt` name Finalize alone.
  `landing.parent_align_fix_attempts` is a retired key, so a hub file that still sets it loads, and `lym config reconcile --apply` removes it.
- The review-input seam (`Env.ReviewInputs`, `shedadapters.ReviewInput`, the rubric's `review_input` marker) went too.
  Its one source was the Parent-Align fixer's report, which it handed to a re-entered Code-Review.
- `loomshed.NameParentAlign`, the `ParentAlign` registry row and loomcli's wiring are gone.
  A parked merge-in that a run aborts and redoes itself is now Finalize's alone.
- `internal/reportengine` keeps the row's name as `legacyParentAlignRow`, so the histories of earlier runs still count its stretch as merge.
- `internal/gateslot`: the `parent-align` key leaves the template and the keys lym reads.
  Every `//lym:only darn-guards parent-align finalize` marker drops it.
  The gatecli farm tests marked `parent-align finalize` are marked `finalize` alone.
- `docs/overview.md`, the hub docs, the specs, the orch role files, PATTERN entries and the three diagrams describe the recipe without the row.
  The study's preamble and index entry record it as acted on.

## Design decisions

- The guard pass runs once, at Done, and not as a gate in each batch.
  Weave's gate entries run inside every batch strand under weaver, or on Merriam under webster, and those sessions fix their own failures.
  A guard entry there would run the guard tests at every batch end and share one fixer record across many strands.
  As a row-level step, the pass is the same for both implementers.
- A guard failure the fixers leave does not halt the run: Finalize's gate is the guarantee, as on Darn-Write.
- The hub's own `gate.yaml` still declares `parent-align`.
  It stays until this change lands, since the running binary still runs Parent-Align, and is removed with `lym config` afterwards.
  Gate keys are an open map, so the leftover key loads either way.

## Resume behaviour

- A run whose status names Parent-Align no longer resumes, since no recipe holds the row.
  It recovers through the goto the shedengine error names, such as a goto to Drift-Verify.
- A fixer attempt record that still holds `align_from` decodes as before, since records accept unknown keys.

## Merge danger

**Door:** two-way
**Blast radius:** loom
