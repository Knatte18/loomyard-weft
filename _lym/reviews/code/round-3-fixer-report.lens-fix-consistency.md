```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for consistency with its surroundings.

Findings:

1. **LOW** — `internal/hubregistry/area_test.go`, file header (line 2).
   - The header still says "The area check is a stub there, so no area file or process is read; TestAreaOff covers the production check."
   - That sentence is still true.
   - `TestAreaOff` now reads a recording through `prockit`, and the header doesn't point at that.
   - It's a nit, not a contradiction.

2. **LOW** — the `internal/testkit/prockit` package comment and `SOURCES.md`.
   - `SOURCES.md` says "No cgroup without a v2 line is recorded, since this host has no v1 hierarchy."
   - `inside.go` keeps its `errNoUnifiedCgroup` skip, but the rows that reached it were removed (the fixer flagged this).
   - No test now covers that skip, so a branch of `ScopeHoldsProcess` is untested.
   - This follows from the review's own fix, and the fixer should name it in the report.

3. **LOW** — `internal/testkit/doc.go` (not in the change set).
   - It lists kits and which may import `os/exec`.
   - It names no kit by the new `prockit`, so nothing is stale.
   - `prockit.go` imports only the standard library, which matches `kitDeniedImports`.
   - The gate over `./internal/testkit` passed, so there is no inconsistency here.

No cross-reference to the old location is left. A grep for `areaengine/testdata`, `writeProcEntry`, `cgroupOfPaneScope` and `cgroupOfV1Only` finds nothing outside the run's own records. The `inside_test.go` header and `SOURCES.md` agree: every recording is listed, and none is hand-written. The recording filenames in the tests match the files on disk and the `SOURCES.md` rows.

Tool calls (1 of 6):
1. `grep` for stale references to the moved `testdata`, `writeProcEntry`, the removed constants and `SOURCES.md`. My context held the edited files but not the rest of the repository.
