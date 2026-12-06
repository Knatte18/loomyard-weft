## Goal

```markdown
## Package

`internal/loomcli`: tier1 25-59 s, tier2 77-130 s; target 15 s tier1, 30 s tier2. 411 tests, 407 builder calls.
Verb decisions go in a package that does no I/O, tested at tier0, and a few broad flow tests share one wired hub; the tier2 smoke tests each build a wired hub and a tmux server now.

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

Decision: The writer may run 10 measurement calls, one at a time in the foreground, all with --host local and -count=1 -v over ./internal/loomcli: tier1 x2, tier2 x2 and tier0 x1 on the base before any edit, and the same 5 on the final commit.

Rationale: The task body asks for before and after times with two runs each; the calls are bounded and stay local so farm load does not skew them.

### Added after Discussion (parent, 2026-12-06): Fix-up gate calls granted

Decision: Before the after-measurements the writer may run tier1 of ./internal/loomcli ./internal/landingshed ./internal/runpusher ./internal/loomcore and tier2 of ./internal/loomcli, with --host local, one at a time in the foreground, at most 8 calls in all.

Rationale: The rewrite must be green before its times mean anything; the calls are bounded.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - loosened-check-trailers-no-measured-cause (class consistency, severity MEDIUM, open in rounds 1, 2)
  - speed-targets-not-met (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
