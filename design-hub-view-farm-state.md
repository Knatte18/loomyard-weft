# Show the farm state and its throttle toggle in the hub view

`hub-view-farm-state` · Note · enhancement, board, farm

The operator wants the hub view that `docs/design/gui/` sketches (d51c8237e) to show what reed's status bar shows of the farm: whether a farm is connected, the `beam.gate_host` mode, and an active throttle with its end time, with the same throttle toggle, running the same verb as `lym gate farm throttle`.

The design is drawn: a farm panel with a farm switch, the `beam.gate_host` placement picker and a per-machine throttle switch that shows when the throttle ends (`docs/design/gui/spec.md`, section "Farm").
The view itself is unbuilt.
Its build takes these in, and leaves room for other hub-wide switches of the same kind.
