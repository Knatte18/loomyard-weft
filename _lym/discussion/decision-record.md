## Goal

```markdown
## Package

`internal/reedengine` (tier2 32-45 s) and `internal/reedcli` (tier2 37-41 s); target 15 s each.
Real tmux tests of 15-22 s each: `TestOwnWindow_RealTmux`, `TestWindowOrder_RealTmux`, `TestWatchdogDaemon`, `TestSmokeLifecycle`.
Keep one tmux test per behaviour tmux alone can show, and test the window decisions without tmux.

## Aim

The operator wants fast tests: a task's gate of two minutes is far too slow (operator, 2026-12-05).
`internal/fabricengine` went from about 2 min to under 20 s at tier1 by the rewrite in `docs/research/speed/fabric-engine-redesign-2026-12.md`;
do the same here, as `docs/research/speed/test-time-remeasure-2026-12-06/report.md` ranks it in its section "Packages worth a fabricengine-style rewrite".

## How

- Move the package's decisions into code that does no I/O and test them as table rows at tier0.
- Keep few broad tests over one shared rig for what only a live rig shows; the operator wants few broad tests, never every corner one by one.
- Keep every behaviour the old tests pinned covered, at the cheapest tier that can show it.
- Measure before and after with `lym gate test --wait --no-carry --host local --tier <n> ./<pkg> -- -count=1 -v`, two runs each, and give both in the change description.

## Measurement calls (orch, 2026-12-06)

Granted without asking: one at a time in the foreground, all with `--host local` and `-count=1`, over this task's packages:
two runs per tier the package has on the base before any edit, a correctness pass per tier after the rewrite with at most 3 fix rounds re-running only the failing tier, and two runs per tier on the final commit.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - reedcli-tier2-time-target (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
