# Measure lym's tmux polling against tmux control mode events

`tmux-control-mode-probe` · Task · research, reed, process · running · Code-Burler-Review

## Seen (orch, 2026-12-06)

- lym drives tmux by single commands, such as `new-window`, `send-keys` and `capture-pane`, and reads panes by asking tmux; it never uses tmux control mode (`tmux -C`/`-CC`).
- Control mode streams events as they happen: output in a pane, a pane closing, a window change.

## Work

- Count from the code which tmux calls lym makes on a timer, such as for idle and stall detection, and at what interval per strand.
- Measure what they cost with one tmux-tier test written for the study: a hub server with 4 strands, polled as lym polls for 60 s,
  against one control-mode client reading the same events for 60 s; 2 runs of each, 4 runs in all.
- Find out from psmux's own documentation and source whether psmux supports control mode, and how far
  (`internal/reedengine/doc.go` names psmux as the Windows multiplexer); no Windows run.
- The report says whether a control-mode client per hub server would pay, and what a graphical front end drawing panes from its events would need.
