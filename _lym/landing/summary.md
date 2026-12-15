# Drop Parent-Align from arras and tapestry, add a Weave guard pass

Parent-Align brought the parent's tip into the task branch right after Weave.
A study of 21 landed arras runs and 34 tapestry runs (`docs/research/parent-align-worth.md`) found two things:

- Every conflict it resolved came back at Finalize's merge about 25 minutes later.
- 9 of the 13 commits its fixer made fixed guard tests the change had broken itself, such as a file over its length cap.
  Its gate was the first gate of an arras run to run those tests, because Weave has no guard pass.

This change removes the row and moves the guard check to Weave.
Finalize's merge and its `finalize` gate now take the conflicts and merge breaks, as in every darn run.

## What changes

- **Parent-Align is gone.**
  The `Parent-Align` row leaves `arras-recipe.yaml`, and Weave's `on_done` is now `Drift-Verify`.
  Tapestry runs arras's rows inline, so it loses the row too.
  `internal/landingshed/parentalign.go` and its tests are deleted, along with what only that row used:
  the `HoldsWork` and `CodeReviewOff` seams of `Deps`, the `CodePerchGate` helper in `internal/loomrecipe`,
  the over-cap halt, the aligned-tip fixer input, and the Code-Review rubric's review-input section.
  `parentmerge.go` stays and now serves Finalize alone.
- **Weave gets a guard pass.**
  When the implementer reports Done, and after the format step, Weave runs the hub's `darn-guards` gate key once.
  The pass runs before Drift-Verify and Code-Review, the same for weaver and webster.
  A failure goes to a cold gate fixer through `Env.GateFixer`, and the pass spawns at most the entry's `attempts` plus one fixers.
  The recipe sets `attempts: 1`, so at most two.
  A failure the fixers leave is posted through `Env.NotifyParent` and left to Finalize's gate; the row's verdict stays Done.
  The pass is `loomshed.WithGuardPassOnDone`, built in `internal/shedrecipe/entries_implementer.go`.
  A hub with no `darn-guards` key, or an empty fixer setting, runs no pass.
- **A new setting, `arras.gate_fixer`,** defaults to `opus[high]` and names the pass's fixer model.
  An empty value turns the pass off, and a bad value is refused at load with the way forward.
  The `gatefix` stencils gain `gatefix-body-guards.md` for the guard-pass fixer.
- **Config and gate keys.**
  `landing.parent_align_fix_attempts` is retired, and `parent-align` leaves the `gate.yaml` template and the `//lym:only` markers in `cmd/lym`.
  The doc, spec and stencil references to the row are removed or reworded.

## Design decisions

- The guard pass runs once at Done, not at every batch end, so no fixer record is shared across strands.
- The pass is a row-level step like the format step.
  Its `guards` element in the row's `gates` list is split off in the Implementer entry and never reaches the implementer's own gates.
- The pass counts a result as failed only when a fixer could act on it.
  A call error, a pending result and a terminal result leave it no fixer to run, so they never raise the notice.
- `internal/landingshed`'s Finalize path is kept whole.
  Only code Parent-Align alone used is dropped.

## To check by hand

- A hub's `gate.yaml` may still hold the `parent-align` key, since the diff removes it from the template only.
  The key can be removed once this lands.
- In the landing failure recorder tests in `internal/landingshed`,
  assertions on the recorder's trace and build record may have been lost when the Parent-Align tests were deleted.
  Check that the Finalize tests (`finalize_gate_test.go`, `finalize_merge_test.go`, `finalize_verify_test.go`) still pin them.
- In `contracts/specs/shed-recipe-spec.md`,
  check that the spec's rows for the `fixer` key match the new `guards` element of the Implementer row.
- Run the guard pass against a run whose task breaks a guard test, such as a file over its length cap.
  No end-to-end run of the pass was made.

## Merge danger

**Door:** one-way
**Blast radius:** loom
