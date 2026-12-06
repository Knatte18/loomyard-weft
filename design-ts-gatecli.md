# Fast tests for internal/gatecli

`ts-gatecli` · Task · enhancement, gate, farm

Depends on: [`gate-call-fixed-cost`](design-gate-call-fixed-cost.md), [`python-real-pytest`](design-python-real-pytest.md)

## Package

`internal/gatecli`: tier1 50-127 s, tier2 101-144 s; target 20 s tier1, 30 s tier2. 196 tests, 76 builder calls.
Farm decisions go in a package that does no I/O, tested as table rows at tier0, and one live farm is shared by the tests that need it.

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