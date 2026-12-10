# P0 Root: entries under no project

Rendered 2026-12-10 07:56 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Deep analysis of why gatecli, loomcli and cmd/lym tests stay slow**<br>• Research only: where the time goes, why earlier cuts failed, and a fabric-style redesign per package<br>• `darn: writer fable[high]` | [`test-speed-deep-analysis`](design-test-speed-deep-analysis.md) | darn · research | Darn-Write | neve | `A [1]` | 13m<br>13m | gate, loom, testkit |
| T5 | **Tier-0 purity guard flags gitexec.RunGit as a raw gitexec.Run substring** | [`purity-guard-matches-runget`](design-purity-guard-matches-runget.md) | darn · light | Darn-Write | neve | `A [1]` | 21h<br>21h | gate, testkit |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Prune a Sketch raddle store from Bolt once every entry it filed is done** | [`raddle-store-prune`](design-raddle-store-prune.md) | darn · light |  | 2 |  | 4m<br>4m | board, report |
| T3 | **Shorten the orch role main file, moving rare events to side files**<br>• Count which orch-role sections orchs used last week, then move rare-event sections to role side files and cut repetition. | [`orch-role-trim`](design-orch-role-trim.md) | darn · solid |  | 1 |  | 20h<br>20h | orch, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3d<br>2d | codex, claude |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Check ranks 3 and 9 of the setup-context study in one launch** | [`setup-context-cu-followup-303c9b`](design-setup-context-cu-followup-303c9b.md) |  | 29m<br>29m | claude, shuttle |
| E4 |  | **Replace heddle per-machine operator layer with one shared layer for every hub** | [`heddle-shared-operator-layer`](design-heddle-shared-operator-layer.md) |  | 5m<br>5m | heddle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>2d | gate |
| E7 |  | **Render heddle into one Bolt file per target, HEDDLE.md an index** | [`heddle-files-per-target`](design-heddle-files-per-target.md) |  | 8m<br>5m | heddle |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Render the orch whole system prompt into a file in Bolt**<br>• lym renders the orch prompt (role, glossary, orch-prompt heddle entries) beside HEDDLE.md in Bolt, for the operator to read. | [`orch-prompt-in-bolt`](design-orch-prompt-in-bolt.md) |  | 20h<br>20h | orch, heddle |
