# P0 Root: entries under no project

Rendered 2026-12-06 16:48 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **7** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **A tackler strand ends once its verdict is read** | [`tackler-strand-ends`](design-tackler-strand-ends.md) | darn · light | landing · Finalize | neve | `B [2]` | 12m<br>12m | shed, shuttle, reed |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 |  | **Probe a Codex session web call before a Codex web hook** | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5h<br>5h | codex, claude |
| R3 |  | **Measure lym's tmux polling against tmux control mode events**<br>• How often lym asks tmux and reads panes, and whether a control-mode client would replace it | [`tmux-control-mode-probe`](design-tmux-control-mode-probe.md) |  | 50m<br>48m | reed, process |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 |  | **Decision for area-boot-on-lyt: Keep the narrowing. The area grants no write on ~/.claude, ~/.claude-account<n> or ~/.claude.json, because area sessions keep their Claude config under the hub through accountLaunch, and the area contract refuses write on host-read files outside the hub.** | [`area-boot-on-lyt-ruling-d6c452`](design-area-boot-on-lyt-ruling-d6c452.md) |  | 2m<br>2m |  |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **TypeScript support in lym through the language table** | [`typescript-support`](design-typescript-support.md) |  | 5h<br>37m | gate, farm, quarry |
