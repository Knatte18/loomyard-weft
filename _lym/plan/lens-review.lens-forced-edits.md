```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits. Four findings: one BLOCKING, one MEDIUM and two LOW.

**1. BLOCKING — Card 2, re-sign of `internal/fabricengine#Fabric.commitWeftLocked`: one caller is not listed.**
- Card 2 lists `internal/fabricengine#CommitWeftForTest`, but `internal/fabricengine#CommitWeftWithTrailersForTest` also calls `commitWeftLocked` with the old argument list. Evidence: `internal/fabricengine/export_test.go:547`, `return f.commitWeftLocked(pathspec, message, trailers, opts)`.
- With the new signature `(pathspec, message, warpSHA string, allowEmpty bool)`, the package's test build breaks.
- Fix: add `internal/fabricengine#CommitWeftWithTrailersForTest` to Card 2's Edit. Its body composes the message through `fabriccore.CommitWeftMessage`, as the Intent already says for `CommitWeftForTest`.

**2. MEDIUM — Card 8, dropping the "." anchor from `internal/fabricengine_test#anchors`: the doc and comments describing the root-anchor cells go stale.**
- Every row of the sabotage-proof table names a cell at anchor ".", and those cells stop existing. The rows that cite "." are at `internal/fabricengine/livestate_doc_test.go:74,86,89,95,98,102,110,114,116`.
- Row (4) says "The clean/Cleanup/"." cell covers this protection" (primary weft branch never deleted). Row (8) names the Reset column's "." target.
- Two comments still describe both anchors:
  - `internal/fabricengine/livestate_verbs_test.go:63`: "All carry States: []string{"clean"} and both anchors."
  - `livestate_doc_test.go:139`: "Further omissions per anchor …".
- Card 8 lists only `anchors`, `TestCrossProduct` and `TestCloneHubReset`, so these become false. Add `internal/fabricengine/livestate_doc_test.go` and the `livestate_verbs_test.go` comment's member to Card 8. Its Intent should either re-anchor the sabotage rows on `backend` cells or state which sabotage proofs no longer have a cell.

**3. LOW — Card 9, placement of the guards and the scankit package doc.**
- The Intent puts the guards "in `internal/fabriccore`'s external test package beside its leaf enforcement tests". The handles are `plan:internal/fabriccore_test#…`, but the leaf enforcement tests are in the internal package. Evidence: `internal/fabriccore/leaf_enforcement_test.go`, `package fabriccore`. Either say "beside" loosely or pick the internal package.
- `internal/testkit/scankit/scankit.go`'s package doc (lines 1-5) lists what the kit does. That list doesn't cover the new import graph and closure helpers `ImportGraph`, `TestFileImports` and `Closure`. Card 9 doesn't list the file.

**4. LOW — Card 5, `internal/fabricengine#originLayout` comes to hold the core's `OriginLayout` value.**
- Its readers in `internal/fabricengine/cloneflow.go` read fields of the layout. The lookup reported `readOriginLayout` and `refuseOneURLClone` as called from `cloneflow.go`.
- If those field names or the field's shape change, the reading members are forced edits, and Card 5 doesn't list them.
- Unverified: I ran out of call budget before reading `cloneflow.go`.

Calls made:
- Grep for callers of the deleted and re-signed trailer, pathspec and move-stop helpers: my context had only the subagent summary, not the test-helper callers.
- Awk/sed for the enclosing members at `remove.go:854/942`, `pull.go:693` and `warpclean.go:57`, the `export_test.go` helpers around line 547, the package clauses of test files, and the livestate "." references: my context lacked them.
- `lym quarry resolve` on the Card 1 sample glyphs: to confirm they are quarry spellings.
- `lym quarry resolve` on every remaining listed existing glyph, filtered to failures, plus a tierlint scope check: all resolved, and tierlint scans `_test.go` files only.
- Grep for stale comments naming deleted helpers, for action-kind enumerations, and for move-record helper users: my context lacked them.
- Grep for copies of the old PATTERN-fabric-boundary rule text outside the files Card 10 edits, and for the helper reference in `handover_integration_test.go`: my context lacked them. The only copy outside them is in a research data file, a recorded prompt, which needs no edit.
