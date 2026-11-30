---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/08-add-flow.md:150
    summary: "runAdd keeps only the last action's error through keepingLastError, so after the inverse list and the closing ActionWorkspaceRegenerate (whose runner never fails) the original failure's typed and wrapped error is lost; the core cannot rebuild it from Outcome.Detail, and cards 9 and 11 have the same gap after their inverse actions"
    fix: "In card 8's Topology.runAdd paragraph, replace `wrapped by keepingLastError` with: addSteps keeps the error of the first action whose outcome is not done (a `failure error` field set once by a wrapper around each runner, never overwritten by an inverse or the regeneration runner), and runAdd returns that error, today's wrapped text and identity (`*ErrTaskPathTaken`, `ErrStrayPathKept`, `commit parent branch record: %w`, `wire junctions: %w` and the rest), whenever AddVerdict reports a failure; AddVerdict returns only the stop kinds. Make the same change in card 9's runCheckout paragraph (checkoutSteps keeps the first failed action's error and Checkout returns it after the inverse switches, as today's code returns err after rollbackSwitch at checkout.go:109-121), and in card 11 state that ActionHubTeardown's runner hands teardownHub the error cloneSteps kept from the failed action as its cause. Remove `internal/fabricengine#keepingLastError` from the Uses of cards 8 and 9 if no runner list uses it."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/08-add-flow.md:141
    summary: "Card 8 answers AddRollback when the code worktree's add itself fails, the failed action included, but today a failed createGitWorktree returns with no rollback (add.go:562-564) and with zero tokens (destroy.go:2025-2027), so the plan adds a junction removal, destroy.go refusals, a logged warp-branch refusal and a git worktree prune that today's code never runs (D5)"
    fix: "In card 8's Rollback paragraph, key the rollback on the fact that the code worktree exists, not on the outcome: the code worktree add's runner records in the facts whether it created the worktree (it kept the created token), and AddRule answers AddRollback only once that fact is set; a failed code worktree add that created nothing ends the flow with the regeneration alone, as add.go:562-564 does. Amend the overview's `Rollback is the inverse action list` bullet the same way: an inverse is listed for an action whose runner recorded its effect, the failed one included when it recorded one. Add a TestAddRollback row for a code worktree add that fails with nothing created, answering only the regeneration."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/08-add-flow.md:137
    summary: "addFailAfterWarpHook fires at the start of the runner after the code worktree's add, which is ActionHookInstall, whose failure AddRule reads past, so the injected error never rolls the add back nor fails it, and TestVerbsRegenerateHubWorkspace/AddFailedByTheHookStillRegenerates (verbs_regenerate_integration_test.go:41-45), which wants Add to return that error, fails"
    fix: "In card 8, fire addFailAfterWarpHook at the end of the code worktree add's runner, after the runner kept the created worktree's and branch's tokens and recorded the creation, so its error is that action's failure with its effect made, which F2's rule answers with AddRollback. Name TestVerbsRegenerateHubWorkspace's AddFailedByTheHookStillRegenerates in card 8's Tests as the test that reaches this rollback and the regeneration after it."
  - id: F4
    severity: BLOCKING
    class: scope
    origin: lens:affected-set
    location: _lym/plan/02-workspace-builder-seam.md:129
    summary: "Card 2 installs the IDE builder in four ideengine checks but misses three that need it and run in TestSpawnScenario after those steps restored nil: checkPrimeWriteFailure wants the write error (spawn_hub_integration_test.go:676-705), checkSkipsTrackedVSCode on the prime asserts the hub workspace file is written (spawn_clean_integration_test.go:191-196), and checkPrimeSettingsReadFailure wants the regeneration to fail on unreadable prime settings and write no file (spawn_hub_integration_test.go:651-670)"
    fix: "Add to card 2's Edit list `internal/ideengine#checkPrimeWriteFailure`, `internal/ideengine#checkPrimeSettingsReadFailure` and `internal/ideengine#checkSkipsTrackedVSCode` (checked together with F18's and F20's target changes by `lym loom validate-plan --overlay`, which reports no blocking finding), and extend the Tests outside fabric paragraph: each of the three installs `&Workspace` through `fabricengine.SetWorkspaceBuilder` with the restore on `t.Cleanup`, as the other four checks do. Unverified: that checkPrimeSettingsReadFailure's planted directory still fails the spawn through the builder's prime settings read rather than first through Spawn's own settings write."
  - id: F5
    severity: BLOCKING
    class: scope
    origin: lens:affected-set
    location: _lym/plan/02-workspace-builder-seam.md:112
    summary: "TestVerbsRegenerateHubWorkspace/FailedRegenerationWarnsAndLeavesTheVerbResultAlone fails the regeneration by planting a directory at the prime's settings.json (verbs_regenerate_integration_test.go:62-90); under the echo builder fabric reads no settings, so the regeneration succeeds and the subtest's no-file_written and warning assertions fail, and card 2 neither rewrites nor deletes it"
    fix: "In card 2's Tests in fabric paragraph, name FailedRegenerationWarnsAndLeavesTheVerbResultAlone and rewrite its failure: it installs, through SetWorkspaceBuilder with the restore on t.Cleanup, a builder whose Build returns an error, instead of planting a directory at settings.json, and keeps its assertions that Add records no file_written for the workspace file and logs the `lym fabric reconcile` warning. Unverified: that the rewritten subtest still fails once regenerateAfterVerb stops logging the failure."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/02-workspace-builder-seam.md:108
    summary: "Card 2 makes readWorkspaceFolders read HubWorkspaceFilesForTest, which recomputes the layout at call time, and assertFoldersAndNoPortals uses it, so TestVerbsRegenerateHubWorkspace's subtests that remove the file and run a verb (AddFailedByTheHookStillRegenerates and the remove subtest) no longer show the verb regenerated it, the holder of D13's every-exit-regenerates rule"
    fix: "In card 2, keep a file-reading helper for the tests that assert what a verb wrote: assertFolders, and through it assertFoldersAndNoPortals, read the folder names from the file the echo builder wrote (decoding its Folders from the JSON at the path), and only the parallel tests that check the layout and no write ask HubWorkspaceFilesForTest. Unverified: that the file-reading assertFolders still fails once a verb stops regenerating."
  - id: F7
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/02-workspace-builder-seam.md:73
    summary: "markBeamWorkspace splices the mark after a leading \"{\\n\" line (hubworkspace.go:273-277), but card 2's WorkspaceBuilder states no shape for Build's bytes and its echo builder encodes the WorkspaceFile as JSON, which json.Marshal opens with {\" and no newline, so every beam file written under the echo builder carries the mark before an unbroken object and is not valid JSON for the beam subtests that parse it"
    fix: "In card 2's seam paragraph, state the contract in WorkspaceBuilder's doc: Build returns one JSON object whose first line is a bare `{`; have installEchoWorkspaceBuilder encode with json.MarshalIndent(file, \"\", \"  \"), which meets it, and have markBeamWorkspace keep its prefix splice. Alternatively, make markBeamWorkspace insert the mark after the first `{` of any JSON object, and say so in the card."
  - id: F8
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/02-workspace-builder-seam.md:93
    summary: "Moving the prime settings read into the IDE builder moves it after the hub workspace lock and the layout read: today an unreadable prime settings file returns `read prime settings: …` before lockHubWorkspace creates and records its lock file (hubworkspace.go:182-185, 288-317), while under card 2 the lock file entry can be recorded first and the error reads `build workspace: read prime settings: …` in RegenerateHubWorkspace's direct callers such as ide spawn (D5)"
    fix: "Choose one and record it in card 2: accept the changed order and text of this regeneration failure as part of the cut D13 makes (recorded by the parent as an added entry, since D5 binds the printed text), or keep today's order by giving the builder seam a second function fabric calls before the lock (such as `Check func(primeAnchor string) error`, which reads the prime settings and returns today's `read prime settings: %w`), so the failure still comes before the lock file and without the `build workspace:` prefix."
  - id: F9
    severity: MEDIUM
    class: scope
    origin: lens:affected-set
    location: _lym/plan/03-fabric-test-imports.md:22
    summary: "Card 3's import search, filtered to its file names, leaves out livestate_verbs_test.go, whose CloneHubReset/RealHub row drives the clone through fabriccli.CloneAndWire (livestate_verbs_test.go:87, 1013), so this concern's tests keep importing internal/fabriccli, which D12 bars and the last part's guard refuses"
    fix: "Add `internal/fabricengine_test#cloneHubResetRealHubCase` to card 3's Edit list (checked together with F4's, F18's and F20's target changes by `lym loom validate-plan --overlay`, which reports no blocking finding), and say in the Intent that its Run calls `fabricengine.CloneHub` with the same CloneOptions in place of `fabriccli.CloneAndWire`, since its column is CloneHub{Reset: true} and its effect check reads only the board directory CloneHub makes; livestate_verbs_test.go then drops `internal/fabriccli`. Name the search without the file-name filter in the Intent, with each other hit and the part it belongs to."
  - id: F10
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/06-pair-branch-rules.md:59
    summary: "Card 6's fields read every name at once (which names have a local branch, and which names' task and records branches origin holds), while today's loops stop at the first name that answers and firstOnOrigin runs one `git ls-remote` per name (pairbranch.go loops, remoteleftover.go:272), so with a prefix set an origin field starts a second ls-remote where today's code starts one, against D2 and the card's own claim"
    fix: "In card 6, make each per-name read stop as today's does: either one field per name (the rule asks the next name's field only while none answered), or a reader that reads the names in order and stops at the first that answers, recording which. State that FieldPairOtherPrefix lists the records origin's tips only when a code origin branch ends in `/<slug>`, as originOtherPrefixBranch does, and add TestPairBranchFlow rows showing the second name is not asked once the first answers."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/07-add-preflight-rules.md:30
    summary: "resolveAddParent asks RefuseAddParent first with only the entry facts set, but on that call the HEAD facts are zero (not detached, branch empty), so the last refusal, a branch that is neither a pair name nor has a records branch, refuses a forkable parent before its HEAD is read"
    fix: "In card 7, give AddParentFacts a `HeadRead bool` set once the HEAD facts are read, and make RefuseAddParent apply the detached-or-unborn and branch refusals only when it is set; add a TestAddPreflightRules row for a forkable parent's first call, with HeadRead unset, answering no refusal."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/02-workspace-builder-seam.md:131
    summary: "TestBuildWorkspaceFile is planned tier0 and parallel while its tasks rows stub ideengine.LymBinary, a package-wide variable that today's TestWorkspaceContent swaps only because it is not parallel (workspacecontent_test.go:14, 31-33)"
    fix: "In card 2, make TestBuildWorkspaceFile's rows that stub LymBinary run sequentially, as TestWorkspaceContent's do, with the restore on t.Cleanup and no t.Parallel in that test, and keep only the rows that read no LymBinary in a parallel table."
  - id: F13
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/03-fabric-test-imports.md:49
    summary: "Card 3 copies the worktree seam stand-in and five of its helpers into internal/fabriccli's tests (recordingWorktreeSeam, recordedSeamEvent, requireOneSeamEvent, requireCloneMadeSeamEvent, requireSeamWarning, seamExcludeLinesPresent), so this test support exists in two packages, where PATTERN-test-isolation keeps shared support in one internal/testkit kit and the parent's added entry asks the part to cut duplicated test code"
    fix: "In card 3, move fakeWorktreeSeam's recording and its helpers into internal/testkit/fabrickit, which imports only the standard library, fabriclayout and fabriccore: Create `plan:internal/testkit/fabrickit#WorktreeSeamRecorder` (`type WorktreeSeamRecorder struct`) and `plan:internal/testkit/fabrickit#RecordedWorktreeEvent` (`type RecordedWorktreeEvent struct`) with their helpers, Extends `internal/testkit/fabrickit/doc.go`, and Edit `internal/fabricengine_test#fakeWorktreeSeam` and `internal/fabricengine_test#requireOneEvent`; drop the six `plan:internal/fabriccli_test#…` copies. Keep only the reconcile-stamp check, which needs internal/hubreconcile, in a fabriccli-side wrapper. Checked by `lym loom validate-plan --overlay` together with F4's, F9's and F18's target changes, which reports no blocking finding."
  - id: F14
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/09-checkout-flow.md:68
    summary: "Card 9 adds TestCheckoutFlow's guard rows and deletes no test, keeping TestCheckout_RefusesAnotherAnchor's empty-marker and move-record refusal subtests (checkout_anchor_integration_test.go:152, 168), whose refusal order the new rows hold, so the card's fabric test code grows, against the parent's added entry that cuts a rule tested at several tiers"
    fix: "In card 9, delete those two subtests, or keep each only with the engine read it alone pins named in the change description (the empty-marker read of emptyMarkerStop and the move record's read of moveRecordStop on disk); weigh the same for the card's other kept checkout tests. Unverified: whether another tier1 test already pins those two reads on a real worktree."
  - id: F15
    severity: LOW
    class: scope
    origin: handler
    location: _lym/plan/06-pair-branch-rules.md:77
    summary: "Card 6 adds TestPairBranchFlow and keeps every tier1 test (its ImpactSummary says so), including TestPairTaskBranch_ReadsThePairItself's rows besides the one seam row, though their read-order rule now has tier0 rows, so this card's fabric test code only grows"
    fix: "In card 6, cut the TestPairTaskBranch_ReadsThePairItself rows whose assertion is a read-order rule TestPairBranchFlow holds, keeping the seam row and any row that pins a real-repository read no other test pins, and list the cut rows in the change description. Unverified: which of its rows pin only the rule; read the test before cutting."
  - id: F16
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/08-add-flow.md:128
    summary: "AddRule's stop order names one probe error ahead of the records-not-live stop, but today the weft probe's error comes before that stop and the warp probe's error after it (add.go:477-491), so an adopt-only add over a dead records branch with a failed code probe returns ErrNotLive today and the probe error under the card's order"
    fix: "In card 8's AddRule order, split the probe error: the records probe's error, then a records branch not live under AdoptOnly, then the code probe's error, then the judge error, then a code branch not live under AdoptOnly; add the matching TestAddFlow row."
  - id: F17
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/07-add-preflight-rules.md:29
    summary: "Cards 7 and 10 split today's text at `; way forward:` into Reason and WayForward without saying WayForward keeps the `way forward: ` words, while Refusal.Error joins Reason and WayForward with `; ` only (answer.go:13-18), so a WayForward without them prints a different message (D5)"
    fix: "In card 7's RefuseAddParent paragraph and card 10's ExistingHubRefusal paragraph, state that WayForward starts with `way forward: `, as the existing core refusals spell it (requiredseam.go:35, pushside.go:248), so Refusal.Error prints today's message."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/08-add-flow.md:133
    summary: "Card 8 hands ActionWorktreeAdd a SHA (the parent's head), but the kind's comment says it reads Store, Path and Ref and no other field (internal/fabriccore/action.go:10, 54), and action.go is not among card 8's targets, so that comment turns false"
    fix: "Add `internal/fabriccore#ActionWorktreeAdd` to card 8's Edit list and say in its Intent that the kind's comment names SHA, the start point of a branch the add creates (checked together with the other target changes by `lym loom validate-plan --overlay`, which reports no blocking finding)."
  - id: F19
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/11-clone-flow.md:77
    summary: "FieldCloneHub reads checkResetTarget's answer under --reset without naming a form, but today's one-argument form calls checkResetTarget nowhere and leaves its hub to resetHub and the later stat (clone.go:474-500, 520-526), so a reset refusal would reach that form where today's code has none"
    fix: "In card 11, say FieldCloneHub reads checkResetTarget's answer only in the two-argument and one-repository forms, as clone.go:428-431 and 467-470 do, and add a TestCloneFlow row for a one-argument --reset clone that asks no reset target."
  - id: F20
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/08-add-flow.md:110
    summary: "pattern/PATTERN-shed-driver.md:146 says fabricengine.Add drops the root shedrun.RunsRootRel names, but after card 8 add.go drops internal/shedrun and takes the root through RunRecordPaths.RunsRootRel, and no card lists that background, which D7 asks to move with the change"
    fix: "Add `pattern/PATTERN-shed-driver.md` to card 8's Edit list and reword that line to say the root comes through fabric's run-records seam (checked together with the other target changes by `lym loom validate-plan --overlay`, which reports no blocking finding)."
---

### [BLOCKING] Add's flow loses the original failure's error

**Location:** `_lym/plan/08-add-flow.md:150`

**Issue:** `keepingLastError` (`internal/fabricengine/executor.go:27-35`) stores the error of the action run last.
In card 8 a failure is followed by the inverse actions and then `ActionWorkspaceRegenerate`, whose runner logs and never fails, so `last` ends as nil or an inverse's error.
`runRule` returns nil on an empty answer (`executor.go:173-174`), and `Outcome` carries only `Detail` text (`internal/fabriccore/action.go:157-162`).
So `AddVerdict` cannot return today's typed and wrapped errors.
`runMerge` reads `run.last` only when the last outcome failed (`merge.go:135-139`), which no longer holds once inverses run.
Card 9's checkout returns `err` after `rollbackSwitch` today (`checkout.go:109-121`) and meets the same gap, and so does card 11's teardown cause.

### [BLOCKING] Add rolls back a code worktree add that created nothing

**Location:** `_lym/plan/08-add-flow.md:141`

**Issue:** Today a failed `createGitWorktree` returns its error with no rollback (`add.go:562-564`) and hands back zero tokens (`destroy.go:2025-2027`).
Card 8 answers `AddRollback` once any action from the code worktree's add on fails, the failed one included, per the overview's rule.
That runs `removeWarpJunction`, a worktree removal and a branch delete that `destroy.go` refuses for want of a token, the warp-branch refusal's `logger.Warn`, and `git worktree prune`, none of which today's add does on that path (D5).

### [BLOCKING] The add test hook's failure is read past

**Location:** `_lym/plan/08-add-flow.md:137`

**Issue:** Card 8 fires `addFailAfterWarpHook` at the start of the runner after the code worktree's add, `ActionHookInstall`.
The same card has `AddRule` read past that action's failure.
So the injected error neither fails nor rolls back the add, and `TestVerbsRegenerateHubWorkspace`'s `AddFailedByTheHookStillRegenerates` (`verbs_regenerate_integration_test.go:41-45`), the hook's only user, fails.

### [BLOCKING] Three ideengine checks that need the builder are not listed

**Location:** `_lym/plan/02-workspace-builder-seam.md:129`

**Issue:** `TestSpawnScenario` runs `checkPrimeSettingsReadFailure`, `checkPrimeWriteFailure` and `checkSkipsTrackedVSCode` on the prime after the four listed checks have put the builder back to nil.
`checkPrimeWriteFailure` wants Spawn to fail with "write workspace file" (`spawn_hub_integration_test.go:676-705`), and `checkSkipsTrackedVSCode` asserts the hub workspace file is written (`spawn_clean_integration_test.go:191-196`).
With no builder, card 2's regeneration writes no file, so both break.
`checkPrimeSettingsReadFailure` also rests on the regeneration reading the prime settings (`spawn_hub_integration_test.go:651-670`).

### [BLOCKING] The failed-regeneration subtest stops failing

**Location:** `_lym/plan/02-workspace-builder-seam.md:112`

**Issue:** `FailedRegenerationWarnsAndLeavesTheVerbResultAlone` plants a directory at the prime's `settings.json` to fail the regeneration (`verbs_regenerate_integration_test.go:62-90`).
Under card 2's echo builder fabric reads no settings, so the regeneration succeeds, and the subtest's "no file_written" and warning assertions fail.
Card 2 names neither a rewrite nor a deletion of it.

### [MEDIUM] Verb tests stop reading what the verb wrote

**Location:** `_lym/plan/02-workspace-builder-seam.md:108`

**Issue:** `readWorkspaceFolders` today reads the file at a path (`hubworkspace_integration_test.go:37-50`), and `assertFolders` and `assertFoldersAndNoPortals` call it.
Card 2 turns it into a call of `HubWorkspaceFilesForTest`, which computes the layout afresh.
`TestVerbsRegenerateHubWorkspace`'s subtests remove the file, run a verb and assert the folders, so they would pass even if the verb no longer regenerated.
That loses the holder of D13's "called on every exit that regenerates the workspace today, a rollback included".

### [MEDIUM] The beam mark splice needs a byte shape the seam does not promise

**Location:** `_lym/plan/02-workspace-builder-seam.md:73`

**Issue:** `markBeamWorkspace` trims a leading `{` line and prepends the mark (`hubworkspace.go:273-277`), which holds only for bytes opening with a bare `{` line, as `vscode.BuildWorkspace`'s do.
Card 2's builder contract states no shape, and its echo builder encodes the `WorkspaceFile` "as JSON".
`json.Marshal` output opens with `{"Beam"`, so a marked beam file becomes invalid JSON, and the beam subtests that parse beam files under the echo builder fail.

### [MEDIUM] The prime settings read moves after the lock

**Location:** `_lym/plan/02-workspace-builder-seam.md:93`

**Issue:** Today `regenerateHubWorkspace` reads the prime settings before `lockHubWorkspace` and returns `read prime settings: %w` (`hubworkspace.go:182-185`).
`lockHubWorkspace` records the lock file it creates even when the regeneration fails later (`hubworkspace.go:315-317`).
Under card 2 the builder reads the settings after the lock and the layout, and fabric wraps its error as `build workspace: %w`.
So the failure's order, mutation entries and text change for `RegenerateHubWorkspace`'s direct callers, ide spawn among them (`ideengine/spawn.go:136-139`).
D13 makes the builder return the bytes, so which way to go is a choice for the record, not for the fixer.

### [MEDIUM] Card 3 misses the live-state clone row

**Location:** `_lym/plan/03-fabric-test-imports.md:22`

**Issue:** Without its file-name filter, card 3's grep also finds `livestate_verbs_test.go`.
That file's `cloneHubResetRealHubCase` runs `fabriccli.CloneAndWire` (`livestate_verbs_test.go:1013`), a clone of this concern, and it is not among the card's targets.

### [MEDIUM] Pair-branch fields read every name where today's reads stop at the first

**Location:** `_lym/plan/06-pair-branch-rules.md:59`

**Issue:** `pairTaskBranchLocal` returns at the first name with a local branch, and `firstOnOrigin` runs `remoteHeadTip`, one `git ls-remote` (`remoteleftover.go:272`), per name until one answers.
`originOtherPrefixBranch` lists the records origin's tips only after a code match.
Card 6's fields hold "which names" have each branch and each candidate's records branch, so an origin field run on a prefixed hub starts more `ls-remote` processes than today, against D2.

### [MEDIUM] RefuseAddParent's first call refuses on unread HEAD facts

**Location:** `_lym/plan/07-add-preflight-rules.md:30`

**Issue:** Card 7 calls `RefuseAddParent` with only the entry facts, so the no-worktree and prime refusals come first.
But the rule's last refusal, a branch that is neither a pair name nor has a records branch, fires on the zero branch `""`, so a forkable parent is refused before its HEAD is read (`addparent.go:34-75`).

### [MEDIUM] TestBuildWorkspaceFile stubs a package variable in parallel

**Location:** `_lym/plan/02-workspace-builder-seam.md:131`

**Issue:** The tasks rows stub `ideengine.LymBinary`, a package-wide variable.
Today's `TestWorkspaceContent` swaps it and is not parallel for that reason (`workspacecontent_test.go:14, 31-33`).
Card 2 plans the moved rows as tier0 and parallel.

### [MEDIUM] Card 3 duplicates the worktree seam stand-in

**Location:** `_lym/plan/03-fabric-test-imports.md:49`

**Issue:** The moved subtests get copies of `fakeWorktreeSeam` and five helpers in `internal/fabriccli`, while the originals stay in `internal/fabricengine`'s tests.
That leaves the same test support in two packages.
`PATTERN-test-isolation` keeps shared support in one `internal/testkit/<kit>/`, and `internal/testkit/fabrickit`'s import set admits it.

### [MEDIUM] Card 9 keeps refusal subtests its new rows hold

**Location:** `_lym/plan/09-checkout-flow.md:68`

**Issue:** `TestCheckoutFlow` walks each guard and its refusal in order.
Yet card 9 keeps every checkout test, `TestCheckout_RefusesAnotherAnchor`'s empty-marker and move-record subtests included, and deletes none.
The parent's added entry asks each part to cut a rule tested at several tiers, and to give each kept test the rule it alone guards.

### [LOW] Card 6 only adds tests

**Location:** `_lym/plan/06-pair-branch-rules.md:77`

**Issue:** Card 6 keeps every tier1 test while it adds a tier0 flow table that walks the same read order, so its share of the part's test code grows.

### [LOW] The probe errors are merged in AddRule's order

**Location:** `_lym/plan/08-add-flow.md:128`

**Issue:** `add.go:477-491` returns the weft probe's error, then `ErrNotLive` for a dead records branch under AdoptOnly, then the warp probe's error, then the judge's error.
The card lists "a probe error" once, before the not-live stop.

### [LOW] WayForward's spelling is unstated

**Location:** `_lym/plan/07-add-preflight-rules.md:29`

**Issue:** `Refusal.Error` prints `Reason + "; " + WayForward` (`internal/fabriccore/answer.go:13-18`).
Today's messages read `…; way forward: …`, so WayForward must keep the `way forward: ` words, as `requiredseam.go:35` does.
Cards 7 and 10 do not say it does.

### [LOW] ActionWorktreeAdd's comment turns false

**Location:** `_lym/plan/08-add-flow.md:133`

**Issue:** The kind's comment lists the fields it reads (`action.go:54`) under the block's rule that it reads no other (`action.go:10`).
Card 8 has it read `SHA` and does not target the comment.

### [LOW] FieldCloneHub's reset check names no form

**Location:** `_lym/plan/11-clone-flow.md:77`

**Issue:** Only the two-argument and one-repository forms call `checkResetTarget` today (`clone.go:428-431, 467-470`).
The card's field reads it under `--reset` in every form.

### [LOW] A PATTERN background still names Add's shedrun call

**Location:** `_lym/plan/08-add-flow.md:110`

**Issue:** `pattern/PATTERN-shed-driver.md:146` names `shedrun.RunsRootRel` in `fabricengine.Add`, which card 8 removes, and no card edits that line.

## Rejected

- guard-reach finding 5 (card 9's seam test has no case that proceeds): `TestCheckout_RefusesAnotherAnchor`'s subtest "A checkout to a new branch forks its weft branch and succeeds" (`checkout_anchor_integration_test.go:137-150`) runs a checkout that switches, forks and succeeds, so the seam case the card names can assert actions and mutation entries.

## Focus departures

- "Cards 4, 5, 6, 7 and 10 against the code: check the caller lists (rerun the greps the cards name), …": the review checked card 6's reads and card 7's refusal order against the code, and the affected-set lens checked the callers of every symbol cards 4, 5, 6 and 10 delete. It did not re-run each caller grep the cards name, nor check every moved rule against fabriccore's closed import set beyond the lens's check of the leaf allowlists.
- "Goal fidelity: … check the overview's 'Files with no decision to move' claims and the 'Stops that name no way forward' claims against the code of those files": the review checked the stops in `add.go`, `clone.go` and `addparent.go`, but did not read `shortnamecommit.go`, `weftwiring.go`, `addadoptonly.go` or `pairparts.go` to confirm they hold no rule.
- "Card 12: settle on the code … whether the binary run is isolated from the test process and starts no detached child": the review confirmed that `PullRule` asks `FieldSeams` first and that reconcile regenerates (`reconcile.go:44`), but did not read `lymbin.Run`'s environment handling or check whether a prime pull spawns a child.
- "Card 1 … TestRegenerateHubWorkspace … every card that deletes or trims a test (1, 2, 4, 5, 7, 8, 10, 11): read each deleted test or subtest and the named successor": the review read the deleted add, checkout and workspace tests' sites, but not each deleted test body in cards 4, 5, 7, 10 and 11.
- "Card 2, D13's adapter test": settled, no finding. The spawn scenario is tier1 (`spawn_scenario_integration_test.go:38`), and the batch gate's `[0, 1] card` list reaches `internal/ideengine`, which card 2 changes.
