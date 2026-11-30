```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind the findings fixed as proposed (fix-proposal lens).

1. **MEDIUM**: F7 as proposed, in `DobbyViewReader.Read` (`internal/battencli/dobbyreads.go`), combined with F8.
   - **Summary:** while the hub read fails, the view says tasks are ready, but the dobby starts none of them.
   - **Case:** the prime's `beam.yaml` is invalid and a beam has a released, unheld task. F8 makes `startReady` break on the `HubSlots` error and start nothing. F7 builds the view with `Hub: nil`, so `AtHubMaxRuns` stays false, `Ready()` is true and `lym beam status` shows "ready to start" indefinitely.
   - **Evidence:** `BuildView`'s doc says a task's "reasons are the conditions the dobby's start step checks", and `starts.go` now documents "A read that fails holds the tick's starts". Before the change the view read as unreadable. Now the only sign of the hold is a Warn.
   - An open front task is the one exception, since it does start.

2. **LOW**: F12 as proposed, in the `internal/battencli/cli.go` package doc.
   - **Summary:** the doc says the header comes "with its `beam.max_runs` and `beam.hub_max_runs`", with no condition.
   - **Evidence:** F7 now omits the hub cap from the view when the hub read fails. `overviewdobby.go` documents it as given only "when the view carries it", and the F13 `View` doc says "when read".

I built no breaking case for F1–F4, F6, F8, F9, F13 or F14 from what the context shows. For F1, I did not check `internal/beamcli` or other beam-config consumers outside the packages the gate ran.

Further tool calls: none.
