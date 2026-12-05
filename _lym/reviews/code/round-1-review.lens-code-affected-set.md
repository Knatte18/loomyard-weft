```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what each change forces outside its own lines, covered or not.

**Per change, the set found:**

1. **`openGreen` gains the `hubGateDir` parameter.** Callers: `internal/gatecli/run.go:126`, `farmroute_integration_linux_test.go:360`, `green_integration_test.go:311` and `:319`. Covered: every caller is updated.
2. **New `hubgeom.GateDir`, and `GateSlots` now uses it.** Callers: `internal/gatecli/green.go:452`, `internal/hubgeom/gateslots.go:30`, `internal/gatecli/scopes_integration_test.go:441`. Two production sites still spell the same path by hand: `internal/gatecli/report.go:163` and `internal/cleanupcli/segments.go:144`. `internal/hubgeom/doc.go:12` names `GateSlots` only. Partly covered (finding 2).
3. **New file `green-hub.json` and its `.lock` in the Bolt gate directory.** Things that scan that directory: the holder glob (`internal/gateslot/pool.go:60`, `:427`), the wait glob (`internal/gateslot/wait.go:19`, `:66`), the priority queue directory and the run-log directory. None of them matches the new names. Covered: no collision.
4. **The green record a call reads now also holds hub entries for HEAD's tree.** Readers are `subtract`/`covered`, `carriesOverInert`/`newestWholeAncestor`, and `diffBaseGroups` (`internal/gatecli/scope.go:736-741`), which picks its green-ancestor base through `scopeCall.green`. Text that describes it:
   - `internal/gatecli/doc.go:478-487` and `:518`: updated.
   - `pattern/PATTERN-gate-slot.md`, Gate carry section: updated.
   - `internal/gateslot/doc.go:58`, `internal/gateslot/pool.go:526`, `internal/gateslot/runlog.go:108`, `internal/loomcli/hardenwiring.go:247`: still true.
   - `internal/gatecli/scopekind.go:23`: still says "the worktree's green record" (finding 1).
5. **`recordPass` writes to the hub record as well.** Covered: its doc comment is updated and its test row asserts both records.
6. **`runsCovering` lists each log once.** Its consumers are `plan.reusedFrom`, which feeds `RunRecord.ReusedFrom` (`run.go:647`, `:662`, `:786`, `farmroute.go:386`), and `plan.carriedRuns`. Covered: no doc or fixture states the old repeats.
7. **Rule documents and commits.** No declared PATTERN changes are listed in the directive, so nothing is required on that count. `PATTERN-gate-slot`'s rule line ("a tier skipped only on `lym gate test`'s green record") still holds. The commits carry no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers, and no stencil is changed.

**Findings:**

1. **LOW, consistency, `internal/gatecli/scopekind.go:23`.** The `scopeCall.green` field comment says "the worktree's green record". The record that `openGreen` returns now also holds the hub record's entries for HEAD's tree (`internal/gatecli/green.go:434-439`), and `diffBaseGroups` reads it for the green-ancestor base (`internal/gatecli/scope.go:736`). The comment is left stale.
2. **NIT, consistency, `internal/gatecli/report.go:163`.** It still builds the hub gate directory by hand as `gateslot.Dir(fabriclayout.BoltDir(location.HubPath))`, and so does `internal/cleanupcli/segments.go:144`. That is the path the new `hubgeom.GateDir` names (`internal/hubgeom/gateslots.go:17-18`), so the path is still spelled in three places.

Tool calls:
1. grep for "green record", `green.json` and `green-hub` across the repository, to find docs and comments outside the manifest that describe the record.
2. grep for `gateslot.Dir(` and `GateDir(` callers, plus the gate-directory mentions in the `hubgeom` and `gateslot` doc files, to find other spellings of the hub gate path.
3. grep for the directory scanners in `gateslot`, plus a read of `scopekind.go:18-30` and `scope.go:730-742`, to check for file-name collisions in the gate directory and to see the green-record readers in scope computation.

I created no throwaway repositories.
