# P0 Root: entries under no project

Rendered 2026-12-07 09:59 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **4** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Push a paused run and alarm the orch when a hub owes origin too long**<br>• A paused run kept committing with no push for hours, and nothing told the orch | [`paused-run-commits-unpushed`](design-paused-run-commits-unpushed.md) | darn · solid | Darn-Write | neve | `B [2]` | 34m<br>34m | fabric, tender, dobby |
| T8 | **A .NET test run on a test farm crashes the CLR now and then**<br>• Internal CLR error 0x80131506, exit 134, on a warm second farm run of the C# fixture | [`farm-dotnet-clr-crash`](design-farm-dotnet-clr-crash.md) | darn · light | landing · Finalize | neve | `B [2]` | 13h<br>1h | farm, dotnet |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) | motif |  | 2 |  | 22h<br>19m | gate, farm, quarry |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 22h<br>22h | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Implementer prompt tells the agent to rename Python symbols with rope, but nothing provides rope or says how to run it** | [`python-rename-tool-runnable`](design-python-rename-tool-runnable.md) |  | 0m<br>0m | webster, stencil, profiles |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 2h<br>2h | farm, gate |
