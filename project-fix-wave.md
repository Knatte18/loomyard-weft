# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 19:23 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (11)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Gate names the farm host and keeps missing-tool skips off green** | [`gate-findings-name-farm-host`](design-gate-findings-name-farm-host.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | gate, farm, dotnet, loom |
| T4 | **Verify gate comment lint: dirty-tree check first, fixer told the lint verb** | [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>56m | loom, lint, gate |
| T8 | **The --host farm stays-local notice: claim matches code, line tested** | [`stays-local-claim-and-test`](design-stays-local-claim-and-test.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>56m | gate, farm |
| T10 | **Flaky: shuttleengine concurrent sends beside a gated re-prompt** | [`flake-shuttle-concurrent-sends`](design-flake-shuttle-concurrent-sends.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>56m | shuttle |
| T11 | **Flaky: loomcli RecordSeedStuck resume runs Discussion (Tapestry)** | [`flake-loomcli-recordseed-stuck`](design-flake-loomcli-recordseed-stuck.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>56m | loom |
| T12 | **beam status -vv reads the dobby's saved listing, so it measures nothing about run listing** | [`beam-status-vv-saved-listing`](design-beam-status-vv-saved-listing.md) | darn · light | landing · Finalize | neve | `A [1]` | 1h<br>59m | dobby, cli |
| T13 | **A run claim blocks when another run start holds the board lock** | [`claim-push-lock-blocks-start`](design-claim-push-lock-blocks-start.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>59m | batten, board |
| T15 | **A tmux recording run without --host local fails with a misleading no-such-file error** | [`tmux-record-host-local`](design-tmux-record-host-local.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>59m | testkit, gate, farm |
| T18 | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) | darn · solid | landing · Finalize | neve | `A [1]` | 12h<br>46m | board, testkit |
| T19 | **A plain worktree tier run can be placed on the farm** | [`farmbar-plain-worktree`](design-farmbar-plain-worktree.md) | darn · light | landing · Finalize | neve | `A [1]` | 51m<br>46m | gate, farm |
| T20 | **Admission spends a five-hour window from its start** | [`pacing-front-load-window`](design-pacing-front-load-window.md) | darn · solid | landing · Finalize | neve | `A [1]` | 30m<br>30m | claude |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Landing lock: no full rerun on a repeat failure, pattern tests before Finalize** | [`landing-lock-rerun-waste`](design-landing-lock-rerun-waste.md) | darn · solid |  | 1 |  | 3m<br>3m | landing, gate, pattern |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Waiting runs pre-verify their landing on the farm** | [`landing-farm-preverify`](design-landing-farm-preverify.md) | darn · solid | T2 |  |  | 0m<br>0m | landing, farm, gate |
