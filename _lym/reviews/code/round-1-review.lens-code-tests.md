```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test that fails if it breaks.

**Behaviour → pinning test**

Hub workspace:
- Layout, order, naming and stale beam files → `TestHubWorkspaceLayout`; engine reads in `TestRegenerateHubWorkspace`.
- No builder writes nothing → `WritesNoWorkspaceFileWithNoBuilderInstalled`.
- `Check` runs before the lock, with no prefix → ideengine `FailsOnUnreadablePrimeSettingsAndWritesNoFile`.
- Write, mark, remove, record → `TestRegenerateHubWorkspace_WritesTheBuiltFiles`.
- Builder contents → `TestBuildWorkspaceFile`.
- Verbs regenerate, rollbacks included → `TestFabricVerbsRegenerateHubWorkspace`.
- `Written` in the reset work check → `TestCloneReset_CountsTheEditorFilesAsLyms`.
- Binary installs the seams → `TestBinary_RunsFabricVerbsWithTheSeamsInstalled`.
- `build workspace[ of beam]:` wraps → none (bound declared by the plan).
- Beam with an unreadable anchor is described with an empty anchor → none in the engine (F6).

Pure rules:
- Exclude lines and name sets → `TestExcludeLines`, `TestJunctionNameSets`.
- Junction, scratch and unwire → `TestJunctionRules`, `TestReconcile_ScratchLink`, `TestWireJunctions_*`, `TestUnwire_*`.

Pair branch:
- Read order → `TestPairBranchFlow`, `TestPairTaskBranch_ReadsThePairItself`.
- Engine ambiguity error → none (F4).

Add:
- Flow order and stops → `TestAddFlow`; success reads and mutations → `TestAdd_WiresJunctionsEagerly`.
- Rollback list → `TestAddRollback`; on disk → `TestMutationRecord_AddRollback…`; origin-taken code branch → `TestAddRollback_AdoptedWarpBranchLocalCopyDeleted`.
- Pre-existing records branch survives a rollback → core row only (F2).
- Typed errors:
  - `ErrBranchExists`, `ErrSourceDirty`, `ErrTaskPathTaken`, records-side `ErrNotLive` and records-side held branch → existing tier1 tests.
  - Task-side `ErrNotLive`, `ErrRecordsWorktreeNotPair` and task-side held branch → none (F3).
- Failed origin-record read wrapped as `read adopted origin record` → core row only (F6).
- Unsupplied seam refusal → `TestRunRecordVerbs_RefuseAnUnsuppliedSeam`.
- Hold span → `TestAdd_HoldsTheCallersLock`.

Checkout:
- Flow → `TestCheckoutFlow`; success → `TestCheckout_RefusesAnotherAnchor`.
- Adopted-branch rollback → `TestCheckout_FailureDeletesWeftBranchAdoptedFromOrigin`.
- Merge refusal → `mergesiblings_integration_test.go`.
- Refresh-failure error → core flag only (F5).

Clone:
- Flow, rules and causes → `TestCloneFlow`, `TestCloneRules`.
- Success → `TestCloneHub_AnchorAdoptPath`; teardown → `StrictAbort` and `AnchorGuard`.
- Seed → `TestCloneSingleRepo_*`.
- Supplied `--shortname` grammar refusal → none (F1).

**Findings**

**F1. MEDIUM, design, `internal/fabricengine/cloneflow.go:220` (`validateShortname`).**
- **Summary:** no test makes a clone with a grammar-breaking `--shortname`, so removing the engine's `agentname.ValidateShortname` call at any of its three sites (`readProbe`, `readCode` for a seed, `readBoardRecords` for a join) fails nothing, and a clone would record an invalid shortname.
- **Cause:** `TestResolveEffectiveShortname`, whose invalid row card 10 kept for this reason, was deleted. The named holder, `TestCloneFlow/InvalidShortnameAheadOfADifferingRecord`, hands the rule a made-up `ShortnameErr`.
- **Evidence:** diff 022 (`shortnamebinding_test.go` deletion), diff 008 (`cloneflow_test.go`); a grep of fabricengine and fabriccli tests finds no invalid value.

**F2. MEDIUM, design, `internal/fabricengine/add.go` (`undoRecordsWorktree`, and `readBranches` setting `RecordsBranchExists`).**
- **Summary:** no test on a real hub fails an add over a records branch that already existed. If the runner's `action.Ref != ""` became `true`, or the engine stopped setting `RecordsBranchExists` (zero value `false`), a failed add would `git branch -D` the user's records branch, unpushed history included, with every test green.
- **Cause:** `TestAddRollback_AdoptedWeftBranchSurvives` and `_LiveWeftFromOrigin` were deleted. The tier0 rows hold only which `Ref` the rule lists, and the remaining tier1 rollbacks delete branches the add itself made.
- **Evidence:** diff 012 (deletions), diff 011 (`undoRecordsWorktree`), diff 005 (`AddRollback`).

**F3. MEDIUM, design, `internal/fabricengine/add.go` (`verdictError`).**
- **Summary:** three typed-error mappings lost their only tests: `AddRefusalTaskNotLive` → `*ErrNotLive{Records:false}`, `AddRefusalRecordsWorktreeNotPair` → `*ErrRecordsWorktreeNotPair`, and a held task branch → `*ErrAdoptLocalCheckedOut{Records:false}`. `battencli` acts on these types, and a `TestAddFlow` kind row does not hold the engine's mapping.
- **Note:** this contradicts the plan's shared decision that a tier1 test goes only when no assertion of it pins an error mapping.
- **Evidence:** base `add_adoptonly_integration_test.go:213`, `:358` and `:393` are gone at HEAD. HEAD's only `requireNotLive` call is the records side (`:212`).

**F4. LOW, design, `internal/fabricengine/pairbranch.go` (`runPairBranch`).**
- **Summary:** nothing pins the engine turning the verdict's `ambiguous` list into the "more than one pair of slug … under other prefixes" error. Without that check, `PairTaskBranchOrOrigin` silently returns the current prefix's name.
- **Note:** the base had no test of it either; the diff moves the decision across a new core/engine seam.
- **Evidence:** diff 021; grep for `more than one pair` finds no test at base or HEAD.

**F5. LOW, design, `internal/fabricengine/checkout.go` (`verdictError`).**
- **Summary:** nothing pins the engine's "checkout to %q completed, but refreshing the correspondence index failed" error on a failed refresh. `TestCheckoutFlow` pins only the `refreshFailed` flag and that no inverse is listed.
- **Note:** also untested at the base.
- **Evidence:** diff 013; grep at base and HEAD finds no test.

**F6. NIT, design, `internal/fabricengine/add.go` (`verdictError`) and `hubworkspace.go` (`hubWorkspaceFiles`).**
- **Summary:** two engine mappings the diff rewrote have no test: the `read adopted origin record: %w` wrap, and the empty `Anchor` given to a beam whose anchor cannot be read. Only the core and builder sides are pinned.
- **Evidence:** diffs 011 and 018.

**Tool calls**
1. Grep of HEAD tests for the pair ambiguity, checkout errors and callers, add rollbacks and typed add errors: the manifest did not cover those test files.
2. `git grep` at base and HEAD for the same pins, residual-hub and derived-clone texts: the base test files were not in context.
