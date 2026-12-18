verdict: escalate

## Parent changes

## Fixes

## Conflict

The landing gate's one failure is `internal/reedengine` `TestAddStrand_ThePaneRunsInAScopeHeldToTheTemplatesMemoryCap`,
which ran on this machine after the farm skipped it.
It found the pane's shell in `tmux-spawn-<uuid>.scope` with memory.max "max", not the 8 GiB cap.
The task branch changes no file of `internal/reedengine` or `internal/proc`, nor anything they import for this path:
its diff touches only `internal/gateslot`, `internal/gatecli/farmroute.go`, `lymnet/farmserve` and `lymnet/farmwire`.
The same test, run alone through the tier 2 gate with `-count=5` on the merged tree, passed all five runs.

The cause is a race in the existing pane capping, not in this change.
The host's tmux links libsystemd and moves each new pane's forked child into its own `tmux-spawn-<uuid>.scope` before exec.
`capPaneMemoryLocked` (`internal/reedengine/panememory.go`) reads `#{pane_pid}` once the new window exists,
and that can be before the child finishes tmux's own scope move.
Under load, which stood near 50 on this host during the gate, the cap's move into `lym-pane-<pid>.scope` can finish first.
`proc.CapProcessMemory` then verifies the cap and returns success,
and tmux's later move takes the shell out of the capped scope.

Fixing this changes the pane-capping design in `internal/reedengine`, which the decision record doesn't cover.
One option is to wait until the pane's cgroup is tmux's spawn scope before moving it.
Another is to put a memory cap on tmux's spawn scope instead of moving the pane.
Weakening the test would hide a real gap in the memory cap, so this fixer made no change.
The decision needed: either re-run the landing gate as it is, since the failure is intermittent and not caused by this branch,
or decide how pane capping should handle tmux's own spawn scope and fix that in its own task.
