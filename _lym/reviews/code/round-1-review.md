---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/fabriccore/clonerules_test.go#TestCloneRules
    summary: "The part's fabric test code grows instead of shrinking: test files and testkit are net +1401 over the range, and fabricengine, fabriccore, fabriccli and testkit alone are net +530"
    fix: "Cut tests until `git diff --numstat 4dc99a25dc5d3e8dbaaab97f2df61598be5462c6..HEAD` over `*_test.go` and `internal/testkit/` is net negative, both for the fabric packages and with the fabric tests moved to internal/ideengine counted. Start with the duplicates: (1) delete the TestCloneRules rows CompletedHub, HubHoldingWork and HubAStoppedCloneLeft, whose refusals TestCloneFlow's WholeHubStands, HubWithWorkStands and HalfBuiltHubStands pin (the store-work way forward stays in WayForwardOfStoreWork); (2) delete TestCloneRules' RecordDiffering, pinned by TestCloneFlow's DifferingShortname, or the reverse; (3) list each underivable-name snapshot once in TestCloneFlow instead of once as a flow row and once as a cause row; (4) delete TestBuildWorkspaceFile/WorkspaceNamesTheFilesWrittenInAWorktree, whose behaviour TestCloneReset_CountsTheEditorFilesAsLyms holds. These alone do not reach a net shrink, so go on through the part's other tables and tier1 tests for rules held twice. Add the cases of F3, F4, F5 and F7 as rows or assertions in existing tests. Unverified: that each assertion kept still fails once the code it covers is broken."
    origin: lens:code-scope
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/fabricengine/cloneflow.go#createHub
    summary: "A non-reset clone no longer re-checks the hub path just before creating it, so a hub that appears during the origin probes fails with a raw mkdir 'file exists' error instead of the 'hub already exists' refusal and its way forward"
    fix: "In `cloneSteps.createHub`, before `createExclusiveDir`, when `s.facts.Options.Reset` is false and `os.Stat(action.Path)` succeeds, return the refusal the base returned there: with `hubCloneCompleted` true, `fabriccore.ExistingHubRefusal(s.facts.Cwd, action.Path, moveAsideWayForward(action.Path), cloneArgs(s.facts.Options), true, fabriccore.HubWork{})`; otherwise read `hubWorkOriginLacks(action.Path)`, return the 'hub already exists at %s, and what it holds cannot be read' error `readHub` builds when that read fails, and else pass the work with completed false. Share that choice with `readHub` rather than writing it twice. The failed create already ends the flow with no teardown."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/fabricengine/clone_onerepository_test.go#TestCloneHub_OneURLRefusals
    summary: "No test clones with a grammar-breaking --shortname any more: TestResolveEffectiveShortname was deleted, and its named holder feeds the rule a made-up ShortnameErr, so removing the engine's agentname.ValidateShortname call fails nothing"
    fix: "Add a row to the TestCloneHub_OneURLRefusals table: name InvalidShortname, a `makeBareRemote` origin, singleRepo true, shortname \"L\", no second URL, wantErrorHas \"invalid\" (covers the `readCode` site). Cover the `readProbe` site with a two-URL `CloneHub` using `Shortname: \"L\"` in TestCloneHub_ShortnameRecordLifecycle, and the `readBoardRecords` site with a join using it beside the `Shortname: \"other\"` case in clone_singlerepo_integration_test.go. Unverified: that the rows pass as written and fail once the validation call is removed; no test was run."
    origin: lens:code-tests
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/fabricengine/add_rollback_adopt_test.go
    summary: "No real-hub test fails an add over a records branch that already existed, so an engine regression in RecordsBranchExists or in undoRecordsWorktree's keep-the-branch argument would delete a user's records branch, unpushed history included, with every test green"
    fix: "Add one case to add_rollback_adopt_test.go: create the pair's records branch locally with a commit of its own (a temporary `git worktree add -b` from the prime's records branch under `mustRecordsRepoRoot`, `gitkit.CommitFile`, `git worktree remove`), plant `failAddBeforeWiring`, run `Add` with `SkipPush`, and assert the add fails and the branch still points at that commit. Unverified: that the case fails once the runner passes true for the branch delete."
    origin: lens:code-tests
  - id: F5
    severity: MEDIUM
    class: design
    location: internal/fabricengine/add_adoptonly_integration_test.go#TestAdd_AdoptOnly
    summary: "Three engine mappings from a stop kind to its typed error lost their only tests (task-side ErrNotLive, ErrRecordsWorktreeNotPair, task-side ErrAdoptLocalCheckedOut); a core row on the kind does not hold the mapping callers act on"
    fix: "Hold the three mappings of `addSteps.verdictError` on a real hub again, as the plan's rule that a tier1 test goes only when no assertion of it pins an error mapping asks: restore, or fold into one table, the TestAdd_AdoptOnly subtests for a task branch gone locally and on origin (`requireNotLive(t, err, slug, false)`), a plain directory at the records worktree path (`errors.As` to `*ErrRecordsWorktreeNotPair`) and a task branch another worktree holds (`*ErrAdoptLocalCheckedOut` with Records false). Unverified: that each fails once its mapping is broken."
    origin: lens:code-tests
  - id: F6
    severity: LOW
    class: consistency
    location: internal/fabriccore/add.go#AddRule
    summary: "AddRule names the core's action list `plan`, which D11 and its acceptance criterion reserve for the Plan row's cards"
    fix: "In `AddRule`, rename the local `plan` to `actions` at all its uses (`actions, wired := addActions(facts)`, the length check and the slice)."
    origin: lens:code-scope
  - id: F7
    severity: LOW
    class: consistency
    location: internal/ideengine/workspacefile_integration_test.go#TestFabricVerbsRegenerateHubWorkspace
    summary: "The moved checkout subtest asserts only folder names after a successful checkout where it asserted folder paths and no _portals entry too, with no Loosened-Check trailer"
    fix: "In CheckoutRenamesTheFirstFolderAndRegeneratesOnRollback, replace `requireWorkspaceFolderNames(t, path, target, \"Bolt\")` after the successful checkout with `assertFoldersAndNoPortals(t, h, path, target, \"Bolt\")`, which takes the first folder as the prime by position, and drop the comment above the old call. Unverified: that the stronger assertion passes; no test was run."
    origin: handler
  - id: F8
    severity: LOW
    class: consistency
    location: internal/fabriccore/clonerules.go#HubWorkWayForward
    summary: "HubWorkWayForward takes a hub path it discards (`_ string`)"
    fix: "Remove the second parameter of `fabriccore.HubWorkWayForward` and drop the argument in `ExistingHubRefusal`, in `hubWorkWayForward` in internal/fabricengine/clone.go (which keeps its own hubPath for `moveAsideWayForward`) and in the TestCloneRules rows that call it."
    origin: handler
  - id: F9
    severity: LOW
    class: consistency
    location: internal/fabricengine/clone.go#isEarlierLayoutLockFile
    summary: "isEarlierLayoutLockFile derives its answer by calling IgnoredPathIsWork twice on a bare base name and differencing the results, although the lock-file rule was to move into the core"
    fix: "Add an exported `IsEarlierLayoutLockFile(entry string) bool` in internal/fabriccore/clonerules.go returning `!strings.HasSuffix(entry, \"/\") && slices.Contains(earlierLayoutLockFiles, path.Base(entry))`, with a doc comment; use it in `IgnoredPathIsWork`, call it from the `ignoredWork` code in internal/fabricengine/clone.go that calls `isEarlierLayoutLockFile`, and delete the engine function."
    origin: handler
  - id: F10
    severity: LOW
    class: consistency
    location: cmd/lym/prerunseams_test.go:19
    summary: "The doc comment of TestPersistentPreRunE_InstallsSeams still names the removed workspace-content hook"
    fix: "Replace `the workspace-content hook` with `the workspace builder` in that comment."
    origin: lens:code-affected-set
  - id: F11
    severity: LOW
    class: consistency
    location: internal/fabricengine/doc.go:334
    summary: "The Required seams section says a pull and a pair push refuse a process lacking the run-records paths, and omits Add, which now does too"
    fix: "Change the sentence to `A pull, a pair push and an add refuse up front a process lacking the run-records paths.`"
    origin: lens:code-affected-set
---

Round 1 over `git diff 4dc99a25dc5d3e8dbaaab97f2df61598be5462c6..HEAD`.
The flows keep read order, rollback and error identity on the paths read, apart from the hub re-check of F2.
The blocking item is the test-size requirement the decision record added.
No test or build was run in this round; the evidence is from reading the code, searches and `git diff --numstat`.

### [BLOCKING] The part's test code grows

**Location:** `internal/fabriccore/clonerules_test.go`, and the part's test files as a whole.

**Issue:** The added entry "The restructure cuts fabric's test code" and its acceptance criterion ask each part's fabric test code to shrink, and say review raises a part whose test code grows.
Over the range, test files and `internal/testkit` are +3479 / -2078.
Per package, net: `fabricengine` -1431, `fabriccore` +1625, `internal/ideengine` +823, `fabriccli` +198, `testkit` +138, `cmd/lym` +47.
Some rules are also pinned twice.

### [MEDIUM] A hub appearing during the probes loses its refusal

**Location:** `internal/fabricengine/cloneflow.go` `createHub`; `CloneRule` in `internal/fabriccore/cloneflow.go`.

**Issue:** The base ran `else if _, err := os.Stat(hubPath); err == nil { return existingHubError(...) }` after the probes, just before `createExclusiveDir`.
The flow goes straight to `ActionHubCreate`, whose runner returns the `Mkdir` error unwrapped.
This affects the two-URL and one-repository forms without `--reset`, and D5 binds the printed refusal.
The existing hub is not harmed, since the create stays exclusive.

### [MEDIUM] The supplied shortname's validation is untested

**Location:** `internal/fabricengine/cloneflow.go` `validateShortname` and its call sites.

**Issue:** Card 10 kept the invalid-value row of `TestResolveEffectiveShortname` because validation stays in the engine.
The test was deleted whole, and `TestCloneFlow`'s `InvalidShortnameAheadOfADifferingRecord` pins only the order.
A search of the `fabricengine` and `fabriccli` tests found no grammar-breaking shortname.

### [MEDIUM] A pre-existing records branch surviving a rollback is untested on disk

**Location:** `internal/fabricengine/add.go` `readBranches` and `undoRecordsWorktree`.

**Issue:** `TestAddRollback_AdoptedWeftBranchSurvives` and `TestAddRollback_LiveWeftFromOrigin` were deleted.
The tier0 rows hold which `Ref` the rule lists, not that the engine reads the fact or honours an empty `Ref`.
The remaining real-hub rollbacks delete branches the add made.
Card 8 lists the deletion, but the record's D5 allows it only beside a test holding the assertion.

### [MEDIUM] Three typed-error mappings are untested

**Location:** `internal/fabricengine/add.go` `verdictError`.

**Issue:** The removed `TestAdd_AdoptOnly` subtests were the engine-level holders of these mappings.
`battencli` acts on the types.
The commit's trailer names the `TestAddFlow` kind rows, which never reach the engine's mapping.

### [LOW] The action list is called a plan

**Location:** `internal/fabriccore/add.go` `AddRule`.

**Issue:** D11 says code never names the core's output a plan.

### [LOW] A moved checkout assertion is looser

**Location:** `internal/ideengine/workspacefile_integration_test.go`.

**Issue:** The base subtest called `assertFoldersAndNoPortals` after the successful checkout; the moved one checks names only.

### [LOW] An unused parameter

**Location:** `internal/fabriccore/clonerules.go` `HubWorkWayForward`.

**Issue:** The second parameter is discarded, so callers pass a value that does nothing.

### [LOW] A rule derived by differencing another

**Location:** `internal/fabricengine/clone.go` `isEarlierLayoutLockFile`.

**Issue:** The reader has to reason through two calls with opposite flags to learn that this is a lock-file name check.

### [LOW] Stale test doc comment

**Location:** `cmd/lym/prerunseams_test.go:19`.

**Issue:** The comment names a hook the diff removed.

### [LOW] Required-seams section omits Add

**Location:** `internal/fabricengine/doc.go:334`.

**Issue:** The package doc no longer lists every verb that refuses without the run-records paths among those it names there.

## Rejected

- code-scope 4, `readCheckoutState` drops the `filepath.Rel` error: every changed path lies under the root, so the dropped branch could not be reached.
- code-tests F4, the pair-branch ambiguity error is untested: untested at the base too, and the message and its condition are unchanged.
- code-tests F5, the failed index refresh's error is untested: untested at the base too.
- code-tests F6, the origin-record wrap and the beam's empty anchor are untested: minor mappings whose core and builder sides are pinned, in a part that must cut test code.
- Handler, a failed records fast-forward no longer prunes the records repository: card 8 lists the records undo only once a records step ran.
- Handler, the code branch is now read before the records store is cloned: card 11 places that read right after the code clone.
