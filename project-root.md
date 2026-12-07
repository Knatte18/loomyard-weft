# P0 Root: entries under no project

Rendered 2026-12-07 10:35 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **4** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Push a paused run and alarm the orch when a hub owes origin too long**<br>• A paused run kept committing with no push for hours, and nothing told the orch | [`paused-run-commits-unpushed`](design-paused-run-commits-unpushed.md) | darn · solid | landing · Finalize | neve | `B [2]` | 1h<br>1h | fabric, tender, dobby |
| T11 | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | motif | Discussion-Write | neve | `B [2]` | 22h<br>55m | gate, farm, quarry |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Overrun chase sends a piecer while the run waits on a live gate** | [`overrun-chase-live-gate`](design-overrun-chase-live-gate.md) | darn · light |  | 2 |  | 23m<br>23m | dobby |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **A diverged branch pushes to a rescue branch instead of stopping sync** | [`sync-never-stops`](design-sync-never-stops.md) | darn · solid | T4 |  |  | 25m<br>25m | fabric, tender |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) | darn · light | T6<br>T9 |  |  | 23h<br>2m | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 2h<br>2h | farm, gate |
