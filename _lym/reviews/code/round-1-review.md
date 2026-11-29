---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    location: internal/fabriccore/mergeflow_test.go:21
    summary: "Fabric test code grows by 745 lines over the range, though the added entry and the acceptance criteria require each part to shrink it"
    fix: "Choose one. (a) Cut until the added test lines of internal/fabricengine, internal/fabriccore and internal/fabriccli together are fewer than the removed ones: delete near-duplicate rows and repeated fixtures in internal/fabriccore (mergeflow_test.go, merge_test.go, takeover_test.go, handover_test.go) and further engine tests those tables hold, keeping the flow tables and seam tests the plan requires, and list each cut in the commit message. (b) Defer to the run's parent to accept the growth. Unverified: that (a) can reach a net cut while keeping every required row."
    origin: lens:code-scope
  - id: F2
    severity: BLOCKING
    class: consistency
    location: internal/testkit/takeoverkit/doc.go:1
    summary: "takeoverkit is left with one importing package, which PATTERN-test-isolation bars, and its package doc still says fabricengine's tests use it"
    fix: "Move WriteTakeover into internal/pairteardown/handover_integration_test.go (its one caller) and delete internal/testkit/takeoverkit. In the same change drop the takeoverkit row of docs/research/no-fake-other-modules.md (line 58), and in docs/research/no-fake-other-modules/loom-landing.md retarget the row at line 147 to the moved helper and remove the testkit/takeoverkit section at line 189."
    origin: lens:code-affected-set
  - id: F3
    severity: BLOCKING
    class: design
    location: internal/shedengine/takeoverrun_integration_test.go:302
    summary: "The new shed test hand-writes board.json (a marshalled boardengine.Task framed by boardkit.BoardFile) to end a run, a stand-in PATTERN-test-stand-ins and D12 bar"
    fix: "In the row ARunOriginEndedAndARunHandedOverAreBothSetAsideInOneReplay, write the done entry through the board's own writer, as internal/orchcli/underadopt_integration_test.go does: boardengine.LoadConfig on the hub's board dir, set cfg.Path, then boardengine.New(cfg).UpsertTask, and make sure origin's board branch holds it. Drop the json.Marshal, boardkit.BoardFile and gitkit.CommitOnBare lines. Plan card 4 asked for the hand-framed form; the PATTERN rule wins over it. Unverified: that UpsertTask accepts a done status and that its write reaches origin without a separate push."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/fabricengine/integrateweft_integration_test.go#TestIntegrateWeft
    summary: "Deleted engine rows leave two wirings unpinned (the marker name and Skipped list in replay, and ReadTaskPatch applying skip to untracked files), with no Loosened-Check trailer for either"
    fix: "Extend existing rows rather than add tests. In TestIntegrateWeft give one kept row a local commit that changes lymcwd.AnchorFileName and assert it lands in Skipped, not Replayed. In TestFabric_ReadTaskPatch give the TrackedFileOfSkippedNameCounts row an untracked file named by its skip list and assert it is absent. If either is left out instead, add a Loosened-Check trailer naming the removed assertion and a measured cause."
    origin: lens:code-tests
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/pairteardown/handover.go#readOriginBattenStatus
    summary: "No test reaches the new `parse <at>` decode error in pairteardown or adoptcli, the printed text the added entry on origin record readers exists to keep"
    fix: "Add one row to an existing hub test in internal/pairteardown that commits an unparseable batten record on origin and asserts the error of HandOverOwnedElsewhere holds `read its batten record on origin: parse <tree path> at <tip> in <records worktree>`. Cover the adoptcli OriginRun closure the same way in an existing adoptcli hub test. Unverified: which existing test in each package fits best; the test files were searched for the message only."
    origin: lens:code-tests
  - id: F6
    severity: MEDIUM
    class: design
    location: internal/fabricengine/merge.go#runMerge
    summary: "New engine glue has no engine test: failed merge start, the no-fast-forward start runner, a refused continue's conflict list, and the composed hand-over and takeover errors"
    fix: "Add assertions at the lowest tier that reaches each. A tier0 table in internal/fabricengine over handOverError for lost lease, other error, way forward and plain stop. In TestMergeLifecycle_Snapshot, call continue before staging and assert the result's Conflicts. Give an existing Merge test NoFastForward and assert the two-parent commit. Add one case where an untracked target file makes the merge start fail, asserting the `merge attempt failed` error and that no record remains. In TestTakeOverRun assert the archive-failed wrap in one case. Unverified: that an untracked file makes gitrepo.MergeStart return an error."
    origin: lens:code-tests
  - id: F7
    severity: LOW
    class: design
    location: internal/fabricengine/mergelifecycle_integration_test.go:44
    summary: "The lifecycle seam test asserts phases and mutations but no snapshot fact, while the acceptance criteria ask each seam test to assert the snapshot its phases read"
    fix: "In TestMergeLifecycle_Snapshot, have the run helper return the snapshot and assert its Merge facts for the continue and the abort: the record read under the lock, the conflict lists, and the recorded-merge and landed-conclude facts."
    origin: lens:code-tests
  - id: F8
    severity: LOW
    class: consistency
    location: docs/research/no-fake-other-modules/fabric-batten.md:14
    summary: "The stand-in inventory still lists shedengine.Takeover literals and takeoverkit.WriteTakeover in fabricengine tests that no longer hold them"
    fix: "Delete the table row at line 14."
    origin: lens:code-affected-set
  - id: F9
    severity: LOW
    class: consistency
    location: internal/fabricengine/mergeerrors.go:126
    summary: "ErrUnmergeableState has no producer left, yet its doc, mergeresolve's errors.As arm and comment still say MergeIn returns it"
    fix: "Delete the type and its Error method, its row in internal/fabricengine/mergeerrors_test.go (line 47), the unmergeable arm and the comment sentence about it in mergeInErrorResult (internal/mergeresolve/mergeresolve.go), and the `unmergeable state` row in internal/mergeresolve/mergeresolve_test.go (line 329). Name the two removed test rows in a Loosened-Check trailer."
    origin: lens:code-affected-set
  - id: F10
    severity: NIT
    class: consistency
    location: internal/fabricengine/takeoverwrite.go#keepingLastError
    summary: "keepingLastError wraps the runners of the merge, hand-over and discard flows too, but lives in the takeover writer's file"
    fix: "Move keepingLastError, unchanged, to internal/fabricengine/executor.go beside actionRunner."
    origin: handler
---

### [BLOCKING] Fabric test code grows instead of shrinking

**Location:** `internal/fabriccore/mergeflow_test.go:21` and the other new core test files.
**Issue:** `git diff --numstat` over the `_test.go` files of the range gives `internal/fabricengine` +539 −1641, `internal/fabriccore` +1726 and `internal/fabriccli` +122 −1, a net of +745 lines.
The added entry "The restructure cuts fabric's test code, it does not only move it" says review raises a part whose test code grows or barely shrinks, and the acceptance criteria repeat it.
The plan also requires a core table for every flow, so whether to cut further or accept the growth is open.

### [BLOCKING] takeoverkit has one user left

**Location:** `internal/testkit/takeoverkit/doc.go:1`
**Issue:** The diff removes `fabricengine`'s only use (`plantTakeover`), leaving `internal/pairteardown/handover_integration_test.go` as the one importer.
`PATTERN-test-isolation` keeps a kit for support two or more packages share, and says a fixture used by one package stays in that package's `_test.go` files.
The package doc still says the kit serves `fabricengine`'s tests.

### [BLOCKING] New hand-written board file in the shed module's test

**Location:** `internal/shedengine/takeoverrun_integration_test.go:302`
**Issue:** The row marshals a `boardengine.Task`, frames it with `boardkit.BoardFile` (a literal `{"version":1,"entries":[...]}`) and commits it on origin's board branch.
`PATTERN-test-stand-ins` says another module's record is written by that module's own writer and that no change adds a stand-in; D12 bars the same in a receiving package.
`docs/research/no-fake-other-modules/fabric-batten.md` already lists this shape as a standing fake to be replaced by `Board.UpsertTask`.

### [MEDIUM] Two wirings lost their only engine assertion

**Location:** `internal/fabricengine/integrateweft_integration_test.go#TestIntegrateWeft`, `internal/fabricengine/taskpatch_integration_test.go#TestFabric_ReadTaskPatch`
**Issue:** The deleted marker row was the one engine assertion that a local anchor-marker commit is skipped; `TestIntegrateRules` passes its own marker `.marker`, and the kept rows assert no skip.
The two deleted skip rows were the only ones showing `ReadTaskPatch` drops a skipped untracked file; the one remaining row with a skip list holds a tracked file, so removing the `SkippedPath` call fails nothing.
Neither `a2ae4703a` nor `bbdff207f` carries a `Loosened-Check:` trailer for these.

### [MEDIUM] The kept parse-error text is untested

**Location:** `internal/pairteardown/handover.go#readOriginBattenStatus`, `internal/adoptcli/deps.go` (`OriginRun`)
**Issue:** Both callers gained a decode and a `parse <at>` wrap, and neither package has a test that reaches it.
Only the shed test asserts an `at` string, and only for `OriginParentRunStatus`.

### [MEDIUM] New engine error and runner paths have no engine test

**Location:** `internal/fabricengine/merge.go#runMerge`, `internal/fabricengine/mergelifecycle.go#MergeContinue`, `internal/fabricengine/handover.go#handOverError`, `internal/fabricengine/takeoverwrite.go#runTakeOver`
**Issue:** The method that moved the rules to core tables left the engine's own composition unpinned.
No test drives a failed `MergeStart` (`startErr` wrapping, reset and delete running), passes `NoFastForward` through the engine, or asserts that a refused continue returns its conflicted paths.
Of `handOverError` only the archive-failed branch has an engine row, and no takeover test reaches the archive wrap, the missing-record stop or the non-rejection give-up.

### [LOW] Lifecycle seam test asserts no facts

**Location:** `internal/fabricengine/mergelifecycle_integration_test.go:44`
**Issue:** The merge, takeover, hand-over and discard seam tests assert the facts their phases read; this one checks only phases, mutations and end state.

### [LOW] Stale stand-in inventory row

**Location:** `docs/research/no-fake-other-modules/fabric-batten.md:14`
**Issue:** The diff updated the row above for the same removal and left this one, which `PATTERN-test-stand-ins` points readers to.

### [LOW] Orphaned unmergeable-state error

**Location:** `internal/fabricengine/mergeerrors.go:126`
**Issue:** The diff deletes the only construction of `*ErrUnmergeableState`.
That branch could not fire before either, since `mergeIn` passed no records-side paths, so behaviour is unchanged; the type, `mergeresolve`'s arm and their comments are dead.

### [NIT] Shared runner helper sits in a concern file

**Location:** `internal/fabricengine/takeoverwrite.go#keepingLastError`
**Issue:** It serves every flow that maps a failed action to its runner's error.

## Rejected

- code-tests F9, the tracked-edit assertion in `TestMergeLifecycle_Snapshot` duplicates `TestMergeStageTracked_EditLandsInMergeCommitAndUntrackedIsListed`: it is the end state the flow's seam test is required to assert.
- Handler, the `Loosened-Check:` causes on the card 9 to 11 commits are reasons and not measurements: D6 and the cards order those tests replaced by core rows and name each holder; the removals no row or test holds are raised as F4.
- Handler, `MergeIn` now records `KindMergeStaged` before the record's second save, so a failed save keeps the entry: card 10 asks for the start runner to record it.

Behaviour equivalence of the moved flows against the base code was traced statically on their failure paths and no defect was found; no test was run in this review.
