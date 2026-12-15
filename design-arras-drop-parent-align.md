# Drop Parent-Align from arras and tapestry, with a guard pass on Weave

`arras-drop-parent-align` · Task · enhancement, loom, gate, landing · running · Code-Burler-Review

## Seen

The study `docs/research/parent-align-worth.md` read 21 landed arras runs and 34 tapestry runs.

- Every conflict Parent-Align resolved recurs at Finalize's merge, about 25 minutes later.
- 9 of the 13 commits its fixer made fixed guard tests the task broke by itself,
  such as a file over its length cap or `t.Parallel` before the tier gate.
  Parent-Align's gate is the first gate of an arras run to run them:
  they are marked for the `darn-guards`, `parent-align` and `finalize` gate keys alone,
  and Weave, unlike Darn-Write, has no guard pass.
- Tapestry gives no reason of its own to keep the row: it sits as close to Finalize there as in arras.

## Decision (operator, 2026-12-15)

Drop `Parent-Align` from arras, and with it from tapestry, which runs arras's rows inline.
Give Weave a guard pass first, so the task's own guard breaches are still caught before Code-Review.

## Change

- Let Weave's gate element accept the `guards` key, which today only Darn-Write, Plan-Write and Discussion-Write accept,
  and give Weave in `arras-recipe.yaml` a guard pass on the `darn-guards` gate key, as Darn-Write has.
- Remove the `Parent-Align` row from `arras-recipe.yaml`, with every reference to it in code, tests, stencils and docs.
  Finalize's merge and its `finalize` gate then take the conflicts and merge breaks, as in every darn run.
- Remove the `parent-align` gate key from the hub's `gate.yaml` and from the `//lym:only` markers in `cmd/lym`,
  unless something else still uses it.
- Leave `internal/landingshed`'s Finalize path working without the row; drop code only Parent-Align used.
