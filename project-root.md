# P0 Root: entries under no project

Rendered 2026-12-06 17:18 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5h<br>5h | codex, claude |
| R3 |  | **Measure lym's tmux polling against tmux control mode events**<br>• How often lym asks tmux and reads panes, and whether a control-mode client would replace it | [`tmux-control-mode-probe`](design-tmux-control-mode-probe.md) |  | 1h<br>1h | reed, process |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Stale allowlist entry internal/shortcutcli.Load in the test-only-code test**<br>• TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain fails: allowlist entry internal/shortcutcli.Load matches nothing | [`testonly-stale-shortcut-load`](design-testonly-stale-shortcut-load.md) |  | 0m<br>0m | shortcut, gate |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for python-real-pytest: Accept the gap — the farm round-trip test lands unrun in its committed form, inside the orch's 4-run cap, with the summary's Verification section saying so; no fixer work.** | [`python-real-pyte-ruling-cfc173`](design-python-real-pyte-ruling-cfc173.md) |  | 14m<br>14m |  |
| E2 |  | **Decision for python-real-pytest: Accept the farm round-trip test as landed (option b). It passed in run 20261206T165349Z, and later commits change only its uv-error skip/fatal branch and its no-record guard. The change description should state that passing run and that the test skips without uv on PATH.** | [`python-real-pyte-ruling-fcd189`](design-python-real-pyte-ruling-fcd189.md) |  | 5m<br>5m |  |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 5h<br>1h | gate, farm, quarry |
