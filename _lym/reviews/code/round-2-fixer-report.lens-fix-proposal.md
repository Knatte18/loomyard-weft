```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal behind F2, the one finding fixed (a tier2 test proving the resume pass reopens the pair's session).

No BLOCKING or MEDIUM findings. I found no case where the proposed test passes with the session left closed.
- **Session assertion:** `has-session` targets the pair's own session name, and it is asserted absent before the pass.
- **Code defect:** the proposal missed the dropped flag on step processes. The test exposed it, and the fix covers it.
- **Departures from the proposal:** the report should record each as fixed differently.
  - The dependency is left pending instead of landed. The proposed "no dependency pending" setup would send the resumed driver past Ahead-Await into agent rows. The reopen happens in the child's start, before the dependency matters.
  - The test holds the dobby lock. Without it, `batten run` starts a real dobby that could close the session before the assertion.
  - It uses `lymbin.Build` instead of `BuildInto`.
- **Window reopen:** the seeded status has no Open-Window history, so the test does not cover it. The change description's "To check by hand" section already says so.

**LOW:** `internal/battencli/arm.go`, the new `spec.Loop.ChildFlags = {--resume-parked}`.
- **Summary:** the respawn-count reset now happens in every step process of a resume pass, not once per pass.
- **Evidence:** `internal/battenshed/innerrun.go` guards the reset with the in-memory `parkResumeSpent` ("resets the count once in the process"). Every row now runs in its own `batten step --resume-parked` process, so the guard starts false each time and `respawns` is zeroed again.
- **Impact:** small. A pass chains another step only after an event, such as a child state change, which restarts the count anyway. The comment stays literally true, but the once-only guard no longer bounds anything across a pass.

Extra tool calls: none.
