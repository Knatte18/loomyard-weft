# A very light jacquard: Opus medium planner with no plan review, then Weaver

`lean-jacquard` · Note · enhancement, loom, profiles, weaver, config

## Idea (operator, 2026-12-02)

A very light jacquard as a cheaper alternative to darn for a task whose design is settled, such as a Sketch's part:

- A planner on Opus at medium effort writes the plan, with no plan review and no plan writer forks.
- Weaver, as it stands, implements the plan batch by batch.
- Code review as in profile `light` or `speed`.

What it keeps from jacquard that darn lacks (operator, 2026-12-02):

- The plan row's mechanical Go checks on the plan, which catch much of what a plan review would.
- Jacquard's cascade: a plan written ahead while an earlier task still implements, and Weaver's batches each passing the gate.

## Operator decisions (2026-12-02)

- The variant is a named profile on jacquard, `lean`, never a recipe of its own.
- A profile must be able to turn plan review and the plan writer's forks off and set the planner's model.
  What it cannot today, this entry builds.

## Done (2026-12-02)

Profile `lean` is in the hub's `profiles.yaml`, with a jacquard block only:
code review one bounce with no reviewer fan, Plan-Review `max_bounces` 0 so no review round runs, and `implementer: weaver`.
`tapestry.plan.model` is already `opus[medium]` by default.

## Left

- `tapestry.plan.lenses` is category guard in `TapestryConfigSpec` (`internal/loomengine/tapestry.go`),
  so a profile cannot set it to `""` and `lean`'s planner still forks once per lens of `twill-plan`.
  The loader refused the write: "key tapestry.plan.lenses is guard and cannot be set in a local override".
  Making it settable in a run's local layer, as `loomengine`'s open lens key in `config.go` is,
  and adding `"lenses": ""` to `lean` closes this entry.
- Whether `lean` beats darn `light` on cost and on red gates, measured on the same tasks.
