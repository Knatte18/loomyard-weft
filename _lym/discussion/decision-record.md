## Goal

```markdown
## Package

`internal/battencli`: tier1 29-39 s; target 10 s. 210 tests, 222 builder calls; many tests each copy a hub, with no single slow test.

## Aim

The operator wants fast tests: a task's gate of two minutes is far too slow (operator, 2026-12-05).
`internal/fabricengine` went from about 2 min to under 20 s at tier1 by the rewrite in `docs/research/speed/fabric-engine-redesign-2026-12.md`;
do the same here, as `docs/research/speed/test-time-remeasure-2026-12-06/report.md` ranks it in its section "Packages worth a fabricengine-style rewrite".

## How

- Move the package's decisions into code that does no I/O and test them as table rows at tier0.
- Keep few broad tests over one shared rig for what only a live rig shows; the operator wants few broad tests, never every corner one by one.
- Keep every behaviour the old tests pinned covered, at the cheapest tier that can show it.
- Measure before and after with `lym gate test --wait --no-carry --host local --tier <n> ./<pkg> -- -count=1 -v`, two runs each, and give both in the change description.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): Before and after measurement calls granted

Decision: The writer may run 8 measurement calls, one at a time in the foreground, all with --host local and -count=1 -v over ./internal/battencli: tier0 x2 and tier1 x2 on the base before any edit, and the same 4 on the final commit.

Rationale: The task body asks for before and after times with two runs each; the calls are bounded and stay local so farm load does not skew them.

### Added after Discussion (parent, 2026-12-06): Two more tier1 measurement calls

Decision: Grant 2 more calls on the final commit, each 'lym gate test --wait --no-carry --host local --tier 1 ./internal/battencli -- -count=1 -v', one at a time in the foreground, plus 1 spare tier1 call only if one fails and needs a fix and re-run.

Rationale: The first 8 calls found a serial-phase template build that skewed tier1; the final commit needs a clean measurement.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - speed-goal-not-met (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
