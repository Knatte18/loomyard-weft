## Goal

```markdown
## Package

`internal/fabriccli`: tier1 40-54 s, doubled since 2026-11-27; target 15 s. 36 tests, 260 builder calls.
`TestCommand_CloneAndReconcileOverAClonedHub`, `TestCommand_HubMutationScenario` and `TestCommand_AdoptRemoteWeftScenario` are most of it; most of what the command layer checks is fabricengine's behaviour, already covered there.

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

Decision: The writer may run 8 measurement calls, one at a time in the foreground, all with --host local: 2x tier1 and 2x tier0 of ./internal/fabriccli with -count=1 -v on the unchanged tip before any edit, and the same 4 on the final commit.

Rationale: The task body asks for before and after times with two runs each; the calls are bounded and stay local so farm load does not skew them.

### Added after Discussion (parent, 2026-12-06): Correctness passes granted

Decision: Before the after-measurements the writer may run tier0 and tier1 of ./internal/fabriccli with --host local -count=1 once each, and after each fix commit re-run only the failing tier, at most 3 fix rounds.

Rationale: The rewrite must be green before its times mean anything; the calls are bounded.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - reconcile-failed-push-exit-untested (class scope, severity MEDIUM, open in rounds 1)
  - reconcile-skipped-heal-detail-untested (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
