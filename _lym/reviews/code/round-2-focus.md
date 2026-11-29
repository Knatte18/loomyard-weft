---
round: 2
focus:
  - "Pause refusal routes on a child start or resume: trace each way a covering pause can refuse `lym loom start` or `lym loom resume`, including the parked-driver pane send in `internal/loomcli/driverresume.go` and its callers in `internal/loomcli/start.go` and `internal/loomcli/resume.go`. Does each reach batten's `childSpawnError` with a kind that marks the stop as pause-caused, and does any refusal with another cause get that kind?"
  - "The persisted refusal mark end to end: batten's status field `refusal`, its read into `RunView.PauseRefusal` in `internal/battencli/dobbyreads.go`, and the writes that clear it in `internal/shedengine` (step persistence, `goto.go`, `failedstop.go`). Is each link pinned by a test that fails when the link is broken?"
  - "The hand-back rule in `internal/dobbyengine/pauselift.go` (`handedBackByPause`, `nextPauseEpisode`): which run states and which stored episodes, including ones an earlier build wrote to the dobby state record, are resumed at a lift, and does that match the amended board entry and the package docs?"
  - "Does `_lym/landing/summary.md` (its Merge danger door and blast radius included) and the list of `start` and `resume` refusal kinds in `docs/overview.md` match what the diff does?"
---

The entries cover the areas the loop's fixes are expected to touch.
