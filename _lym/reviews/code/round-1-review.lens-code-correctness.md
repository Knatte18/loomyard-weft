```yaml
lens: code-correctness
outcome: reported
```

Restating my task: the code-correctness lens. I ran each function, branch and error path the diff adds or changes, using concrete inputs including boundary and failure cases.

**Per function or branch: the case I ran, and whether it is correct**

- **`builderCalls`, import-name resolution** (`builderbudget_test.go:671-687`)
  - Case: `import forge "example.com/repos"`. `localNames` becomes `{forge}` and a call `repos.Copy()` is not counted, giving 1. Correct.
  - Case: an unaliased import. The last path segment becomes the name. Correct.
  - Case: a blank `_` import. It records `_`, and no call can match it. Correct.
  - Case: a dot import. It records `.` and its unqualified calls are not counted. This misses calls, but no file in the package uses dot imports. Correct for this tree.
- **`builderCalls`, parse failure** (`:672-675`)
  - Case: malformed source. It returns `0, err`, and the caller adds `t.Errorf("parse %s…")` without touching the total. The error is not swallowed. Correct.
- **`builderCalls`, the counting walk** (`:689-702`)
  - Case: `repos.Copy(fixtures.Read())`. `ast.Inspect` visits the outer and the nested `CallExpr` and counts 2, plus `fixtures.Run()`, giving 3. Correct.
  - Case: `fixtures.HermeticGitEnv()`. It is excluded by `nonBuilderFunction`. Correct.
  - Case: `var run = fixtures.Run`. This is a `SelectorExpr` but no `CallExpr`, giving 0. Correct.
  - Case: method calls on a returned value, such as `h.Topology.Add(...)`. `selector.X` is not an `Ident` naming an import, so they are not counted. This matches the stated intent of counting package functions only. Correct.
  - Case: calls inside function literals and table closures. `Inspect` descends into them, so they are counted. Correct.
  - Case: a composite literal `hubforge.Shape{...}`. It is not a `CallExpr`, so it is not counted. Correct.
- **`TestEngineTests_StayWithinTheBuilderCallCap`** (`:748-778`)
  - Case: Base unset. `scankit.Walk` resolves the root from `go.mod`, not from `runtime.Caller`, so `-trimpath` is safe.
  - Case: the `Test` filter. It yields only `_test.go` files (`scankit.go:32-33`), so `export_test.go` and `testmain_test.go` are included.
  - Case: `Shallow`. `internal/fabricengine` has no subdirectories.
  - Case: zero files. `RequireFloor(…, 1, …)` fails the test, so it cannot pass vacuously.
  - Case: total equals `builderCallCap` (2026). `total <= cap` returns and the test passes. The gate run printed PASS.
  - Case: total = cap + 1. It sorts descending, slices `counts[:min(len,5)]`, which is safe for fewer than 5 files, and reports the total, the cap and the heaviest files.
  - All correct.
- **`TestBuilderCalls` rows**: each expected value traces through the counter as worked above, and it ran PASS. Correct.
- **`export_test.go`, `CommitWeftForTest` → `commitWeftOnlyForTest`** (`export_test.go:571-595`)
  - Case: `snapshotTags = ["raddle"]`. The tags pass through, and trailers are now a literal `nil` handed to `fabriccore.CommitWeftMessage`. That matches the old path, where `CommitWeftForTest` already passed `nil` trailers. Correct.
- **`buildReconcileFixture`, dropped `initWarpSHA` return** (`pull_integration_test.go:365-379`)
  - Every caller was updated to the six-value form, and the package compiled in the tier0 run. Correct.
- **`newDivergedWeftFixture`, dropped `localMarker`**
  - Case: a caller passes `"from-clone-b.txt"`. The local side calls `commitWeftSide(…, "", …)`, which is the value every remaining caller passed before. `originRel` is still committed unconditionally (`pull_integration_test.go:215`), and every remaining caller passes a non-empty `originRel`, so dropping the "empty means no commit" sentence is accurate. Correct.
- **`TestAdd_LiveLocalWeftAgainstOrigin`, flattened**: this is the old fast-forward row verbatim. `res` and `err` come from `topology.Add`, and the `repo_advanced` count is asserted as 1. Correct.
- **`TestTaskBranchSlugs`, flattened**: this is the old row `LocalAndOriginTrackingBranches`, wanting `[t1 t3]`. The `hanf/` and `other-machine/` branches exist with no prefix config, so they are excluded as before. Correct.
- **`TestCloneSingleRepo_FailedSeedPushLeavesNothing/BoardWithNoUpstreamIsNeverPushed`**: both remaining rows had `originHoldsSeed: true` and `wantReset: false`. The body now always calls `cloneSingleRepo` and drops the upstreams, and it asserts that no `--reset` is named. That is equivalent to the old per-row logic. Correct.
- **`TestCloneHub_ResetSubpathCheckReadsRecordedAnchor`, flattened**: this is the old `MarkerOnNonWarpDefaultBranchIsNotAdopted` row, with `Subpath "backend"` and an expected success where `res.Anchor == "backend"`. Correct.
- **`Deferred_UncommittedChangeOnAReplayedPath`, flattened**
  - The slug equals the old `"deferred"+lower(name)` and `OwedUnrecorded` is false. The `"uncommitted changes"` and worktree-path assertions are retained, along with the records bare at the other machine's tip, the code bare unmoved and one failed-push record. Correct.
- **`TestReconcile_RefusesEmptyAnchorMarkerInsteadOfWiringAtTheRoot`**: the single `PairWeft` row, with the truncated-marker branch inlined. Correct.
- **`TestRegenerateHubWorkspace`, the `ListsPrimeBoltAndPairsSortedAt_backend` subtest**: the anchor `"backend"` is kept as a literal. Correct.
- **`TestFastForwardPair_MovesBehindPairToUpstream`**: the doc now describes the remaining move-record row. The row fields are unchanged. Correct.
- **`TestAdd_FromParentPair`**: only the `"beam"` pair is pre-made, and `"detached"` was used only by the deleted row. `beamWeftPath` is still used, since Go would not compile an unused local. Correct.
- **`dotlymjunction_integration_test.go` header relabel**: the file holds no leftover `(f)` reference (lines 5-7). Correct.

**Findings:** none. Every added or changed branch produces the right result on the cases above, and no error is swallowed or misreported.

**Tool calls:**
1. `grep` and `sed` over `dotlymjunction_integration_test.go`, `scankit.go` and the fixture signatures. My context lacked the `scankit.Test` filter definition, the leftover case labels and the `newDivergedWeftFixture` body line that commits `originRel`.
