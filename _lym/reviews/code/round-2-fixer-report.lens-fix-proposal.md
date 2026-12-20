```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposed F1 sentence that the fixer carried out (`internal/battenshed/innerrun_haltquiet.go`, `DriverRecords.Session` doc).

**MEDIUM: "so a call longer than shedverbs.DriverBeatStale lets the records go stale until it ends"**
The claim is false when the long call is the waiter itself. The `Beat` doc says an llm driver runs the `--until-stop` waiter from its session. A live waiter rewrites the beat at least every `waitPollCeiling`, and `shedverbs/loopwait.go` says of `DriverBeatStale`: "A live waiter rewrites its beat at least once per waitPollCeiling, so its beat never gets this old." So during that call, however long, `Beat` stays fresh and `DriverLive` reads true. "The records" covers both `Beat` and the session files, so the sentence contradicts the field above it. It also sits under `Session`, where the preceding "them" means the session's run files only. A form that holds, and stays within the ruling: "so a call longer than shedverbs.DriverBeatStale, other than a waiter, lets the records go stale until it ends."

**LOW: "No hook writes while one tool call runs"**
This is false for a tool call that runs a subagent or fork, because the subagent's own `PostToolUse` hooks fire inside it. `claudeengine/doc.go` says of the activity stamp: "A tool call, a fork's included, and a compaction move the run's activity stamp". Such a call, longer than the window, does not necessarily let the session record go stale. The sentence comes from the arbiter's ruling. The case only matters if a driver session spawns subagents, and I did not check whether it does.

Calls made:
- One Bash read of the `claudeengine/doc.go` stamp paragraph, the head of `shuttleengine/activity.go` and the `DriverBeatStale` block in `shedverbs/loopwait.go`. My context lacked how forks and the waiter write during a call. Its grep for `until-stop` in `.md` files returned nothing.

No throwaway repositories created.
