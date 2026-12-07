```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals for F1–F3 as the fixer carried them out.

**Finding 1: `MEDIUM`**

- **Changed text:** `internal/beamcli/dobbyrunwatch.go#arbiterHoldsChildStop`, `if episodeState != status.State { ... }`, and its doc comment ("those the run's batten recorded for the child's state"). This is F1's proposal.
- **Summary:** a recorded episode with a matching state can belong to an earlier stop, so the run watch can time a new stop from the old one and tell it while the arbiter holds it.
- **Case:**
  1. The child blocks at T0 and batten records `{state: blocked, since: T0}`.
  2. The arbiter or an operator resumes it, and it blocks again, at the same or a later row, before any batten pass has seen it `running`.
  3. The dobby ticks on the new status write before the next batten pass, or batten never saw the running interval at all. The record still says `blocked`, so `since = T0`.
  4. If `now >= T0 + Timeout + noticeReportWait` and there is no newer attempt deadline, `StopHold` returns not held and the line goes out. A park marker or hand-on left from the earlier stop at or after T0 ends the hold the same way.
- **Why it is new:** the old code used the status file's mtime, which was right for this case.
- **Evidence:** `observeState` returns early when the state is unchanged (`internal/battenshed/notice.go:213-216`), so `since` moves only if a pass observes a different state in between. The review's "fall back only when the record is absent or names another state" does not cover this.
- **Limits:** the window is narrow when batten passes are frequent and the resumed run lasts a while. Batten's own notice has the same staleness. If a pass observes the running interval, there is no problem. No test row covers a stale same-state episode.

F2 and F3: no findings. Keeping `Halted` allowed matches `TransitionState`, which reads blocked and awaiting as `Halted`. I did not trace whether batten's own state stays `running` through every halted-child pass. `innerrun.go` ends some checks in a budget-exempt `Stuck`, and I did not read the Run-Shed row's `OnStuck`.

Tool calls (no throwaway repositories created):
1. Grepped `innerrun.go` and read part of `runfsm/state.go`, to see which batten outcomes a halted child produces; my context had neither.
2. Read spans of `innerrun.go` and grepped `shedengine/run.go`, to see whether a `Stuck` outcome could move batten off `running`; my context had neither.
