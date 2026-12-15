## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Weave's guard pass runs once at Done

Decision: Weave runs the darn-guards guard pass once, when the implementer reports Done, before Drift-Verify and Code-Review, as a row-level step in shedrecipe like the format step, the same for weaver and webster. A failure spawns one cold gate fixer through Env.GateFixer and re-runs the call within a set number of attempts; what the fixer leaves goes to Finalize with a notice to the orch, as on Darn-Write. The recipe carries a Weave gates element named guards with fixer: arras.gate_fixer (new setting, default opus[high]) and guards: darn-guards. A hub with no darn-guards key, or the fixer off, runs no pass. The hub's _bolt gate.yaml key parent-align stays: the orch removes it with lym config after this run lands.

Rationale: One pass at Done catches the task's own guard breaches before Code-Review, as Parent-Align's gate did, without running guard tests at every batch end or sharing one fixer record across strands; the hub config key must outlive the production binary that still runs Parent-Align until this lands.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - landing-failure-recorder-assertions-lost (class design, severity MEDIUM, open in rounds 1)
  - shed-recipe-spec-fixer-key-rows (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
