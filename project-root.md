# P0 Root: entries under no project

Rendered 2026-12-03 16:03 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **on** · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **auto** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **A window opened with placement next stays on the active desktop** | [`kwin-window-not-placed`](design-kwin-window-not-placed.md) | darn | landing · Finalize | neve | `B [2]` | 2h<br>1h | reed, termwindow |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm, home LAN and away, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 6h<br>5h | farm |
| R4 |  | **Antigravity CLI engine spike**<br>• Hands-on spike of agy in a tmux pane: screens, hooks, transcript, login | [`antigravity-engine-spike`](design-antigravity-engine-spike.md) |  | 2w<br>1h | shuttle |

## Bugs (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Seed-Child still replaces local overrides of modules the run settings name**<br>• A local override set while a run starts is lost for loom and any module its run settings name | [`seedchild-named-module-overrides`](design-seedchild-named-module-overrides.md) | T18 |  | 21m<br>21m | batten, config |
| B2 |  | **gate test --host farm stays local for a shared_build tier with no notice**<br>• A --host farm call on a shared_build tier runs locally and says nothing | [`farm-host-silent-local`](design-farm-host-silent-local.md) |  |  | 6m<br>6m | gate, farm |

## Enhancements (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Record area cgroup cases from a booted area** | [`area-scope-recordings`](design-area-scope-recordings.md) | T14 |  | 1d<br>1d | testkit |
| E2 |  | **Issue-read tests run against real GitHub** | [`intake-github-real-reads`](design-intake-github-real-reads.md) |  |  | 8h<br>7h | board, testkit |
| E3 |  | **Replace the rebuilt usage-limit corpus with a recorded turn end**<br>• The usage-limit turn-end corpus has hand-rebuilt hook lines; swap in a real recording when one occurs | [`usage-limit-corpus-real`](design-usage-limit-corpus-real.md) |  |  | 7h<br>7h | claude |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **A later launch in a run waits for account room** | [`launch-waits-account-room`](design-launch-waits-account-room.md) |  | 8h<br>8h | claude, shuttle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T3 | **Hub event record pushes local config values to Bolt**<br>• Config events copy machine and local layer values into the pushed Bolt record | [`event-record-local-config-values`](design-event-record-local-config-values.md) |  | 1h<br>49m | config, report |
