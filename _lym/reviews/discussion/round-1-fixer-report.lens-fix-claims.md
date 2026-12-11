```yaml
lens: fix-claims
outcome: reported
```

Task: check each claim the fix added or rewrote in the decision record against the code at HEAD (fix-claims lens).

No throwaway repositories created.

**MEDIUM: the claim that `exitWorktreeGone` stops the beam's reflection agent rests on a stop that most likely does nothing**
- Changed text: D4, "A beam dobby that exits because its worktree is gone stops the reflection agent it started, through `exitWorktreeGone` (`internal/dobbyengine/loop.go`), as it does the tidy and describer agents." It goes with the new Open risks line "A beam whose dobby is down when its worktree is removed leaves its reflection agent running…"
- Summary: `exitWorktreeGone` stops agents through `PrimeTidyShuttle`, which is `&amp;runnerAgentShuttle{worktree: prime}` (`internal/beamcli/dobbydeps.go:649`). That is the same cross-worktree stop F1's premise shows silently stops nothing. So the stop the sentence promises probably does not happen even when the beam dobby is up. The Open risk's "whose dobby is down" condition understates the gap.
- Evidence:
  - `Runner.StopStrand` calls `FindRun` under its own anchor, then falls back to `removeStrandIfPresent(r.reed, guid)` (`internal/shuttleengine/stop.go:184-186`).
  - That fallback returns nil for a strand that its reed state does not track (`stop.go:287-295`).
  - Reed state is one worktree's `.lym/reed.json` (`internal/reedengine/state.go:130-154`, `geometry.go:32`).
  - So the prime's runner neither finds the beam's run nor tracks its strand.
- What would fix it: state this as unverified, or as today's limitation shared with the tidy and describer agents. Widen the Open risk to cover a dobby that is up as well.

**LOW: D1's "so `Land` hands nothing on twice" is broader than the code supports**
- Changed text: D1 Rationale, "an old loom driver runs the old reflection, which archives its notes, so `Land` hands nothing on twice."
- Summary: the old reflection archives notes only once it gets a clean report. If it fails or times out after filing some issues, the notes stay live. `Land` then copies them and the dobby files them again.
- Evidence:
  - `Reflect` writes the record before the spawn and returns `StatusFailed` on a failed run, leaving the notes in place (`internal/frictionengine/reflect.go:165-180`).
  - D2 copies every live `*.md` except the report.
  - The existing Open risk ("old-binary reflection was live or killed after filing") covers this case, so the Rationale sentence should say "a completed old reflection" or point to that risk.

**Claims checked and found to hold:**
- The rows after `Run-Shed` are `Land` and `Worktree-Teardown` only (`internal/battenrecipe/names.go:40-45`).
- Goto only appends to history (`internal/shedengine/goto.go:168`).
- Reed binds `switch-client` (`internal/reedengine/bindings.go:127`).
- `detach-client` is in neither probe list, and the optional list only warns (`probe.go:32-58`, `probe.go:90-92`).
- tmux(1) states no attach exit status after detach.
- `spawnTidy` stops the strand when its record write fails (`tidy.go:319-323`).
- `acquireLandLock` polls with a doubling interval and pauses on a pause request (`land.go:442-475`).
- `LandDeps` is wired in `internal/battencli/land.go`.
- `internal/state` exists.
- `internal/friction` may import only the standard library plus logger, stencil and stencilstore (`leaf_enforcement_test.go:16-25`). A stdlib copy-and-rename function fits there, as long as the lock is taken by the `battenshed` caller, which is how D2 reads.

Tool calls made:
1. `probe.go` lists, `switch-client` in reedengine, and the friction leaf test: needed to check the D6 and D2 claims; my context held only the probe greps.
2. Batten row names, `LandDeps` wiring, the `internal/state` dir and `PrimeTidyShuttle` users: needed to check the D6 predicate, the D2 seam and the D4 `exitWorktreeGone` claim.
3. `loop.go` `PrimeTidyShuttle` doc, `runnerAgentShuttle.StopStrand`, `Runner.StopStrand`: needed to check how the prime's runner stops a beam's agent.
4. Reed state file scope: needed to confirm that reed state is per worktree.
