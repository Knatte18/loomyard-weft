# Name the program, run and hub of a tenter budget alert, and send it only to that hub orch

`tenter-start-label-attribution` · Task · enhancement, shuttle, dobby · running · Code-Burler-Review

A tenter budget alert names the start id, the events file and the hub whose dobby read it, and says the start may be another hub's. It cannot name the program, run or hub of the start itself.

Every hub on the shipped agent policy shares `~/.local/state/tenter/lym-agent-events.jsonl`, so every hub's prime dobby alerts its own orch on every hub's starts.

Tenter v0.17.0 (tag on 364662b) adds `tenter run --label <text>`, written into every event of the start.

## What to do

1. Bump lym's tenter pin from v0.16.0 to v0.17.0, in `go.mod` and every place that names the pinned version.
2. Set the label to `<hub>/<run slug or strand>` at each tented launch, revival and code run.
3. A prime dobby alerts only on its own hub's starts, and the alert names the run or strand from the label.
