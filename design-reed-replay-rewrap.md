# Reed rebuilds the tenter wrap at every strand revival instead of replaying reed.json

`reed-replay-rewrap` · Note · bug, reed, shuttle

Depends on: [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md)

## What was seen

`<wt>/.lym/reed.json` stores each strand's `cmd` and `resumeCmd`,
and reed replays them in a pane shell outside every tent on resume or relaunch
(`reedengine/state.go`, `reedengine/lock.go`).
A tented agent can edit the file and drop the tenter wrap at the strand's next revival.
The file cannot be read-only to the agent, since lym verbs the agent calls write it.

## Idea

At every revival or relaunch, reed rebuilds the tenter wrap from `shuttle.tenting` and the hub's `_tenter/`,
never trusting a wrap read from `reed.json`;
or reed stores the unwrapped line and always wraps it at start.
