```yaml
lens: fix-code-consistency
outcome: reported
```

**Task:** consistency check of the F1 fix against its surroundings and the sets it had to cover.

**Findings whose set I left unchecked:** none. I searched F1's set (the kill paths, the callers, the `fixtureProcessPatience` references and the failure message).

**Result: no findings.**
- The existing callers and both rows of the tier1 test still agree with the new behaviour.
- The doc comments of `fixtureProcessPatience` and of the test file also still agree.

**Outside this change, not a finding:** `stopHubPushersOnCleanup` (`internal/reedcli/smoke_test.go:563-585`) has a similar older flaw. A pusher first seen after its 10 s deadline is killed and at once reported as "still run 10s after they were killed". The fix neither touches nor reaches it.

Throwaway repositories created: none.

Tool calls:
1. Read `internal/loomcli/fixtureprocesses_integration_linux_test.go`; my context showed only a few of its lines from a grep.
2. Ran a grep for callers, the message, the constant and `proc.KillPID` in tests and docs; the earlier grep covered only the function and constant names under `internal`.
3. Read `internal/reedcli/smoke_test.go:545-589`; my context lacked this twin cleanup.
