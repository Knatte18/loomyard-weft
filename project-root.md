# P0 Root: entries under no project

Rendered 2026-12-09 07:02 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Remove or call kwinplace Snapshot.hasDesktop**<br>• Snapshot.hasDesktop in internal/kwinplace/snapshot.go:78 is reached by no main; remove it or give it a first caller. | [`kwinplace-hasdesktop-dead-code`](design-kwinplace-hasdesktop-dead-code.md) | darn · speed | starting · Open-Window | neve |  | 1m<br>1m | termwindow |
| T3 | **beam merge-parent: a beam only behind its parent gets a full darn task where a fast-forward would do** | [`merge-parent-fast-forward`](design-merge-parent-fast-forward.md) | darn · light | starting · Worktree-Create | neve |  | 0m<br>0m | pawl, landing |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **LOOM notice on a beam's own per-worktree config keys is noise** | [`loom-notice-beam-own-config-keys`](design-loom-notice-beam-own-config-keys.md) | darn · light |  | 1 |  | 0m<br>0m | loom, config, pawl |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 2d<br>1d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 1d<br>1d | gate |
