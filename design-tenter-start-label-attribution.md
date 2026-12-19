# Name the program, run and hub of a tenter budget alert, and send it only to that hub orch

`tenter-start-label-attribution` · Note · enhancement

A tenter budget alert names the start id, the events file and the hub whose dobby read it, and says the start may be another hub's. It cannot name the program, run or hub of the start itself.

Tenter v0.16.0, the release lym pins, stamps each event with a random start id (`rand.Text` in its `internal/proxy/events.go`) and no label the caller sets. The policy's `network.proxy.events` path takes no placeholder, and every hub on the shipped agent policy shares `~/.local/state/tenter/lym-agent-events.jsonl`, so every hub's prime dobby alerts its own orch on every hub's starts.

Work:

1. Tenter: a start label the caller sets, such as `tenter run --label <text>`, written into the `start` event, or into every event.
2. lym: set the label to `<hub>/<run slug or strand>` at each tented launch, revival and code run. A prime dobby then alerts only on its own hub's starts, naming the run or strand.
