---
round: 1
focus:
  - "contracts/recipes/*.yaml (arras, tapestry, darn, hardener, sampler): does Finalize become the sole terminal with an empty on_done and the terminals list updated in every recipe, with no leftover reference to the dropped row, and does the tapestry-through-arras path stay consistent?"
  - "internal/loomshed/interruptpolicy.go and internal/shedrecipe/entries_simple.go, registry.go: are NameFrictionReflect, NewFrictionReflect, the InterruptPolicies entry and the registry row all gone, with no dangling caller, and does any remaining policy or registry-count assertion still check what it says?"
  - "internal/reportengine/timingspans.go and timing_test.go: after the row is dropped, does the timing-span mapping still cover the final row (Finalize) correctly, and do the edited test expectations keep their meaning?"
  - "internal/loomrecipe tests (progress_test, shape_test, recipe_test, blockrecipes_test, darnrecipe_test, samplerrecipe_test, hardenerrecipe_test, scopeline_test, testdata/tapestry-rows-before-motif.yaml): are edits to row counts, indices and progress numbers correct, and was any check loosened rather than updated?"
  - "Deleted frictionreflect_test.go files (loomrecipe, loomshed): did the removed tests cover behavior that survives the change, such as Finalize resume or a pre-change status short-circuit, that now lacks a test?"
  - "Goal precondition: the record says to first check that no hub holds a run whose status names Friction-Reflect, or Finalize with it next; does the commit history or message say this was checked, and is any departure recorded?"
  - "Docs and comments (docs/overview.md, docs/loomyard-overview.svg, internal/loomcli/cli.go, doc.go): do wording and the SVG match the new row list, and are the remaining Friction-Reflect mentions in docs, such as docs/benchmarks/test-redundancy.md and the overview's frictionengine lines, stale references to the dropped row or accurate references to the dobby friction agent?"
---

Seed focus for round 1, drawn from the decision record's goal and the diff stat. The record has no Scope, Decisions or Rulings sections.
