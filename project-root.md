# P0 Root: entries under no project

Rendered 2026-12-07 12:09 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **4** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Overrun chase sends a piecer while the run waits on a live gate** | [`overrun-chase-live-gate`](design-overrun-chase-live-gate.md) | darn · light | landing · Finalize | neve | `B [2]` | 1h<br>1h | dobby |
| T12 | **A diverged branch pushes to a rescue branch instead of stopping sync** | [`sync-never-stops`](design-sync-never-stops.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | fabric, tender |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Ship a driver profile: research with a Sonnet writer** | [`trial-profile-sonnet-driver`](design-trial-profile-sonnet-driver.md) | darn · light |  | 2 |  | 42m<br>40m | profiles, darn, heddle |
| T18 | **The board README leads a parked entry's title with a parked tag**<br>• Show parked as a code span before the title, as draft is shown | [`readme-parked-tag`](design-readme-parked-tag.md) | darn · speed |  | 3 |  | 0m<br>0m | board |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): Codex is disabled | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) | darn · light | T9 |  |  | 1d<br>1h | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 4h<br>4h | farm, gate |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md)<br>[Sketch](decision-typescript-support.md) |  | 1d<br>53m | gate, farm, quarry |
