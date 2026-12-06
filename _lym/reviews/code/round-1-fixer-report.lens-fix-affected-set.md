```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the set searches for F1, F2, F4 and F9. One MEDIUM and one LOW came back, and F9 is clean.

**MEDIUM — F4 covers one of two daemon starts.**
- Changed text: `internal/creelcli/spawn.go` refuses a spawn when `areaengine.SessionNarrowedEnv` is set. Nothing else reads that key (`grep SessionNarrowedEnv`).
- The dobby daemon start goes through the same `hubgeom.RefuseSpawnOutsideArea` check as creel (`internal/hubgeom/dobbygeom.go:193`, called from `DobbyStart`'s spawn).
- The fix's premise is that a hub-wide daemon started from a narrowed session inherits the narrowed domain and loses the tmux socket. That applies to the dobby start too, and the fix left it unguarded.
- A narrowed session could reach it, for example a task session running a `lym` verb that starts dobby.
- I did not confirm that such a verb is reachable from a narrowed session, so it may be unreachable.
- The review named creel only. The fix therefore covers the named site but not the set the finding's premise describes.
- The other `proc.Detach` sites are mostly host-side starts, and I did not check each one. The ones to check are `internal/boardengine/spawn.go`, `internal/runpusher/start.go`, `internal/orchcli/spawn.go` and `internal/reedengine/lifecycle.go`.

**LOW — F1: sessions that bypass the area's session verb were not checked.**
- `internal/loomcli/sharedbootstrap.go:440` and `internal/orchcli/runs.go:109` call `reed.AddStrand` with their own `AddSpec`. `inAreaSession` is called only from shuttle's `run.go`, `relaunch.go`, `accountrelaunch.go` and `open.go`.
- Those two paths therefore start strands that never pass through `lym area session`, so they keep the area's whole domain.
- For `orchcli/runs.go` that is harmless if it is a status pane. I could not tell whether the `sharedbootstrap.go` strand is an agent session, so it is unverified.

**Covered, no finding:**
- **F2 shuttle callers:** all four `inAreaSession` call sites return the error, and `SessionLaunchLine` has no other non-test caller.
- **F2 bare `lym`:** two older sites still write `sh.Invoke("lym")`, at `internal/shuttleengine/open.go:64` and `internal/reedengine/panebin.go:128`. Both are the session-end line, outside the area's session verb, and the review itself excluded them.
- **F9:** `exitCodeOf` in `areacli` has two callers, `attach.go:153` and `session.go:89`. The new "child process" message fits both. The `driftengine` and `gatecli` functions with the same name are separate.
- **F1 role list:** `NarrowsToPair` has one non-test caller, `internal/areacli/session.go`. I did not recheck the stencil verbs, because the fixer's own search had already covered them.

Calls: the first (a combined grep) was refused by the hook because the command text contained a forbidden verb string; it ran nothing. The second ran the F2, F9, F4 and F1 searches in one call, since my context held none of the call sites. The third ran `RefuseSpawnOutsideArea` callers plus the `orchcli/runs.go` and `sharedbootstrap.go` context, to size the F4 and F1 gaps. No throwaway repositories were created.
