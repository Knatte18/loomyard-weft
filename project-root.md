# P0 Root: entries under no project

Rendered 2026-12-03 18:08 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Seed-Child still replaces local overrides of modules the run settings name**<br>• A local override set while a run starts is lost for loom and any module its run settings name | [`seedchild-named-module-overrides`](design-seedchild-named-module-overrides.md) | darn | landing · Finalize | neve | `A [1]` | 2h<br>15m | batten, config |
| T2 | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) | darn | Code-Burler-Review | neve | `A [1]` | 10h<br>15m | claude, shuttle |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 8h<br>7h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>4h | shuttle |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A tmux recording run without --host local fails with a misleading no-such-file error** | [`tmux-record-host-local`](design-tmux-record-host-local.md) |  | 15m<br>15m | testkit, gate, farm |
| B4 |  | **beam status -vv reads the dobby's saved listing, so it measures nothing about run listing** | [`beam-status-vv-saved-listing`](design-beam-status-vv-saved-listing.md) |  | 15m<br>15m | dobby, cli |
| B8 |  | **A run claim blocks when another run start holds the board lock** | [`claim-push-lock-blocks-start`](design-claim-push-lock-blocks-start.md) |  | 15m<br>15m | batten, board |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 2d<br>2d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 10h<br>9h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 9h<br>9h | claude |
