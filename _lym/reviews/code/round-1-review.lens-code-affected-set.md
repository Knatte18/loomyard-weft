```yaml
lens: code-affected-set
outcome: reported
```

Affected-set review: what the diff's changes force outside the lines it touches.

**Per change, the affected set:**
- **`buildReconcileFixture` drops `initWarpSHA`.** Every remaining caller is updated: `parenttips`, `pull`, `worktreeseam`. The doc comment is updated too. Covered.
- **`newDivergedWeftFixture` drops `localMarker`.** All callers in `pull_integration_test.go` are updated, and so is the doc comment. Covered.
- **`export_test.go`: `WeftForTest` and `CommitWeftWithTrailersForTest` removed, `commitWeftOnlyForTest` narrowed.** No remaining reference to either removed accessor; `CommitWeftForTest`'s callers are unchanged. Covered.
- **Test helpers and constants removed** (`liveWayForward`, `addRawWarpWorktree`, `installUpdateHook`, `withEarlierLayoutBranch`, `mustRemoveOrigin` and others). No caller is left in `internal/fabricengine`. The same names in `internal/hardenshed` and `internal/fabriccli` are separate symbols of their own packages. Covered.
- **Deleted test functions, named elsewhere in the repo:**
  - `pattern/PATTERN-single-repo-hub.md:15` still names the deleted `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout` as holding a rule. **Not covered.**
  - `docs/research/**` and `docs/benchmarks/test-redundancy.md` name deleted tests too. Both are measurement reports, which stale by design, so this is no finding.
- **File headers and doc comments of edited test files** (add_*, cleanup*, codetip, commit, diff, dotlymjunction, hubpull, markbeam, midmerge, originjudge, pull, parenttips, pusherreads, pushanchored, recordslayout, reconcile_stale_registration, shortnamebinding, structuraldirs, warpbinding, warpexclude, and the `testtiming:keep` reasons): rewritten to match what remains. Covered.
- **`doc.go` test-layout paragraph:** it now states the package's real-repository tests "are one per action kind and one per flow shape". The diff does not make that true: the change description itself says most of the package was kept and the cut is far smaller. **Not covered.** `builderbudget_test.go:1-2` has the same claim.
- **`pattern/PATTERN-fabric-core.md` Tests section:** adds the deletion rule and the cap, naming `TestEngineTests_StayWithinTheBuilderCallCap`, which exists. The `PATTERN.md` index line needs no change. No declared PATTERN changes are listed, so none are checked. Covered.
- **Commit messages:** no `Pattern-Departure:` or `Loosened-Check:` trailers. Nothing to judge under departures; the Loosened-check rubric item belongs to the tests lens and the handler.
- **Change description claim** that "a table or subtest group left with one case was flattened into a plain test body": not borne out.
  - `TestReconcile_RefusesEmptyAnchorMarkerInsteadOfWiringAtTheRoot` keeps a one-row table (`reconcile_empty_anchor_integration_test.go`, single `PairWeft` row).
  - `TestRefusedPushStands` keeps a one-row table (`pusherreads_integration_test.go`, single `RecordOfTheCodeBranchOfADetachedPairStands` row).

**Findings:**

1. **MEDIUM**, consistency, `pattern/PATTERN-single-repo-hub.md:15`. The rule document still names the deleted `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout` as one of the two tests that hold the prime-records-branch rule "over both layouts". The surviving `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable` covers only the failed-read case. Evidence: `pattern/PATTERN-single-repo-hub.md:15`; deletion in `cleanup_primary_integration_test.go` (diff 001, lines 873-946); surviving test at `internal/fabricengine/cleanup_primary_integration_test.go:22-27`.
2. **MEDIUM**, consistency, `internal/fabricengine/doc.go:750`. The new sentence "The real-repository tests here are one per action kind and one per flow shape" describes a state the diff does not reach. The change description says most of the package is kept and the cut is far smaller than one per action kind and flow shape. Evidence: diff 001, lines 665-668; `_lym/landing/summary.md:32-40`.
3. **LOW**, consistency, `internal/fabricengine/builderbudget_test.go:1-2`. The file header makes the same claim ("so the real-repository tests stay one per action kind and one per flow shape"). The tree does not hold that shape, so the header describes the cap's purpose as a fact. Evidence: diff 001, lines 636-637; `_lym/landing/summary.md:39`.
4. **LOW**, consistency, `internal/fabricengine/doc.go:751`. The package doc now states where another package's tests go ("A rule is tested as a table row in `internal/fabriccore`"). `PATTERN-code-conventions` says a package's `doc.go` documents only that package; the rule already lives in `PATTERN-fabric-core.md`'s Tests section. Evidence: diff 001, line 667; constraints list, `PATTERN-code-conventions`.
5. **LOW**, consistency, `_lym/landing/summary.md:11`. The claim that "A table or subtest group left with one case was flattened into a plain test body" is contradicted by the two one-row tables named above. Evidence: diff 005, lines 636-640; diff 005, lines 559-561.

**Tool calls:**
- `git grep` for deleted test names and helpers across the repo, run twice. The first run failed on the `_lym` pathspec exclusion. My context held only test-file references within `internal/fabricengine`.
- Filtered that output, which was too large to read whole, to the hits outside research docs.
- Read `pattern/PATTERN-single-repo-hub.md:8-20`, the `PATTERN.md` index lines and the surviving cleanup test's header. My context lacked the line naming a deleted test and that test's scope.
- `git grep` for the deleted file names (`mergestage_integration_test.go`, `structuraldirs_test.go`) and `testtiming:keep` references in docs. My context lacked repo-wide references to deleted files.
