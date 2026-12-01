```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions** (board entry T6 `## Goal`; the record has no `Added after Discussion` entries):
- **G1**: delete every engine scenario test whose rule a `fabriccore` row covers.
- **G2**: keep about one real-repository test per action kind and one per flow shape.
- **G3**: cap `hubforge` and `gitkit` builder calls in `internal/fabricengine` with a test, so new engine tests do not regrow the suite.
- **Operator decision**: fabric's run time, its tests above all, must come down. G1–G3 serve it.

**Per change:**
- **C1, deleted tests, subtests and table rows** across the `internal/fabricengine` test files (diff pieces 001–007) → G1.
  - This includes the tier0 rows of `pushowed_test.go`, whose class rule `fabriccore.IsOwedClass` decides (`pushanchored.go:60`).
  - It also includes the trimmed `structuraldirs_test.go`, whose name sets `fabriccore/namesets_test.go:14` pins.
- **C2, helpers, fixtures and `export_test.go` accessors removed**, plus the narrowed `buildReconcileFixture` and `newDivergedWeftFixture` signatures and their call sites in `parenttips`, `pull` and `worktreeseam` → forced by C1.
- **C3, tables or subtest groups left with one case flattened** (`TestAdd_LiveLocalWeftAgainstOrigin`, `TestTaskBranchSlugs`, `TestCloneHub_ResetSubpathCheckReadsRecordedAnchor`, the pushanchored `Deferred_UncommittedChangeOnAReplayedPath`, `TestReconcile_RefusesEmptyAnchorMarker…`, the clone single-repo `wantReset` assertion) → forced by C1.
- **C4, file-header and doc-comment rewrites in kept tests** (cleanup_primary, codetip, commit, diff, dotlymjunction, hubpull, markbeam, pairbranch, shortnamebinding, warpbinding, warpexclude and others) → forced by C1, since the old text named deleted cases.
- **C5, `builderbudget_test.go`** (`builderCallCap`, `builderCalls`, `TestBuilderCalls`, `TestEngineTests_StayWithinTheBuilderCallCap`) → G3.
- **C6, `doc.go` test-layout lines and the `pattern/PATTERN-fabric-core.md` Tests bullets** → forced by C1 and C5, as the rule documents they make stale.
- **C7, commit 01ef7cf, comment line breaks** → forced by C1 and C4 (comment lint).

**Per decision:**
- G1 → C1, with C2, C3, C4 and C7 forced by it.
- G2 → partly built; see the finding below.
- G3 → C5, with C6.
- No change traces to no decision.

**Findings**

1. **MEDIUM, decision.** Location: `_lym/landing/summary.md:32-40`, and the diff as a whole.
   - Summary: goal point G2 is not reached. The board entry's Idea asks for engine tests kept to about one real-repository test per action kind and one per flow shape. The diff removes 29 of 499 top-level tests and about 170 of 2,195 builder calls, roughly 8%. The change description itself says "the cut is far smaller than one test per action kind and flow shape would give."
   - The writer's reason is that the remaining tests pin rules with no core row, git reads, guards or flows. Moving those rules into `fabriccore` first is a step the entry did not ask for, so only the parent can rule whether the narrower outcome closes the task or needs a follow-up.
   - Fix: leave the code as it is and defer to the run's parent. The parent either accepts the partial collapse or files a board note for a new task that moves the remaining rules into `fabriccore`, then deletes their engine tests.
   - Evidence: the board entry body, "keeping about one real-repository test per action kind and one per flow shape" (`lym board get` output); `_lym/landing/summary.md:24-25` and `:39-40`.

**Tool calls:**
1. I grepped `internal/fabriccore` for the owed classification, `namesets_test.go`, the tiers of `pushowed_test.go` and `unwire_test.go`, and `IsPushOwed`. My context lacked whether the trimmed tier0 tests trace to a core row, which decides whether C1's tier0 deletions trace to G1.
