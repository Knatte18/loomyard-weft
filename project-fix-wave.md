# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-04 07:23 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing lock: no full rerun on a repeat failure, pattern tests before Finalize** | [`landing-lock-rerun-waste`](design-landing-lock-rerun-waste.md) | darn · solid | landing · Finalize | neve | `B [2]` | 12h<br>12h | landing, gate, pattern |
| T4 | **Verify gate comment lint: dirty-tree check first, fixer told the lint verb** | [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md) | darn · solid | landing · Finalize | neve | `A [1]` | 13h<br>12h | loom, lint, gate |
| T11 | **Agents file no notes asking to record a case later**<br>• A rebuilt stand-in stays; no note waits on a live session to record it | [`no-record-later-notes`](design-no-record-later-notes.md) | darn · light | landing · Finalize | neve | `B [2]` | 31m<br>31m | pattern, docs |
| T12 | **Finalize gate tier runs never reach the farm**<br>• farmBar keeps landing verify local with no line; find the bar and log it | [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md) | darn | Darn-Write | neve | `B [2]` | 4m<br>4m | gate, farm, landing |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Waiting runs pre-verify their landing on the farm** | [`landing-farm-preverify`](design-landing-farm-preverify.md) | darn · solid | T2<br>T12 |  |  | 12h<br>4m | landing, farm, gate |

## Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **gatecli farm tests share one started farm**<br>• Six farm tests cost ~425 s of tier2 test time | [`gatecli-farm-tests-cost`](design-gatecli-farm-tests-cost.md) | darn | T12 |  |  | 0m<br>0m | gate, farm, testkit |
| T3 | `draft` **fabriccli and hubreconcile tests clone one shared hub**<br>• Clone scenarios cost 30–47 s each in tier2 | [`clone-tests-shared-hub`](design-clone-tests-shared-hub.md) | darn |  |  |  | 0m<br>0m | fabric, testkit |
