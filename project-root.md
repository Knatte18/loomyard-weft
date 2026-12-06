# P0 Root: entries under no project

Rendered 2026-12-06 14:29 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 5h<br>42m | claude, shuttle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Farm-run tests that call ssh fail: root-owned ssh config reads as foreign-owned in the farm user namespace** | [`farm-ssh-config-owner`](design-farm-ssh-config-owner.md) | darn · light |  | 7 |  | 23m<br>17m | farm, gate |

## Sketches (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| S1 |  | **Full autonomy as a dobby-driven module that acts, spawns cold agents or mails the orch** | [`autonomy-module`](design-autonomy-module.md)<br>[Sketch](decision-autonomy-module.md) |  | 43m<br>0m | dobby, orch, arbiter, creel |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3h<br>3h | codex, claude |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>21h | farm |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **A resumed orch gets every old operator instruction carried over again** | [`orch-resume-carryover`](design-orch-resume-carryover.md) |  | 29m<br>28m | shuttle, orch |

## Enhancements (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for account-reading-self-taken: Keep TestUsageEndpoint_Contract at tier3 and add one sentence to its doc comment saying it takes tier3 because it spends a real Claude login against an undocumented endpoint, so running it is the operator's call, like a desktop session.** | [`account-reading-ruling-bc55c7`](design-account-reading-ruling-bc55c7.md) |  | 21m<br>21m |  |
| E2 |  | **Decision for account-reading-self-taken: Choice (b): TestUsageEndpoint_Contract decodes each registered account's real credentials file and fails when claudeAiOauth.accessToken is not a non-empty string or claudeAiOauth.expiresAt is not a JSON number, skipping only when no account holds the file; loginWithToken's doc comment says its file takes the shape that test checks.** | [`account-reading-ruling-cb4403`](design-account-reading-ruling-cb4403.md) |  | 2m<br>2m |  |
| E3 |  | **Decision for python-gate-plans: Accept the gap: no recorded JUnit file covers junitNamesTest's class, parametrized-id and other-module matching in this task, since recording one needs a real pytest run that lym sessions refuse.** | [`python-gate-plan-ruling-cf51e3`](design-python-gate-plan-ruling-cf51e3.md) |  | 1h<br>1h |  |

## Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | T5 |  | 2h<br>2h | gate, farm, quarry |
| F2 |  | **Tier1 farm test for a python hub: uv-managed CPython, a local wheel index and JUnit counts** | [`python-farm-roundtrip-test`](design-python-farm-roundtrip-test.md) | T5 |  | 40m<br>40m | farm, gate |
