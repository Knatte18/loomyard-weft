# P0 Root: entries under no project

Rendered 2026-12-11 07:40 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Record a window moved by hand as its new home**<br>• Read where the hub windows stand now and then, so a window the operator moved opens there at the next start | [`window-home-follows-move`](design-window-home-follows-move.md) | darn · solid | starting · Worktree-Create | neve |  | 21m<br>0m | termwindow, dobby |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |
| R3 |  | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) |  | 15h<br>15h |  |

## Bugs (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B4 |  | **The gate prebuilt store prunes a binary a live gate run still uses** | [`prebuilt-prune-live`](design-prebuilt-prune-live.md) |  | 57m<br>1m | gate, landing |
| B5 |  | **The sync field counts from the last empty ledger, not the oldest unpushed work**<br>• Board pushes succeed but the board ledger entry never clears while runs go, so sync shows a day | [`sync-field-never-clears`](design-sync-field-never-clears.md) |  | 18m<br>18m | fabric, cli |
| B6 |  | **Finalize: the spent halt names parent merges and later commits as fixer commits** | [`finalize-spent-fixer-range`](design-finalize-spent-fixer-range.md) |  | 1m<br>1m | landing |
| B7 |  | **halt note: a repeated halt shows only the first halt's history entry** | [`halt-note-repeat-history`](design-halt-note-repeat-history.md) |  | 1m<br>1m | friction, loom |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E5 |  | **Ship the gitignore-or-exclude rule to every hub**<br>• Build-tool ignores go in .gitignore, anything showing lym was used goes in info/exclude | [`heddle-ignore-vs-exclude`](design-heddle-ignore-vs-exclude.md) |  | 6m<br>6m | heddle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>22h | gate |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **Trial a darn run on a TypeScript sandbox hub**<br>• Find what lym lacks for Node and TypeScript hubs by running one task on a small TS repository | [`typescript-hub-trial`](design-typescript-hub-trial.md) |  | 10m<br>6m | gate |
