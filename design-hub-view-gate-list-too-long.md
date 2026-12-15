# Hub view: gate panel lists every gate run of every hub for 24 hours

`hub-view-gate-list-too-long` · Note · bug, gate

Depends on: [`hub-view-board-cost`](design-hub-view-board-cost.md)

## Seen

The operator (2026-12-15): the gate list in the hub view shows too many gates, every one run hours ago.
The panel keeps every ended run from the last 24 hours (`gateRunsWindow`, `internal/hubview/gateruns.go`), with no count cap,
and collects runs from every live hub (the loop over `request.Hubs`), not only the page's hub.

## Idea

Show only the page's hub, ended runs only within a short window or under a small cap, and failed or blocked ones first.