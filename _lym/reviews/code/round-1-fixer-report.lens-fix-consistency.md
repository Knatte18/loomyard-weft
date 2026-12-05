```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F3 change set for sibling or twin inconsistencies (lens fix-consistency).

**Findings**

1. **LOW**: the twin of the F2 fix in `restartOnTurnEnd` was left as it was.
   - Changed text: `internal/orchengine/restart.go`, `strandNotLive`, which now logs a dropped relaunch as dropped when `next.Strand == st.Strand`.
   - Unchanged twin: `restartOnTurnEnd` (`restart.go:88`) logs "the restart of the orch's session is done", with `strandGUID` set to `next.Strand`, whenever `run(st)` succeeds.
   - Evidence: the `OrchRestart` doc (`restart.go:35`) says "A restart whose strand was replaced or removed meanwhile launches nothing and returns the persisted state". That covers `Resume` and `Fresh` as well as `Exited`.
   - Effect: a dropped `Resume` or `Fresh` still logs a completed restart onto the old strand, the same wrong log line F2 removed for `Exited`.
   - Suggested fix: apply the same `next.Strand == st.Strand` check there, or leave it and say so.

No other inconsistencies found.
- The `strandNotLive` doc already covers the owner check and the relaunch.
- The new F1 row matches its sibling owner tests: a `Read` that names another machine, a `Stop` that records, and no `End`, which `owner.go:71` treats as ending nothing.
- The F3 `want` lists no longer assert `lym area stop`, and the separate no-beam-stop check is intact.

**Throwaway repositories created:** none.

**Tool calls beyond context:** none; I made no further calls.
