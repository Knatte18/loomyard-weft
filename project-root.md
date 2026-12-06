# P0 Root: entries under no project

Rendered 2026-12-06 15:25 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light | T17 |  |  | 1h<br>4m | farm, gate |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4h<br>4h | codex, claude |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>22h | farm |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) |  | 1h<br>1h | shuttle, orch |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for ts-loomcli: Accept the measured after-figures (tier1 30.9 s and 49.3 s, tier2 53.2 s and 47.6 s) as the task's result. The missed 15 s tier1 and 30 s tier2 targets are an accepted gap and leave the fixer no work.** | [`ts-loomcli-ruling-aea04b`](design-ts-loomcli-ruling-aea04b.md) |  | 4m<br>4m |  |
| E2 |  | **Decision for ts-hubreconcile: Accept the missed 5 s tier1 target and make no further speed cut in this task; the fixer runs `lym gate test --wait --no-carry --host local --tier <n> ./internal/hubreconcile -- -count=1 -v` twice for tier 0 and twice for tier 1 on the final commit, one at a time in the foreground, replaces the change description's After rows and the Slowest tier1 test row with those runs, and keeps the note that the 5 s target is not met and what its floor is.** | [`ts-hubreconcile-ruling-4da8d0`](design-ts-hubreconcile-ruling-4da8d0.md) |  | 0m<br>0m |  |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 3h<br>5m | gate, farm, quarry |
