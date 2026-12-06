```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set for consistency with its surroundings (lens fix-consistency).

1. **LOW** — `internal/areacli/doc.go:65-66`, the `session` verb paragraph.
   - It says an area session narrows when "the strand name … marks as a task worktree's". It lists the gathered folders as "the pair, the Bolt checkout and their git directories".
   - The change set added three things this paragraph doesn't carry: the hub-wide role exemption in `hubWideRoles`, the session's own temp directory in `sessionPlaces`, and `SessionNarrowedEnv` set on the narrowed child.
   - `areaengine/doc.go` and `docs/overview.md` were updated. This twin in `areacli` was not.
   - Evidence: `internal/areacli/session.go` `sessionPlaces` now sets `TempDir` and `AreaRoot`, and `runSession` sets `cmd.Env`.

2. **LOW** — `internal/areacli/session.go`, the `Long` text of `sessionCmd`.
   - It says a task worktree session narrows to "its pair, the Bolt checkout and their git directories". It doesn't mention the temp directory grant or the roles that stay hub-wide.
   - This is the same staleness as finding 1, in the verb's own help text.

3. **LOW** — `internal/areacli/session.go` `sessionPlaces`: `AreaRoot: filepath.Dir(os.TempDir())`.
   - `lymtemp.resolveRootPath` (`internal/lymtemp/root.go:60-70`) already derives a root from a run directory under an area root. It is unexported, and the new code re-derives the same relation inline.
   - The two now agree. If the run-directory layout changes, `resolveRootPath` and this line need editing together, and nothing ties them.
   - This is a consistency note, not a defect.

I found no other stale twin. The `PATTERN.md` entries, the `landlock-*` probe docs and the research pages that mention tmux sockets don't describe the narrowing rules. `SessionLaunchLine` and `NarrowsToPair` have no callers or doc references outside the files the fixer changed. The `inAreaSession` doc comment now matches `areacli/doc.go:68`.

Tool calls and throwaway repositories:
- Call 1, a grep for twin phrases plus `areacli/doc.go` lines 36-50. My context had no view of other docs or comments that restate the narrowing rules.
- Call 2, a grep of the `PATTERN` and `docs` text for tmux socket claims, plus `lymtemp/root.go`. My context lacked both.
- Call 3, `areacli/doc.go` lines 64-69. Call 1's excerpt stopped before the `session` paragraph.
- I created no throwaway repositories.
