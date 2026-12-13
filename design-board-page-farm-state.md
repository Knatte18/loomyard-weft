# Show the farm state and its throttle toggle on the board page

`board-page-farm-state` · Note · enhancement, board, farm

Depends on: [`farm-throttle-switch`](design-farm-throttle-switch.md)

The operator wants the board page that `internal/boardserve` serves (the interactive README) to show what reed's status bar shows of the farm: whether a farm is connected, the `beam.gate_host` mode, and an active throttle with its end time, with the same throttle toggle, running the same verb as `lym gate farm throttle`.
The page's writes are board writes today, so this adds the first write that is not one.