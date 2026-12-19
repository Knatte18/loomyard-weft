# Card 12 — fabriccore-engine-misc-rules

**Create:**
- `internal/fabriccore/rescue.go`
- `internal/fabriccore/rescue_test.go`
- `internal/fabriccore/leftovers.go`
- `internal/fabriccore/leftovers_test.go`
- `plan:internal/fabriccore#RescueFacts` -> `type RescueFacts struct`
- `plan:internal/fabriccore#RescueAnswer` -> `type RescueAnswer struct`
- `plan:internal/fabriccore#RescueChoice` -> `func RescueChoice(f RescueFacts) RescueAnswer`
- `plan:internal/fabriccore#RescuedBranch` -> `func RescuedBranch(codeSide, marked, stands bool, marker, checkedOut string) string`
- `plan:internal/fabriccore#ChangedConfigFiles` -> `func ChangedConfigFiles(configRels, sinceFork, fromParent []string) []string`
- `plan:internal/fabriccore#EmptiedDirs` -> `func EmptiedDirs(deleted, tracked []string) []string`
- `plan:internal/fabriccore#LeftoverIgnoreFile` -> `func LeftoverIgnoreFile(path, mode string, emptied []string) bool`
- `plan:internal/fabriccore#ArchiveTagFacts` -> `type ArchiveTagFacts struct`
- `plan:internal/fabriccore#ArchiveTagAction` -> `type ArchiveTagAction int`
- `plan:internal/fabriccore#ArchiveTagChoice` -> `func ArchiveTagChoice(f ArchiveTagFacts) (ArchiveTagAction, string)`
- `plan:internal/fabriccore#ArchiveTagNamespaceFacts` -> `type ArchiveTagNamespaceFacts struct`
- `plan:internal/fabriccore#ArchiveTagNamespace` -> `func ArchiveTagNamespace(f ArchiveTagNamespaceFacts) ArchiveTagNamespaceSource`
- `plan:internal/fabriccore#ArchiveTagNamespaceSource` -> `type ArchiveTagNamespaceSource int`
- `plan:internal/fabriccore#PairCompleteFacts` -> `type PairCompleteFacts struct`
- `plan:internal/fabriccore#PairIncompleteReason` -> `func PairIncompleteReason(f PairCompleteFacts) string`
- `plan:internal/fabriccore#CodeWorktreeSkip` -> `func CodeWorktreeSkip(prunable, dirGone, siblingMissing bool) (bool, bool)`
- `plan:internal/fabriccore_test#TestRescueChoice` -> `func TestRescueChoice(t *testing.T)`
- `plan:internal/fabriccore_test#TestEngineReadRules` -> `func TestEngineReadRules(t *testing.T)`

**Edit:**
- `internal/fabricengine#PushRescue`
- `internal/fabricengine#rescuedBranch`
- `internal/fabricengine#ReadConfigChanges`
- `internal/fabricengine#emptiedDirs`
- `internal/fabricengine#writeIgnoreFilesAt`
- `internal/fabricengine#createTagAt`
- `internal/fabricengine#archiveTagNamespaceAt`
- `internal/fabricengine#PairComplete`
- `internal/fabricengine#PairCompleteAt`
- `internal/fabricengine#CodeWorktrees`
- `internal/fabricengine_test#builderCallCap`
- `internal/fabriccore_test#TestOwnerArchiveRules`
- `internal/fabricengine/doc.go`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `11-fabriccore-host-git-rules`

**Intent:**
Move the remaining fabric-verb rules D3 names in `internal/fabricengine` into `internal/fabriccore`, and lower the engine's builder cap (D7).
The engine reads the facts in the order it reads them today and acts on the answer; each refusal keeps its words.

- `rescue.go`: `RescueChoice` holds `PushRescue`'s choices (lock not taken defers; no name takes `RescueBranchName`; a rejected push is moved; a transport failure defers; the ref is set only when the namespace differs).
  `RescuedBranch` holds `rescuedBranch`'s rule that on the code side a standing detach marker wins over the checked-out branch.
- `configchanges.go`: `ChangedConfigFiles` holds `ReadConfigChanges`'s rule (no config paths short-circuits; a file counts when it changed since the fork point and differs from the parent tip).
- `leftovers.go`: `EmptiedDirs` holds `emptiedDirs`' rule (a directory that lost a file and holds no tracked file); `LeftoverIgnoreFile` holds `writeIgnoreFilesAt`'s (a `100*`-mode `.gitignore` on an emptied directory's chain).
  `leftoverFiles`' Lstat and `.git` checks are reads and stay.
- `archive.go`: `ArchiveTagChoice` holds `createTagAt`'s create, keep or refuse ("archive tag %q already exists at %s, not the %s tip %s"); `ArchiveTagNamespace` holds `archiveTagNamespaceAt`'s choice of the store's, the identity or the records-code-tags namespace.
  `OwnerTipToArchive` already holds the owner archive's tip choice and stays.
- `fabric.go` and `codeworktrees.go`: `PairIncompleteReason` holds `PairComplete`'s and `PairCompleteAt`'s reasons in order (the other-side worktree is missing, the junction reason, the origin record is missing);
  `CodeWorktreeSkip` holds `CodeWorktrees`' skips (prunable, directory gone, missing sibling with a warning).
- `revert.go`, `slug.go` and `boltpushretry.go` stay, and `refscanner.go` stays (D3).

Tests, tier0 in package `fabriccore_test`, literal expected values:
`internal/fabriccore/rescue_test.go` is tier0.
`internal/fabriccore/leftovers_test.go` is tier0.
`TestRescueChoice` in `rescue_test.go` (rows for `RescueChoice` and `RescuedBranch`);
`TestEngineReadRules` in `leftovers_test.go`, one `{name, got, want any}` table compared with `reflect.DeepEqual`, with rows for `ChangedConfigFiles`, `EmptiedDirs`, `LeftoverIgnoreFile`, `PairIncompleteReason` and `CodeWorktreeSkip`,
since `TestJudgePairHealth`'s loop calls `JudgePairHealth` alone and cannot run rows of other functions;
`ArchiveTagChoice` and `ArchiveTagNamespace` join `TestOwnerArchiveRules`, which groups each rule under a `t.Run` of its own, as two new `t.Run` subtests, each a table.
The two new tests and two new subtest calls raise the package's count: when they take it past its merge-base count, raise it with `lym gate baseline raise github.com/Knatte18/loomyard/internal/fabriccore --reason <why>` naming them, and add the line to the figures file (D8).

`internal/fabricengine_test#builderCallCap` is set to the builder call sites the package's test files hold after this card, the count `TestEngineTests_StayWithinTheBuilderCallCap` reports, which is no higher than 65 (D7);
no engine flow is cut (D1), so this is the engine's post-cut count.
`internal/fabricengine/doc.go` says, where it describes these rules, that fabriccore decides them and the engine reads and acts.
The new tables and rows add under 0.2 seconds to one tier0 run.

**ImpactSummary:** Ten fabricengine functions take their choice from fabriccore with unchanged signatures and words; the engine's builder cap and doc follow, and no caller outside fabricengine changes.

**Commit:** 12: Move fabricengine's rescue, config, leftover, archive and pair-complete rules into fabriccore
