# Measure lym's tmux polling against tmux control mode events

`tmux-control-mode-probe` · Note · research, reed, process

## Seen (orch, 2026-12-06)

- lym drives tmux by single commands, such as `new-window`, `send-keys` and `capture-pane`, and reads panes by asking tmux; it never uses tmux control mode (`tmux -C`/`-CC`).
- Control mode streams events as they happen: output in a pane, a pane closing, a window change.

## Idea

- Count how often lym asks tmux and reads panes today, such as for idle and stall detection, and what that costs.
- If the polling is a real cost, try one control-mode client per hub server that hands lym those events instead.
- Control mode is also the base a graphical front end would draw panes from.
- On Windows the multiplexer is psmux (`internal/reedengine/doc.go`). Find out whether psmux supports control mode, and how far: a graphical front end that draws panes from control-mode events works on Windows only if it does.
