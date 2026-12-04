# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-04 08:22 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **fabriccli and hubreconcile tests clone one shared hub**<br>• Clone scenarios cost 30–47 s each in tier2 | [`clone-tests-shared-hub`](design-clone-tests-shared-hub.md) | darn | landing · Finalize | neve | `B [2]` | 58m<br>58m | fabric, testkit |
| T12 | **Finalize gate tier runs never reach the farm**<br>• farmBar keeps landing verify local with no line; find the bar and log it | [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md) | darn | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | gate, farm, landing |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **gatecli farm tests share one started farm**<br>• Six farm tests cost ~425 s of tier2 test time | [`gatecli-farm-tests-cost`](design-gatecli-farm-tests-cost.md) | darn | T12 |  |  | 58m<br>58m | gate, farm, testkit |
| T21 | **Waiting runs pre-verify their landing on the farm** | [`landing-farm-preverify`](design-landing-farm-preverify.md) | darn · solid | T12 |  |  | 12h<br>1h | landing, farm, gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T2 | **Landing lock: no full rerun on a repeat failure, pattern tests before Finalize** | [`landing-lock-rerun-waste`](design-landing-lock-rerun-waste.md) |  | 13h<br>13h | landing, gate, pattern |
