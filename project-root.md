# P0 Root: entries under no project

Rendered 2026-12-07 09:24 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **4** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Weft-anchored session: lym verbs want different directories and the prompt does not say which** | [`weft-anchor-verb-dirs`](design-weft-anchor-verb-dirs.md) | darn · light | Darn-Write | neve | `B [2]` | 25m<br>25m | loom, lint, stencil, cwd |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Push a paused run and alarm the orch when a hub owes origin too long**<br>• A paused run kept committing with no push for hours, and nothing told the orch | [`paused-run-commits-unpushed`](design-paused-run-commits-unpushed.md) | darn · solid |  | 1 |  | 0m<br>0m | fabric, tender, dobby |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **A .NET test run on a test farm crashes the CLR now and then**<br>• Internal CLR error 0x80131506, exit 134, on a warm second farm run of the C# fixture | [`farm-dotnet-clr-crash`](design-farm-dotnet-clr-crash.md) | darn · light | T3 |  |  | 13h<br>59m | farm, dotnet |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 22h<br>22h | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 1h<br>1h | farm, gate |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 21h<br>7m | gate, farm, quarry |
