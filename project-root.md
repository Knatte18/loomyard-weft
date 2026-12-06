# P0 Root: entries under no project

Rendered 2026-12-06 15:11 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light |  | 2 |  | 1h<br>59m | farm, gate |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3h<br>3h | codex, claude |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>22h | farm |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) |  | 1h<br>1h | shuttle, orch |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for ts-beamcli: In scope. The board entry's first How point asks for it, so the fixer builds it. The fixer names each decision the remaining tier1 tests drive that no tier0 row covers. Each one either moves into an I/O-free function in internal/beamcli, with rows in that package's tier0 table test, or the summary names why it needs a live rig. The summary's "tier0 layer was left as it is" bullet is replaced to match.** | [`ts-beamcli-ruling-8ce21e`](design-ts-beamcli-ruling-8ce21e.md) |  | 19m<br>19m |  |
| E2 |  | **Decision for ts-battencli: In scope: the fixer splits HubSlots' leave-out rules (dobbyreads.go:170-203) into a pure function over the facts already read about each run (entry, state, lock, owner, parked judgment), pins them as tier0 table rows, and moves to tier0 any other hub-backed row whose assertions such a function carries. It runs no measurement call beyond the record's spent grants. The change description keeps its measured figures and states plainly that the 10 s tier1 target is not met.** | [`ts-battencli-ruling-294d31`](design-ts-battencli-ruling-294d31.md) |  | 10m<br>10m |  |
| E3 |  | **Decision for python-gate-plans: Accept the gap: no recorded JUnit file covers junitNamesTest's class, parametrized-id and other-module matching in this task, since recording one needs a real pytest run that lym sessions refuse.** | [`python-gate-plan-ruling-cf51e3`](design-python-gate-plan-ruling-cf51e3.md) |  | 2h<br>2h |  |

## Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | T5 |  | 3h<br>3h | gate, farm, quarry |
| F2 |  | **Tier1 farm test for a python hub: uv-managed CPython, a local wheel index and JUnit counts** | [`python-farm-roundtrip-test`](design-python-farm-roundtrip-test.md) | T5 |  | 1h<br>1h | farm, gate |
