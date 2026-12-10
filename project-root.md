# P0 Root: entries under no project

Rendered 2026-12-10 07:27 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Render the orch whole system prompt into a file in Bolt**<br>• lym renders the orch prompt (role, glossary, orch-prompt heddle entries) beside HEDDLE.md in Bolt, for the operator to read. | [`orch-prompt-in-bolt`](design-orch-prompt-in-bolt.md) | darn · light | Darn-Write | neve | `B [2]` | 20h<br>20h | orch, heddle |
| T2 | **Cut a run session setup context per the setup-context study**<br>• Make the setup-context study ranked cuts 2-4 and 6-12, keeping the one-tool-set rule. | [`setup-context-cuts`](design-setup-context-cuts.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 21h<br>21h | shuttle, stencil, heddle, burler, claude |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Shorten the orch role main file, moving rare events to side files**<br>• Count which orch-role sections orchs used last week, then move rare-event sections to role side files and cut repetition. | [`orch-role-trim`](design-orch-role-trim.md) | darn · solid | T1 |  |  | 20h<br>20h | orch, docs |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 3d<br>2d | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Tier-0 purity guard flags gitexec.RunGit as a raw gitexec.Run substring** | [`purity-guard-matches-runget`](design-purity-guard-matches-runget.md) |  | 20h<br>20h | gate, testkit |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt**<br>• lym sets TENTER_CONFIG_DIR at each tenter start to one shared _tenter/ directory in the hub Bolt checkout; standalone tenter falls back to _tenter/ at the git root of its start directory. | [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md) |  | 22h<br>20h | shuttle, config |
| E3 |  | **Check ranks 3 and 9 of the setup-context study in one launch** | [`setup-context-cu-followup-303c9b`](design-setup-context-cu-followup-303c9b.md) |  | 0m<br>0m | claude, shuttle |
| E4 |  | **Decide whether run worktrees drop the nicknames heddle entry** | [`setup-context-cu-followup-3e965b`](design-setup-context-cu-followup-3e965b.md) |  | 0m<br>0m | heddle |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 2d<br>2d | gate |
