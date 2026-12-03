# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 20:00 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing lock: no full rerun on a repeat failure, pattern tests before Finalize** | [`landing-lock-rerun-waste`](design-landing-lock-rerun-waste.md) | darn · solid | starting · Worktree-Create | neve |  | 40m<br>40m | landing, gate, pattern |
| T4 | **Verify gate comment lint: dirty-tree check first, fixer told the lint verb** | [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md) | darn · solid | landing · Finalize | neve | `B [2]` | 2h<br>1h | loom, lint, gate |
| T12 | **beam status -vv reads the dobby's saved listing, so it measures nothing about run listing** | [`beam-status-vv-saved-listing`](design-beam-status-vv-saved-listing.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>1h | dobby, cli |
| T20 | **Admission spends a five-hour window from its start** | [`pacing-front-load-window`](design-pacing-front-load-window.md) | darn · solid | landing · Finalize | neve | `A [1]` | 1h<br>1h | claude |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests fails on the upkeep gate**<br>• Test wants the run on farm neve but the gate reran it locally after a dotnet-missing skip | [`umask077-farm-test-host-check`](design-umask077-farm-test-host-check.md) | darn · light |  | 1 |  | 8m<br>8m | farm, gate, dotnet |
| T10 | **Flaky: loomcli smoke status strand across driver seeds** | [`flake-loomcli-smoke-status`](design-flake-loomcli-smoke-status.md) | darn · light |  | 2 |  | 1m<br>1m | loom |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Waiting runs pre-verify their landing on the farm** | [`landing-farm-preverify`](design-landing-farm-preverify.md) | darn · solid | T2 |  |  | 37m<br>37m | landing, farm, gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T8 | **The --host farm stays-local notice: claim matches code, line tested** | [`stays-local-claim-and-test`](design-stays-local-claim-and-test.md) |  | 1h<br>1h | gate, farm |
