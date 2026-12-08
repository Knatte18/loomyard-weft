# P0 Root: entries under no project

Rendered 2026-12-08 12:55 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Skip a narrowed .NET tier whose filter selects none of the closure's classes** | [`finalize-gate-sc-followup-6043ca`](design-finalize-gate-sc-followup-6043ca.md) | darn · light | Darn-Write | neve | `A [1]` | 58m<br>58m | gate, dotnet, landing |
| T2 | **Compact the hub repositories: prune old local archive tags and repack under live sessions** | [`git-repo-compaction`](design-git-repo-compaction.md) | darn · solid | Darn-Write | neve | `A [1]` | 7m<br>7m | fabric |
| T5 | **Window placement: count from the parent orch window, open in the background** | [`kwin-anchor-prime-window`](design-kwin-anchor-prime-window.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 46m<br>40m | desktop, reed |

## Research (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  |  | 2d<br>20h | codex, claude |
| R3 |  | **Measure both hub stores after the first daily compaction**<br>• Record object counts, pack counts and sizes of both stores once the landed lym has compacted them | [`compaction-after-figures`](design-compaction-after-figures.md) | T2 |  | 0m<br>0m |  |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 17h<br>17h | gate |
