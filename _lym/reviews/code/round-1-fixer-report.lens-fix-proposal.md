```yaml
lens: fix-proposal
outcome: reported
```

Findings: 1 LOW.

1. **LOW — F5, `internal/areaengine/supervisor.go` (`beamStart`, `beamStarts` check).**
   - **Summary:** The guard checks only that the recorded pid is alive, so a recycled pid blocks a new start.
   - **Case:** A beam start ends, its pid is recycled by an unrelated live process, and another host runs `lym beam start` in that worktree. `proc.IsRunning(running)` is true for the stranger, so the supervisor refuses with "wait for the running `lym beam start` to end" until that process dies.
   - **Evidence:** `IsRunning` (`internal/proc/proc_linux.go:31`) checks aliveness and not-zombie only. It does not compare a start time, although `proc.StartTime` exists. The host side in `awaitProcessEnd` (`internal/areacli/beamstart.go`) already guards against this with `StartTime`.
   - **Change:** Store the start time beside the pid and compare it, as `awaitProcessEnd` does.
   - **Not a problem:** The zombie case holds. `IsRunning` excludes zombies, so an unreaped finished start does not block.

Checked and found sound: F3, F4, F6, F7, F8 and F9. For F2, the output-file check is sound when the test runs, and it skipped on this kernel.

Further tool calls:
1. Read `internal/proc/proc_linux.go` lines 20–69 to see whether `IsRunning` counts zombies or checks the start time. My context held only the call site.
