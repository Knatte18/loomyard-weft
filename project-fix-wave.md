# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 18:52 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (10)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Gate names the farm host and keeps missing-tool skips off green** | [`gate-findings-name-farm-host`](design-gate-findings-name-farm-host.md) | darn · solid | landing · Finalize | neve | `A [1]` | 59m<br>58m | gate, farm, dotnet, loom |
| T4 | **Verify gate comment lint: dirty-tree check first, fixer told the lint verb** | [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 59m<br>26m | loom, lint, gate |
| T8 | **The --host farm stays-local notice: claim matches code, line tested** | [`stays-local-claim-and-test`](design-stays-local-claim-and-test.md) | darn · light | landing · Finalize | neve | `A [1]` | 37m<br>26m | gate, farm |
| T10 | **Flaky: shuttleengine concurrent sends beside a gated re-prompt** | [`flake-shuttle-concurrent-sends`](design-flake-shuttle-concurrent-sends.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 37m<br>26m | shuttle |
| T11 | **Flaky: loomcli RecordSeedStuck resume runs Discussion (Tapestry)** | [`flake-loomcli-recordseed-stuck`](design-flake-loomcli-recordseed-stuck.md) | darn · light | landing · Finalize | neve | `A [1]` | 37m<br>26m | loom |
| T12 | **beam status -vv reads the dobby's saved listing, so it measures nothing about run listing** | [`beam-status-vv-saved-listing`](design-beam-status-vv-saved-listing.md) | darn · light | Darn-Write | neve | `A [1]` | 59m<br>28m | dobby, cli |
| T13 | **A run claim blocks when another run start holds the board lock** | [`claim-push-lock-blocks-start`](design-claim-push-lock-blocks-start.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 59m<br>28m | batten, board |
| T15 | **A tmux recording run without --host local fails with a misleading no-such-file error** | [`tmux-record-host-local`](design-tmux-record-host-local.md) | darn · light | Code-Bouncer | neve | `B [2]` | 1h<br>28m | testkit, gate, farm |
| T18 | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 11h<br>15m | board, testkit |
| T19 | **A plain worktree tier run can be placed on the farm** | [`farmbar-plain-worktree`](design-farmbar-plain-worktree.md) | darn · light | starting · Seed-IDE | neve |  | 20m<br>15m | gate, farm |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **Admission spends a five-hour window from its start** | [`pacing-front-load-window`](design-pacing-front-load-window.md) | darn · solid |  | 1 |  | 0m<br>0m | claude |
