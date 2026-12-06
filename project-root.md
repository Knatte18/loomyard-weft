# P0 Root: entries under no project

Rendered 2026-12-06 15:50 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light | T17 |  |  | 1h<br>29m | farm, gate |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4h<br>4h | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) |  | 1h<br>1h | shuttle, orch |

## Enhancements (6)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for ts-loomcli: Accept the measured after-figures (tier1 30.9 s and 49.3 s, tier2 53.2 s and 47.6 s) as the task's result. The missed 15 s tier1 and 30 s tier2 targets are an accepted gap and leave the fixer no work.** | [`ts-loomcli-ruling-aea04b`](design-ts-loomcli-ruling-aea04b.md) |  | 28m<br>28m |  |
| E2 |  | **Decision for ts-hubreconcile: Accept the missed 5 s tier1 target and make no further speed cut in this task; the fixer runs `lym gate test --wait --no-carry --host local --tier <n> ./internal/hubreconcile -- -count=1 -v` twice for tier 0 and twice for tier 1 on the final commit, one at a time in the foreground, replaces the change description's After rows and the Slowest tier1 test row with those runs, and keeps the note that the 5 s target is not met and what its floor is.** | [`ts-hubreconcile-ruling-4da8d0`](design-ts-hubreconcile-ruling-4da8d0.md) |  | 24m<br>24m |  |
| E3 |  | **Decision for ts-reed: Accept internal/reedcli tier2 against the 15 s target as it stands, with no further test cuts. The fixer re-runs the board entry's granted two tier2 runs per package on the final commit (lym gate test --wait --no-carry --host local --tier 2 ./internal/reedcli -- -count=1 -v, and the same for ./internal/reedengine, one at a time in the foreground), replaces the description's tier2 figures that predate the review round with them and their load averages, and states that the reedcli target was accepted on its light-load run because its times follow machine load.** | [`ts-reed-ruling-6fdacb`](design-ts-reed-ruling-6fdacb.md) |  | 19m<br>19m |  |
| E4 |  | **Decision for ts-loomcli: Accept the measured after-figures (tier1 30.9 s and 49.3 s, tier2 53.2 s and 47.6 s) as the task's result; the missed 15 s tier1 and 30 s tier2 targets are an accepted gap and leave the fixer no work.** | [`ts-loomcli-ruling-b18aaa`](design-ts-loomcli-ruling-b18aaa.md) |  | 17m<br>17m |  |
| E5 |  | **Decision for ts-scenario-splits: Keep the three per-test hubs and tmux servers in internal/pairteardown's tier2 tests; "one shared rig" is read as one rig shared by each broad test's steps, and the parallelism serves the speed aim.** | [`ts-scenario-spli-ruling-06ae53`](design-ts-scenario-spli-ruling-06ae53.md) |  | 13m<br>13m |  |
| E6 |  | **Dead code: boardengine.planHoldWrite is reached by no main**<br>• TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain names planHoldWrite as unreachable. | [`planholdwrite-dead-code`](design-planholdwrite-dead-code.md) |  | 0m<br>0m | board, testkit |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 4h<br>30m | gate, farm, quarry |
