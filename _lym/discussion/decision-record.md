## Goal

```markdown
loom's `Friction-Reflect` row is a stub: its producer returns Done at once and spawns no agent.
It stays in every loom recipe (arras, tapestry through arras, darn, hardener, sampler) as the sole terminal after `Finalize`,
only because row names are durable on-disk identities and shed maps no renamed or removed row:
a status that names `Friction-Reflect`, or `Finalize` with it next, must still resume to the run's end.

Once no run whose status names `Friction-Reflect` can remain in any hub, drop the row:

- make `Finalize` the sole terminal with an empty `on_done` in each loom recipe, and drop the row from `terminals`;
- drop `loomshed.NameFrictionReflect`, `loomshed.NewFrictionReflect` and its `InterruptPolicies` entry, and shedrecipe's `FrictionReflect` registry row;
- drop the row from reportengine's timing-span maps and from the recipe, shape, progress and checklist tests that name it.

First check that no hub holds a run whose status names `Friction-Reflect`, or names `Finalize` with it next.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
  - F2 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-63a846 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run drop-friction-reflect-row: Keep the legacyFrictionReflectRow mapping in reportengine's timing-span maps so landed runs' histories still count their last stretch under publish-finalize. The goal's loom constant and recipe row are dropped, and this report-local legacy name stays, as legacyImplementerRow does.
<!-- /lym:ruling arbiter-r1-63a846 -->

<!-- lym:ruling arbiter-r1-eb1012 -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run drop-friction-reflect-row: Accept the partial precondition check. No hub on the owner machine holds a status at Friction-Reflect or a run at Finalize. A Finalize status resumes to its end under the new recipes, and a run stranded at Friction-Reflect on another machine recovers through the goto that the shedengine error names.
<!-- /lym:ruling arbiter-r1-eb1012 -->
