# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-04 07:19 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing lock: no full rerun on a repeat failure, pattern tests before Finalize** | [`landing-lock-rerun-waste`](design-landing-lock-rerun-waste.md) | darn · solid | landing · Finalize | neve | `B [2]` | 11h<br>11h | landing, gate, pattern |
| T4 | **Verify gate comment lint: dirty-tree check first, fixer told the lint verb** | [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md) | darn · solid | landing · Finalize | neve | `A [1]` | 13h<br>12h | loom, lint, gate |
| T11 | **Agents file no notes asking to record a case later**<br>• A rebuilt stand-in stays; no note waits on a live session to record it | [`no-record-later-notes`](design-no-record-later-notes.md) | darn · light | landing · Finalize | neve | `B [2]` | 27m<br>27m | pattern, docs |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Finalize gate tier runs never reach the farm**<br>• farmBar keeps landing verify local with no line; find the bar and log it | [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md) | darn |  | 1 |  | 0m<br>0m | gate, farm, landing |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Waiting runs pre-verify their landing on the farm** | [`landing-farm-preverify`](design-landing-farm-preverify.md) | darn · solid | T2<br>T12 |  |  | 11h<br>0m | landing, farm, gate |

## Done (2)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests fails on the upkeep gate**<br>• Test wants the run on farm neve but the gate reran it locally after a dotnet-missing skip | [`umask077-farm-test-host-check`](design-umask077-farm-test-host-check.md) |  | 11h<br>11h | farm, gate, dotnet |
| T10 | **Flaky: loomcli smoke status strand across driver seeds** | [`flake-loomcli-smoke-status`](design-flake-loomcli-smoke-status.md) |  | 11h<br>11h | loom |
