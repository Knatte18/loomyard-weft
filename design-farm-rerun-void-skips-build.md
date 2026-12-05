# Farm: a refused build rerun turns void after the build, and two hubs replace each other's farm server

`farm-rerun-void-skips-build` · Task · bug, farm, gate

Depends on: [`python-scoper`](design-python-scoper.md), [`pytest-counter`](design-pytest-counter.md), [`python-red-first`](design-python-red-first.md), [`python-farm-toolchain`](design-python-farm-toolchain.md), [`python-farm-deps`](design-python-farm-deps.md), [`python-plan-glyphs`](design-python-plan-glyphs.md), [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md), [`farm-build-store-timing`](design-farm-build-store-timing.md)

## Seen (budget-finding-farm-draining, Code-Review round 2, seen but not raised)

### A build refusal rerun turns void after the build

`rerunOnLocalSlots` turns a build refusal into a void cause after `runBuild` has set `buildDone`.
A later `SharedBuild` tier would then run without the build instead of being reported blocked.
The reviewer's reading, not re-checked.

### Two hubs replace each other's farm server

Two hubs paired with one farm machine under different `gate.farm.slots` values replace each other's farm server on each explicit `lym gate farm start` or `pair`.

## Idea

- Confirm the rerun path with a test; when it holds, keep `buildDone` unset on a refused build, or report the later tier blocked.
- Keep one server per farm machine whose slot count does not flip between hubs, such as the machine layer's value or the larger one, and say in `pair` output which value holds.
