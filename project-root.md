# P0 Root: entries under no project

Rendered 2026-12-06 16:01 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Dead code: boardengine.planHoldWrite is reached by no main**<br>• TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain names planHoldWrite as unreachable. | [`planholdwrite-dead-code`](design-planholdwrite-dead-code.md) | darn · light | landing · Finalize | neve | `B [2]` | 11m<br>11m | board, testkit |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light | T17 |  |  | 1h<br>40m | farm, gate |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4h<br>4h | codex, claude |
| R3 |  | **Measure lym's tmux polling against tmux control mode events**<br>• How often lym asks tmux and reads panes, and whether a control-mode client would replace it | [`tmux-control-mode-probe`](design-tmux-control-mode-probe.md) |  | 2m<br>0m | reed, process |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) |  | 2h<br>1h | shuttle, orch |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Decision for ts-reed: Accept internal/reedcli tier2 against the 15 s target as it stands, with no further test cuts. The fixer re-runs the board entry's granted two tier2 runs per package on the final commit (lym gate test --wait --no-carry --host local --tier 2 ./internal/reedcli -- -count=1 -v, and the same for ./internal/reedengine, one at a time in the foreground), replaces the description's tier2 figures that predate the review round with them and their load averages, and states that the reedcli target was accepted on its light-load run because its times follow machine load.** | [`ts-reed-ruling-6fdacb`](design-ts-reed-ruling-6fdacb.md) |  | 31m<br>31m |  |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 4h<br>41m | gate, farm, quarry |
