# Reed status bar over two rows

`reed-status-bar-two-rows` · Task · enhancement, reed

Depends on: [`tmux-verbs-outside-tent`](design-tmux-verbs-outside-tent.md), [`reed-down-kills-shared-server`](design-reed-down-kills-shared-server.md)

## Seen

Reed's status bar has gained so many buttons and fields that it is getting crowded (operator, 2026-12-11).

It shows the orch's `beam.autonomy` as one toggle, `auto off`, `auto halts` or `auto full`.
A click steps the level off, halts, full and back to off.
Reaching a given level can take two clicks and passes through a level the operator did not want, if only for a moment.

## Idea

- One button per autonomy level, `off`, `halts` and `full`, with the current level marked (operator, 2026-12-11).
  A click sets that level at once.
- Spread the status bar over two rows, for example one for buttons and one for status fields,
  so the added buttons fit.
