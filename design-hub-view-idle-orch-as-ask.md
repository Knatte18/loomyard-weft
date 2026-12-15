# Hub view: an idle prime session counts as an ask in the inbox

`hub-view-idle-orch-as-ask` · Note · bug, shuttle

Depends on: [`hub-view-board-cost`](design-hub-view-board-cost.md)

## Seen

The operator (2026-12-15): many hubs show "inbox 1", such as "scr:orch · asks 18h41m44s ago", with nothing for the operator there,
and clicking the item leads nowhere.
The item is no mail: it is a `KindAsking` item for a prime session in `SessionAsking` (`internal/viewcli/runs.go`, `internal/hubview/inbox.go`).
`judgeTurnEnd` (`internal/shuttleengine/sessionstate.go`) puts any interactive session whose turn ended without output files in `SessionAsking`
with cause `SessionCauseAwaitingInput`, so an orch idle at its prompt asks for as long as it sits there, and `OperatorCount` counts it.
A prime session has no slug, so the item has no `RunURL`, and the inbox template gives only halts, answers and pull requests a form.

## Idea

Count and list only a session that asks a question (`SessionCauseAsk`), never one idle at its prompt.
Give an asking item a way to the session, such as opening its pane.