---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: internal/fabriccli/cleanupremove_integration_test.go#TestCommand_CleanupRemoveScenario
    summary: The origin-only sweep step drops its unlisted-name, review-kept, unmarked-tag and no-board-file cases, whose rules live in fabricengine's cleanuporiginonly.go and are reached by no other test, so nothing now checks that cleanup --apply --remote keeps another machine's or a review author's weft branch on origin.
    fix: "In the CleanupRemoteSweepsAWeftBranchOnlyOriginHolds step, restore the deleted cases on its one --apply --remote pass. Push the branches RecordsBranchName of review-kept, unmarked-tag, elsewhere, unseen, bob-adopted, bob-elsewhere and done-adopted beside left and adopted. Restore the setAside helper, and tag review-kept with {\"parent_branch\":\"main\",\"review\":true} and unmarked-tag with {\"parent_branch\":\"main\"}. Before seeding the boards, run cleanup --apply --remote once and assert a non-empty origin_only_skipped_reason, no entry, and every branch still on h.RecordsBare. Then seed the local board with the elsewhere (project, beam), adopted and done-adopted entries. Seed origin's board with elsewhere carrying owner_machine another-machine, adopted running, unseen, and done-adopted. On the single --apply --remote run that follows, assert that unmarked-tag is swept like left, that review-kept is skipped with a reason and kept on origin, and that each unlisted name gets no entry and stays on origin. The dry-run loop can stay dropped, since CleanupRemoteAloneWithoutApplyDeletesNothing holds --remote without --apply. Then replace the summary.md Cleanup bullet's claim that these sweep rules are fabriccore rows and fabricengine cleanup tests with what the step now holds. Unverified: that each restored assertion fails once runNeed, setAsideTagReviewed or readCleanupRuns is broken."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: handler
    location: internal/fabriccli/cleanupremove_integration_test.go#TestCommand_CleanupRemoveScenario
    summary: "The open-PR step drops its squash-merged and never-merged branches. Topology.CleanupRemoteWarp, which reads each branch's unlanded verdict and asks the merged-PR lookup, is called by no test outside this package, so no test now catches a read that deletes a never-merged branch's unlanded work from origin."
    fix: "In the CleanupRemoteKeepsAnOpenPRBranchAndApplyDeletesTheLandedCandidate step, restore landedManagedBranch for squash-merged and never-merged. Restore the two gitkit.CommitOnBare calls on h.CodeBare, keeping squashTip. Restore the SetMergedPRForTest stub so it returns 7 for branch squash-merged at squashTip, and 0 otherwise. On the step's one cleanup --apply --remote run, assert two entries and the origin state. squash-merged is a deleted candidate and is gone from h.CodeBare. never-merged is a non-candidate whose reason holds \"not landed\", and it is still on h.CodeBare. Keep the dry run dropped. Then correct the summary.md Cleanup bullet to name only the dry run as dropped. Unverified: that the restored never-merged assertion fails once readUnlanded reports a branch landed."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/fabriccli/adoptremote_integration_test.go#TestCommand_AdoptRemoteWeftScenario
    summary: "The two no-origin rows are dropped. They held that checkout and reconcile fork a weft branch when the weft repo has no origin remote, and that reconcile then reports raw_adopted with the lock directory. That rule lives in fabricengine's resolveWeftBranch, which no fabricengine or fabriccore test reaches without an origin. The change description says the weft adoption rules are fabriccore rows, which is false."
    fix: "Restore the CheckoutForksWithoutOriginRemote and ReconcileForksDormantWeftWithoutOriginRemote steps as the scenario's last steps, as the base tree had them. Restore the noOriginBranch constant in the branch loop, and the doc line saying the steps that remove the weft repo's origin come last. Correct summary.md's Adopt-remote bullet in two ways. It should say the archive-tag rows are dropped because resolveWeftBranch (internal/fabricengine/weftbranch.go) consults no tag, and that no lower test holds that. It should also stop calling the weft adoption rules fabriccore rows. Unverified: that the restored rows fail once the RemoteURL check in resolveWeftBranch is removed."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/fabriccli/removelanding_integration_test.go#TestCommand_RemoveScenario
    summary: "The pushes-still-off teardown row is dropped. With FABRIC_SKIP_PUSH set, LandingStands returns before unrecordedLandingStands (internal/pairteardown/landingstands.go:44), which is a different path from the pushes-back-on row that remains. No pairteardown test sets SkipPush, so the change description's claim that the teardown runs the same path whatever the flag is false."
    fix: "Restore the PushesOffStillOff row next to ALandingWithPushesOffIsTornDownWithPushesBackOn, on its own copyLandedPairHub copy with t.Setenv(\"FABRIC_SKIP_PUSH\", \"1\"), for example as the two-row loop the base tree had. Keep it the last step, since it sets process-wide env. Then drop the pushes-still-off teardown row from summary.md's Remove bullet."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/fabriccli/anchor_integration_test.go#TestCommand_Anchor
    summary: "The step for a child forked before its parent's move is dropped. It checked that the child keeps anchor \".\", that a commit in the child records at its own anchor, and that merging the child into the moved parent leaves the parent's sub marker and brings in the child's warp commit. No fabriccore or fabricengine test holds a child anchor or a merge across an anchor move, and the per-worktree marker the pair-move step asserts says nothing of the merge."
    fix: "Restore the deleted subtest from the base tree (the child forked before its parent's move keeps its anchor, and merging it into the parent leaves the parent's), as a parallel subtest of TestCommand_Anchor on its own newAnchorPairHub copy. Then correct summary.md's Anchor bullet to name only the killed-move resume as dropped. The fabriccore rows UnaccountedMoveChanges, UnaccountedMoveChangesMessage and MoveRecord in internal/fabriccore/anchor_test.go hold that resume."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: "The old CloneDoesEverything assertion, that a healthy clone prints seam_warning present and empty (clone.go:226), is gone. The clone now runs under a failing seam. No test in the package asserts the empty field, and the commit message and change description do not name the drop."
    fix: "Add a bullet to the change description's 'Dropped, with where the rule is held' section. It should name the healthy clone's empty seam_warning, say that the clone flow now runs only under a failing seam, and say that no other test holds the empty field."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: "The parent's option-3 ruling asks for a check of whether remote get-url and config --list call sites remain after df347ad19. Fallbacks remain at internal/gitrepo/pushdestination.go:97 and in gitexec's config listing and get-url spawns (internal/gitexec/gitexec.go:279). The change description says nothing of the check, and the board holds no note naming them."
    fix: "Add a section to summary.md stating the outcome of the df347ad19 check. It should name the remaining sites, internal/gitrepo/pushdestination.go:97 (remote get-url --push, when the handle is wrapped or the URL needs git) and the gitexec fallbacks for git config --list and remote get-url. It should also say whether this package's tier1 run reaches them. If they remain, file the board note the ruling asks for, naming those sites, and say in summary.md that it was filed. Unverified: whether this package's paths reach either fallback. No lym verb read here reports it."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/test-git-call-sources.md:23
    summary: "The new outcome text removes internal/fabriccli's code-under-test share from what stays open. But the change description says about 3,700 of the 4,997 git processes were verb runs, and the package still runs 3,502. The text also credits the whole fall to dropping rule re-tests held lower down, when part of it is fixture work (two landed-pair copies instead of five, a two-call leftover warp) and some drops were held nowhere else."
    fix: "In both the test-git-call-sources.md preamble and its docs/research/README.md index entry, credit the fall to folding the scenarios into flows, sharing copies and dropping CLI re-tests, not to the drops alone. Keep internal/fabriccli in the closing clause, for example: \"the rest of internal/battencli's and internal/fabriccli's code-under-test share stays open\"."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The To-check section says the owed-landing refusal is a pairteardown rule with no test in that package. But internal/pairteardown/teardown_test.go has StandingLandingRefusesRunWithNothingCalled, StandingLandingRefusesAForcedRemoteRun and BeamPairHoldingAChildsLandingRefusesRun."
    fix: "Change the To-check bullet to say that pairteardown's TestTeardown_CallSequence rows hold the owed-landing refusal, including with --force and --remote, and that only the pushes-off teardown lacks a test in that package. Drop that half too once F4 restores its row."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabriccli/cli_test.go:337
    summary: "In ACloneWhoseHubWalkFailsCarriesTheSeamWarningInItsError, both fatal checks run before hubforge.RegisterTeardown: a nil error from CloneAndWire, and no made event. So on that regression the second hub's teardown is never registered. The deleted version registered it first."
    fix: "Move the fabrickit.RequireCloneMadeWorktreeEvent call and the hubforge.RegisterTeardown(t, filepath.Dir(made.Event.Root)) call above the `if err == nil` t.Fatal. Then drop the separate seam.Under length check, since RequireCloneMadeWorktreeEvent already fails when no made event fired. Unverified: that RequireCloneMadeWorktreeEvent fails fatally rather than returning a zero event. Read internal/testkit/fabrickit before you reorder."
  - id: F11
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/fabriccli/pushsyncstatus_integration_test.go:124
    summary: "SyncInATaskPairSpawnsBothSides uses lockedPair, which PushSkippedWhileTeardownLockHeld adds, but that step's t.Run result is not gated. A failed add cascades into an unrelated sync failure."
    fix: "Wrap the PushSkippedWhileTeardownLockHeld call as `if !t.Run(\"PushSkippedWhileTeardownLockHeld\", ...) { return }`, so the later steps that use lockedPair do not run without it."
---

### [BLOCKING] Origin-only sweep's keep rules lost their only test

**Location:** `internal/fabriccli/cleanupremove_integration_test.go`, step `CleanupRemoteSweepsAWeftBranchOnlyOriginHolds`

**Issue:** The base step checked several keep rules:
- a branch of another machine's run gets no entry and stays on origin;
- so do a branch of an entry the local board lacks, and one whose name ends in a standing or foreign run's slug;
- a set-aside tag on a review-marked commit keeps its branch;
- an unmarked tag keeps nothing;
- with no board file, `origin_only_skipped_reason` names the cause.

`runNeed`, `setAsideTagReviewed` and `readCleanupRuns` (`internal/fabricengine/cleanuporiginonly.go:44-56,66-98,114-152,173-193`) decide these.
No `fabricengine` test sets `SetRunOwnerReader`, whose one caller is `internal/fabriccli/cleanup.go:35`, so none reaches them.
`fabriccore`'s `OriginOnlyBranches` and `CleanupEntries` rows take the run-need flags as given.
A break here deletes another machine's or a review author's records branch on origin, which is data loss.
The commit carries no `Loosened-Check:` trailer, and the decision record lets the run drop only re-tests of rules held lower down.

### [BLOCKING] Remote-warp cleanup's never-merged and squash-merged read lost its only test

**Location:** `internal/fabriccli/cleanupremove_integration_test.go`, step `CleanupRemoteKeepsAnOpenPRBranchAndApplyDeletesTheLandedCandidate`

**Issue:** `fabriccore/remotewarp_test.go` rows hold the verdict once `Unlanded` and `MergedPRs` are given.
The read that fills them in is `readUnlanded` and the `mergedPR` lookup in `internal/fabricengine/cleanupremotewarp.go:36-116`, with the CLI seam that passes the lookup in.
No test outside this package calls `CleanupRemoteWarp`.
The kept `gone-landed` case passes even if `readUnlanded` reported every branch landed.
That fault would delete a never-merged branch's work from origin.
The `SetMergedPRForTest` stub left in the step now returns 0 and backs no assertion.

### [MEDIUM] Adopt-remote no-origin fork rows dropped with a false reason

**Location:** `internal/fabriccli/adoptremote_integration_test.go`

**Issue:** `resolveWeftBranch` (`internal/fabricengine/weftbranch.go:20-35`) forks when `RemoteURL("origin")` fails.
No test outside the dropped rows removes the weft repo's origin: a grep of the `fabricengine` and `fabriccore` tests finds none.
The dropped reconcile row also asserted the non-zero exit when the board's push fails, and the dormant weft's lock directory.
The archive-tag rows checked that a tag does not stop adoption; the code reads no tag, so the change description's reason for dropping them is wrong.

### [MEDIUM] Pushes-still-off teardown row dropped though it runs another path

**Location:** `internal/fabriccli/removelanding_integration_test.go`

**Issue:** `LandingStands` returns false at `landingstands.go:44` when `SkipPush` is set.
The kept row, with pushes back on, goes on to `unrecordedLandingStands` and the board entry's done status.
A grep of the `pairteardown` tests finds no `SkipPush` or `FABRIC_SKIP_PUSH`, and the change description's To-check section itself says nothing else pins this rule.

### [MEDIUM] Child fork across its parent's anchor move dropped with no lower holder

**Location:** `internal/fabriccli/anchor_integration_test.go`

**Issue:** The change description says the child's anchor follows from the per-worktree marker that the pair-move step asserts.
That step never forks a child, and never merges one into a moved parent.
The dropped assertions were that the parent's marker stays `sub`, the weft being no merge participant, and that the child's warp commit reaches the parent.
No `fabriccore` or `fabricengine` test covers them.
The killed-move resume is held by `fabriccore`'s `UnaccountedMoveChanges` and move-record rows, so that drop stands.

### [MEDIUM] Healthy clone's empty seam_warning dropped unnamed

**Location:** `_lym/landing/summary.md`

**Issue:** The base clone step asserted that `seam_warning` is present and empty for a healthy clone, which is the envelope contract at `internal/fabriccli/clone.go:226`.
The clone now runs under a failing seam, and no test in the package asserts the empty field.
The board entry's first Done-when point needs every dropped assertion named.

### [MEDIUM] Option-3 check of the parent's ruling not reported

**Location:** `_lym/landing/summary.md`

**Issue:** The `Added after Discussion` entry asks for a board note naming the remaining `remote get-url` and `config --list` call sites, if any remain after df347ad19.
Fallbacks remain at `internal/gitrepo/pushdestination.go:97` and in gitexec (`internal/gitexec/gitexec.go:279`, `repoconfig.go:23`).
The change description says nothing of the check, and the board listing shows no such note.

### [LOW] Research outcome closes fabriccli's share and misattributes the fall

**Location:** `docs/research/test-git-call-sources.md:23`, and the matching `docs/research/README.md` entry

**Issue:** The text drops `internal/fabriccli` from what stays open, although most of its code-under-test share remains: 3,502 git processes after the change, against about 3,700 verb runs before it, by the change description's own figures.
It credits the whole fall to dropping re-tests held lower down, but part of the fall is fixture work, and F1–F5 show that some drops were held nowhere else.

### [LOW] To-check says pairteardown has no owed-landing test

**Location:** `_lym/landing/summary.md`

**Issue:** `internal/pairteardown/teardown_test.go`'s `TestTeardown_CallSequence` has three `ErrLandingStands` rows, one of them a forced remote run.

### [LOW] Second clone's teardown registered only after the fatal checks

**Location:** `internal/fabriccli/cli_test.go:337`

**Issue:** On the regression the step exists to catch, the second hub is left behind with no teardown registered.

### [NIT] Dependent step not gated on the step that adds its pair

**Location:** `internal/fabriccli/pushsyncstatus_integration_test.go:124`

**Issue:** A failed `PushSkippedWhileTeardownLockHeld` leaves `SyncInATaskPairSpawnsBothSides` failing on a missing pair, with no cause named.

## Rejected

- code-correctness finding 2: the bypass step's name claims both upstreams advance while the warp has nothing unpushed. The deleted hub-mutation step had the same vacuity under the same name, and the diff's comment now says only that a records commit is unpushed, so the diff introduces nothing here.
- Killed-move resume drop: the `fabriccore/anchor_test.go` rows `AnEditWrittenAfterTheKillIsNot` and the `UnaccountedMoveChangesMessage` text hold the refusal rule and its message, so the drop fits the parent's license.
- The `--force` and `--remote` rows of the owed-landing refusal: `pairteardown`'s `StandingLandingRefusesAForcedRemoteRun` holds them, and `remove.go:99-100` passes both flags through unchanged.
- The plain-flag dropped-landing row: the dropped-landing rule is `LandingStands`'s `Dropped` check, which is flag-independent, and the `--remote` row still runs it.
- The cleanup dry runs: `CleanupRemoteAloneWithoutApplyDeletesNothing` still holds the CLI's mapping of `--remote` without `--apply`.
- State carried between clone-flow steps: the second clone could move origin's main ahead of the first hub's board, but the manual `git push origin HEAD` in the rejected-push step would then fail, and the gate passed. So no reconcile assertion passes on leftover state.
- The gate figure: `lym gate report` shows 3,504 git calls on the latest tier1 run against the 3,502 the change description quotes. That gap is run-to-run noise, not a claim the diff contradicts.
