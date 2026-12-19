```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (F2, F3).

1. **MEDIUM**: the reworded driver-process claim is false for a Go driver.
   - **Changed text:**
     - `internal/shedverbs/doc.go`: "The process running a driver's waiter is the driver's session, or the strand broker for a tented driver."
     - `internal/shedrun/paths.go` (`DriverBeat`): "For a driver that process is its session, or the strand broker when the driver is tented."
     - `internal/battenshed/innerrun_haltquiet.go` (`DriverBeatLive`): "For a driver the process running the waiter is its session, or the strand broker when the driver is tented."
   - **Evidence:** the Go driver runs the waiter in its own process. `internal/loomcli/drivewiring.go:416-420` (`driverStep`, "the Go driver's step seam: the loop's waiter over the armed spec") calls `shedverbs.RunUntilStop`, and `internal/battencli/drive.go:230-244` does the same. That path reaches `runUntilStop`, which writes `loop.BeatPath`.
   - **Cause:** F2's proposal named only the session and broker cases. All three sentences say "a driver" without saying "llm". Qualifying them as the llm driver, and naming the Go driver's own process where the sentence means any driver, would fix it.

2. **LOW**: `DriverBeatStale` is named where no such identifier exists.
   - **Changed text:** "The beat is live only while a loop waiter runs and for DriverBeatStale after it.", in `internal/dobbyengine/passes.go` (`RunView.ChildDriving`) and `internal/battencli/dobbyreads.go` (`childDriving`).
   - **Evidence:** the constant is declared only as `shedverbs.DriverBeatStale` (`internal/shedverbs/loopwait.go:39`), so the bare name resolves to nothing in `dobbyengine` or `battencli`. Writing it qualified, or as "the beat's stale window" as `paths.go` now does, would fix it.

F3's symmetric window: no case where it is wrong. A beat written slightly after the reader captured `now` still reads live.

Outside this lens: `strandSeenSinceNone` still reads a future-dated beat as newer than every rewritten `none` marker. The fix did not change that and did not make it worse.

Tool calls:
- One grep for callers of `driverStep`, `RunUntilStop` and `DriverBeatStale`: my context did not show whether the Go driver runs the waiter in its own process.
