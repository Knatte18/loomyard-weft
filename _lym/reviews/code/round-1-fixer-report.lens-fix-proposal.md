```yaml
lens: fix-proposal
outcome: reported
```

Checking the proposals the fixer carried out as written (F2, F4–F7, F9) for cases where they are wrong.

**LOW (F2): background work no longer holds the overrun stall off**
- **Changed text:** `internal/dobbyengine/runnotice.go`, `judgeAgents`: `stamp.atWork = stamp.atWork || session.RunningTurn()`.
- **Case:** a writer or reviewer ends its turn while background subagents or forks it launched are still working. The session reads busy with cause `background`. No gate runner, cold fixer or verify is live, and F3 no longer counts the shuttle wait marker.
- **Result:** once the row passes its bound, the run is chased, and under full autonomy gets a piecer, while that work is under way.
- **Evidence:** `internal/shuttleengine/sessionstate.go:13` defines `SessionBusy` as "the agent is working, on a turn or on background work it launched". Line 232 sets cause `background` while tasks are outstanding.
- **Tradeoff:** the review's reason for the change still stands, since a background task that never ends would hold the stall off for good. The landing summary already states the exclusion, so this is a limit to accept or record, not a defect in how it was carried out.

No findings for F4, F5, F6, F7 or F9.

Tool calls:
1. A grep of `internal/shuttleengine/sessionstate.go` for background and busy handling; my context held only the `RunningTurn` span of that file.

I created no throwaway repositories.
