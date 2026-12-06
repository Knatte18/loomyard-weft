# P0 Root: entries under no project

Rendered 2026-12-06 12:19 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **4** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Measure every package's test time again, tier2 included, and rank the packages to rewrite** | [`test-time-remeasure`](design-test-time-remeasure.md) | darn · research | Darn-Write | neve | `B [2]` | 1h<br>1h | gate, testkit |
| T9 | **Tune the raddle stencil from the splits raddle has made**<br>• raddle is not good enough alone; tune its stencil first, the review seat waits<br>• `darn: writer opus[high]` | [`raddle-stencil-tune`](design-raddle-stencil-tune.md) | darn · research | Darn-Write | neve | `B [2]` | 16h<br>45m | loom, stencil |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Remove or call hubevents.WebLogFilePath: no main reaches it** | [`web-log-file-path-dead`](design-web-log-file-path-dead.md) | darn · speed |  |  |  | 0m<br>0m | logger |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 1h<br>1h | codex, claude |
| R2 |  | **Trial: farm run time over the guest network against the home LAN**<br>• Two tier runs on the Septim farm from Neve over Tailscale, home Wi-Fi and phone hotspot, comparing transfer and wall time | [`septim-farm-trial`](design-septim-farm-trial.md) |  | 3d<br>19h | farm |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **lym takes an account usage reading itself when admission needs a fresh one** | [`account-reading-self-taken`](design-account-reading-self-taken.md) |  | 3h<br>3h | claude |
| E3 |  | **Decision for area-switch-ease: Option (a): from a host shell over an area hub, allow only a plain `lym config area --set enabled=true\|false` (no --layer, --unset, --print, --resolved, editor or reconcile). Write the area module's board file through areaengine.OpenBeneath, following no link under the hub, and run no git commit or push from outside the area, leaving the commit to the next board sync. Refuse every other form with a way forward. Add a test that pins the refusal and the no-git write.** | [`area-switch-ease-ruling-4ae4b2`](design-area-switch-ease-ruling-4ae4b2.md) |  | 56m<br>4m |  |

## Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | T5 |  | 39m<br>38m | gate, farm, quarry |
