# P1 Faster gates: measure where test time goes, then cut or restructure the heavy packages

Rendered 2026-11-28 20:47 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-speed`](design-test-speed.md) · Age 1d · Owner `neve`

## Aim (operator, 2026-11-27)

Gates are too slow. Measure, package by package, where tier0 and tier1 time goes, then cut or restructure the packages that cost the most, as the fabric-core project does for fabric.

The measurement task comes first; each cut or restructure is filed from its report.
A survey from 2026-11-16 ran under coverage and overstates every time, so it is not used.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **boardengine and pairteardown tests stop waiting out the real push backoff** | [`push-backoff-test-sleeps`](design-push-backoff-test-sleeps.md) | darn · light | starting · Worktree-Create | neve | 2h<br>2h | testkit, board, landing |

## Ready (1)

| # | Task | Slug | Recipe | After | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| T2 | **A gate call skips a tier already green on the same tree, tier and scope** | [`gate-reuse-green-tree`](design-gate-reuse-green-tree.md) | darn · light |  | 2h<br>2h | gate, landing |
