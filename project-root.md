# P0 Root: entries under no project

Rendered 2026-12-10 08:29 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Prune a Sketch raddle store from Bolt once every entry it filed is done** | [`raddle-store-prune`](design-raddle-store-prune.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 37m<br>37m | board, report |
| T3 | **Shorten the orch role main file, moving rare events to side files**<br>• Count which orch-role sections orchs used last week, then move rare-event sections to role side files and cut repetition. | [`orch-role-trim`](design-orch-role-trim.md) | darn · solid | Darn-Write | neve | `A [1]` | 21h<br>21h | orch, docs |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Render heddle into one Bolt file per target, HEDDLE.md an index** | [`heddle-files-per-target`](design-heddle-files-per-target.md) | darn · light |  | 1 |  | 41m<br>38m | heddle |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3d<br>2d | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **TestRunBuild/AFailedBuildIsNotRerun fails under load on a 200 ms build bound**<br>• A tier0 test of internal/gatecli gives a real shell build 200 ms and reads a timeout on a loaded machine. | [`runbuild-test-200ms-bound`](design-runbuild-test-200ms-bound.md) |  | 1m<br>1m | gate, testkit |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Check ranks 3 and 9 of the setup-context study in one launch** | [`setup-context-cu-followup-303c9b`](design-setup-context-cu-followup-303c9b.md) |  | 1h<br>1h | claude, shuttle |
| E4 |  | **Replace heddle per-machine operator layer with one shared layer for every hub** | [`heddle-shared-operator-layer`](design-heddle-shared-operator-layer.md) |  | 38m<br>38m | heddle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>2d | gate |
| E7 |  | **Tier-0 purity guard still forces a refused RunGit call into tier 1** | [`tier0-refused-rungit`](design-tier0-refused-rungit.md) |  | 3m<br>3m | pattern, gate, git |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **Deep analysis of why gatecli, loomcli and cmd/lym tests stay slow**<br>• Research only: where the time goes, why earlier cuts failed, and a fabric-style redesign per package<br>• `darn: writer fable[high]` | [`test-speed-deep-analysis`](design-test-speed-deep-analysis.md) |  | 46m<br>46m | gate, loom, testkit |
