# A very light jacquard: Opus medium planner with no plan review, then Weaver

`lean-jacquard` · Note · enhancement, loom, profiles, weaver

## Idea (operator, 2026-12-02)

A very light jacquard as a cheaper alternative to darn for a task whose design is settled, such as a Sketch's part:

- A planner on Opus at medium effort writes the plan, with no plan review fork.
- Weaver, as it stands, implements the plan batch by batch.
- Code review as in profile `light` or `speed`.

What it keeps from jacquard that darn lacks (operator, 2026-12-02):

- The plan row's mechanical Go checks on the plan, which catch much of what a plan review would.
- Jacquard's cascade: a plan written ahead while an earlier task still implements, and Weaver's batches each passing the gate.

## Seen (2026-12-02)

- Tokencount since 2026-11-25 puts an average jacquard run at about $86:
  planner $15, plan review $23, implementer $16, Code-Review $21, fixed cost about $9.
  Code-Review is 41% of all run cost, and the darn writer 19%.
- Darn's writer designs and builds in one session, and its Code-Review checks design as well as code.
- 78% of darn runs since 2026-11-25 handed a red gate to the gate fixer, against 50% on 2026-11-08.
- Profile `speed` already sets jacquard's plan review to `max_bounces` 0 and code review to one bounce with no reviewer fan,
  but it still runs one plan review round.

## Operator decisions (2026-12-02)

- The variant is a named profile on jacquard, `lean`, never a recipe of its own:
  it turns plan review off and sets the planner's model, and the profile's name gives the variant its name.
- A profile must be able to turn plan review off and set the planner's model.
  If it cannot today, this entry builds that.

- Plan-ahead lives in jacquard's config (`internal/loomengine/tapestry.yaml`), so a jacquard profile keeps it, where darn has none.

## Open

- Whether it beats darn `light` on cost and on red gates, measured on the same tasks.
