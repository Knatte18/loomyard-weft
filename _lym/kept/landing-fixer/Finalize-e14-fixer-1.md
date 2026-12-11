verdict: fixed

## Parent changes

## Fixes

- ffccd116a `area stop: wait for the tmux server outside the area to end` — fixes `TestArea/AHubRunningOutsideItsAreaNeedsAStop` (`internal/areacli/area_test.go:1132`, "a tmux server outside the area answers = true, <nil>; want none"). `killHostServer` in `internal/areacli/stop.go` returned as soon as `tmux kill-server` returned, but the server exits after that, so its socket could still answer right after `lym area stop`. The failure depended on timing: on the unchanged tree the subtest alone and the full `TestArea` (32 subtests) both passed locally. The stop now polls the socket until it stops answering, bounded at 100 × 50 ms, and returns an error with a way forward if the server outlives that. The same window could make an `area start` right after a stop refuse, because start checks the same socket. After the fix, the full `TestArea` passed again locally, all 32 subtests. No test assertion changed.
