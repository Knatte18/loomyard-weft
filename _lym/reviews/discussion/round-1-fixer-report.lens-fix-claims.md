```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: checking that each claim the fix added or rewrote holds against the code at HEAD.

**MEDIUM: D7's activity rule leaves the orch uncounted while its forks burn quota**
- Changed text: D7, "A launch whose hooks touch an activity stamp also passes `--activity <path>` … and sets the status line's `refreshInterval`". Also "A launch's last activity is its activity stamp's time when it passes one, and the call's time otherwise, as for D4's sessions, whose status line has no timer."
- Summary: the fix states that a session can burn quota through its forks while its status line stays quiet, but only launches that have an activity stamp get the stamp and the timer. Every other launch, D4's sessions and probably the orch, counts activity from the call's time with no timer. That reopens F2's premise for exactly the sessions that wait on background subagents. The orch is the case the docs quote: "a coordinator waits on background subagents".
- Evidence:
  - Only runs carry the stamp hook: `internal/shuttleengine/claudeengine/settings.go:549-551` installs `activityStampHook(eventsPathPosix)`, and `doc.go:179` says "Every run's PostToolUse … hooks touch" the stamp.
  - An opened session has neither: `doc.go:326` says "an opened session has no events file", and `internal/shuttleengine/open.go:2` says "An open writes no run directory".
  - `internal/orchcli/*.go` holds no events path or activity stamp reference (grep returned none).
  - Unverified: that the orch launches through `Runner.Open`. The grep found no `.Open(` call in `orchcli`.

**LOW: D7 claims the docs page is silent on long foreground tool calls, from a partial read**
- Changed text: D7, "and says nothing of a long foreground tool call (code.claude.com/docs/en/statusline, read 2026-12-02 with Claude Code 2.1.334 installed)".
- Summary: the fetch returned 39,945 of 62,438 characters verbatim, and the rest only as a model summary. "Says nothing" is therefore established only for the part that was read.
- Evidence: the web-fetch report in context ("truncated at 39,945 of 62,438 characters").

Every other claim I checked holds against HEAD:
- The `accountEnv.unset` pin on `.claude.json`: `accountenv.go:23-24`.
- The detached watcher started through `proc.Detach`: `orchcli/spawn.go:37`.
- The activity stamp is touched by a fork's tool calls and by compaction: `doc.go:181`.
- "a resume line is never rebuilt": `doc.go:129`.
- The walk's `run_settings` value rename runs on every walk: `hubreconcile/doc.go:49`.
- The hubs directory holds the hub record: `lymdirs/dirs.go:114`.
- The arithmetic in the seven_day criterion (60%, 70%, 290%) is correct.

I created no throwaway repositories.

Tool calls:
1. Grepped `orchcli`/`orchengine` for an events path or activity stamp, and `settings.go` around `activityStampHook`. My context lacked which launches install the stamp hook.
2. Grepped for `OpenLaunch` users and the `doc.go` "opened session" line. My context lacked which sessions have no events file.
3. Grepped for `Runner.Open` callers and read the header of `open.go`. My context lacked whether an opened session writes a run directory.
