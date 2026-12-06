# P0 Root: entries under no project

Rendered 2026-12-06 16:06 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) | darn · light | starting · Worktree-Create | neve |  | 2h<br>2h | shuttle, orch |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light | Darn-Write | neve | `B [2]` | 2h<br>45m | farm, gate |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Code-review fix instructions cite per-test times that gate logs and remeasure report do not hold** | [`review-cites-missing-test-times`](design-review-cites-missing-test-times.md) | darn · light |  | 1 |  | 0m<br>0m | burler, gate |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4h<br>4h | codex, claude |
| R3 |  | **Measure lym's tmux polling against tmux control mode events**<br>• How often lym asks tmux and reads panes, and whether a control-mode client would replace it | [`tmux-control-mode-probe`](design-tmux-control-mode-probe.md) |  | 7m<br>5m | reed, process |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 4h<br>46m | gate, farm, quarry |
