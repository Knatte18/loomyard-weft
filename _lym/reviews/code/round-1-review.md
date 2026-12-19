---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/pushreplay_integration_test.go#TestPush_BoardReplay
    summary: "The goal's second Done-when item is not met, and its Aim is only partly built. The branch's own tier1 run gives internal/boardengine 4,799 git calls against the board entry's 5,382, a cut of about 11% where at least half is required. The diff trims four files and leaves the package's other git-running tests as they were."
    fix: "Bar: the tier1 git_calls of internal/boardengine in `lym gate report`'s package_costs row, starting at 4,799 (measured 2026-12-19T12:41:31 on HEAD ffe69b6d1) against the board's 5,382; the target is 2,691 or fewer. Candidates I read but did not verify reach the bar, with no per-test figure on this tree: TestPush_BoardReplay (pushreplay_integration_test.go), whose subtests the study at docs/research/test-git-call-sources.md:163-172 names among the heaviest; TestReconcileOrigin_OwnedElsewhere's remaining per-subtest hubs and AddPair calls (originreconcile_integration_test.go:539-718); the shared hub-scope hub's eight pairs at originreconcile_integration_test.go:227, which could move into a registered template the way reconcileTaskHub and reconcileTaskFinishedHub do in hubtemplates_integration_test.go; and the per-test fixtures of holdwrite_integration_test.go, ownerset_integration_test.go, endedset_integration_test.go and registrysetter_integration_test.go. The run's parent chooses: (a) accept 4,799 as this task's outcome, recorded as a ruling, and file the rest of the rewrite as a board note; or (b) keep the halving bar, so the writer must rewrite the remaining git-running tests above as a few broad flows over shared or registered hubs, as 42172d7c2 did for internal/fabricengine, and re-measure with `lym gate report` until the tier1 row reads 2,691 or fewer."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/test-git-call-sources.md:8
    summary: "The change acts on the test-git-call-sources study, sharing the reconcile hubs and dropping a per-test second hub in internal/boardengine, but it updates neither the report's outcome preamble nor its index entry, as PATTERN-research-preamble requires."
    fix: "In docs/research/test-git-call-sources.md, append a clause to the yaml preamble's `outcome` before its last clause: name `boardengine-broad-flow-tests`; say it made internal/boardengine's hub-scope reconcile cases share one hub of eight pairs in place of two hubs of thirteen, merged the failed-push case into the Bolt replay case's hub, and replaced the one-repository Bolt replay case's second wired hub with a plain clone; give the tier1 fall from 5,382 git processes to the figure `lym gate report` gives for the tree that lands (4,799 on ffe69b6d1). Add the same clause to the `Outcome:` line of the test-git-call-sources entry in docs/research/README.md:598. Keep the `status: open` value and the index outcome opening with `open;`."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/originreconcile_integration_test.go:475
    summary: "The repo_advanced mutation the Bolt records when a reconcile moves it to origin's head is no longer asserted anywhere. The Loosened-Check trailer on ffe69b6d1 gives a structural cause, not a measured one, and wrongly says the Bolt replay case still covers it: that case checks HEAD and counts tag_created only."
    fix: "In the subtest \"A Bolt replay sets aside the local status of an entry origin ended, and only a moving reconcile drops a failed push of a branch gone\", after the tag_created count, assert that report.Mutations.Entries() contains fabriclayout.Mutation{Kind: fabriclayout.KindRepoAdvanced, Target: filepath.Base(board), Detail: originHead}, the shape the base test asserted for the fast-forward case. Unverified: that the reconcile's replay path records a repo_advanced entry with this Target and Detail. The Bolt Pull's replay records one with a hub-relative target (boltreplay_integration_test.go:335), but I read no reconcile code. If it records none, leave the assertion out and correct the account instead: add a new commit (never an amend) whose Loosened-Check trailer states that no test asserts the Bolt's repo_advanced mutation from a reconcile, and change the matching bullet in _lym/landing/summary.md the same way. Unverified: that the added assertion fails once the reconcile stops recording the mutation."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:39
    summary: "The change description says the change does not measure the package's git processes, but `lym gate report` already holds the branch's own tier1 figure, 4,799. Its opening claim that most git processes come from pairs added per test overstates the study, which gives per-test builds through production verbs, pairs and clones together, as 2,753 of 7,122."
    fix: "In _lym/landing/summary.md, replace the `## To check` text with the measured figure: internal/boardengine's tier1 run on ffe69b6d1 started 4,799 git processes per `lym gate report`, against 5,382 before, so the halving the task asks for is not reached (or the figure after F1's rework, if it changes). In the first paragraph, replace \"Most of their git processes come from pairs added per test through `fabricengine.Add`\" with wording the study bears out, such as: per-test builds through production verbs, mostly pairs added through `fabricengine.Add`, are the largest share of the package's fixture git, per docs/research/test-git-call-sources.md."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: internal/boardengine/statuspushed_integration_test.go:151
    summary: "The dropped PushesBeforeItReturns row of TestBoard_SetStatusPushed also asserted that a push which reaches origin waits out no backoff. No surviving test on the status path asserts this, no Loosened-Check trailer names it, and the change description says the done-mark rows cover everything the dropped row asserted."
    fix: "In TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin, replace openStatusBoard(t, f, nil) with a recorder (var delays []time.Duration; openStatusBoard(t, f, func(delay time.Duration) { delays = append(delays, delay) })), and after SetStatusPushed assert len(delays) == 0 with the message \"SetStatusPushed() backoff delays = %v; want none\". Unverified: that a push rejected by the moved origin and then replayed waits no backoff; I read no push code. If a row records delays, drop the assertion and name the dropped check in a Loosened-Check trailer on a new commit and in summary.md's dropped-assertions list instead. Unverified: that the assertion fails once a reaching push starts waiting a backoff."
---

### [BLOCKING] Git calls per tier run fall about 11%, not by half, and the rewrite covers four files

**Location:** `internal/boardengine/pushreplay_integration_test.go#TestPush_BoardReplay`, and the package's other git-running tests
**Issue:** The board entry asks for a rewrite into a few broad flow tests and for the package's git calls per tier run, as `lym gate report` gives them, to fall by at least half.
`lym gate report --slug boardengine-broad-flow-tests` gives the branch's own tier1 run, at 12:41:31 after HEAD `ffe69b6d1` was committed at 12:40:46, 4,799 git calls against the entry's 5,382.
The diff trims and merges cases in four files.
`pushreplay_integration_test.go`, `holdwrite_integration_test.go`, `ownerset_integration_test.go`, `endedset_integration_test.go`, `registrysetter_integration_test.go`, most of `boltreplay_integration_test.go` and `TestReconcileOrigin_OwnedElsewhere`'s per-subtest hubs are unchanged.
The change description does not mention those files.
Because I could not verify that any candidate reaches the bar, this is raised as a `decision` for the run's parent, per the aggregate rule.

### [BLOCKING] The research study's preamble and index entry do not record this change

**Location:** `docs/research/test-git-call-sources.md:8`
**Issue:** The board entry's Why cites this study, and the change acts on its restructure recommendation for `internal/boardengine`.
The preamble still says the template work left "second clones still built per test", and the diff removes one of those clones.
`PATTERN-research-preamble` says a change that acts on a study updates its preamble and index entry in the same change.
Every earlier task that acted on this study recorded its figures there.

### [MEDIUM] The Bolt's repo_advanced mutation from a reconcile is no longer asserted

**Location:** `internal/boardengine/originreconcile_integration_test.go:475`
**Issue:** The base test asserted `KindRepoAdvanced` for the Bolt at origin's head in the hub reconcile.
The shared hub's local-only commit for `mine` turns that fast-forward into a replay, so the assertion was dropped.
The trailer's cause is a consequence of the restructure, not a measurement.
The rubric asks for a measured cause, or for another test that still holds the check.
No other test does: the Bolt replay case checks HEAD and the tag count, `boltreplay_integration_test.go:335` asserts the mutation from a Bolt `Pull`, and `fabricengine`'s `broadreconcile_test.go:259` covers a pair repository.

### [MEDIUM] The change description's measurement and cause claims do not hold

**Location:** `_lym/landing/summary.md:39`
**Issue:** The `## To check` section defers the git-call figure to a later run, but the branch's own verify run already recorded it, and that figure shows the target missed.
The opening sentence attributes most of the package's git processes to per-test pairs.
The study's boardengine row gives 4,306 fixture and 2,816 code processes, with 2,753 from per-test builds through production verbs, which also include `NewOneRepoHub` and `CloneSecond`.

### [LOW] The empty-backoff check of a reaching status push was dropped without being named

**Location:** `internal/boardengine/statuspushed_integration_test.go:151`
**Issue:** The removed success row asserted `wantBackoff` nil alongside the origin and local status.
The done-mark rows pass a nil sleeper and check no delays.
The description's claim that they "cover everything the dropped row asserted" lists only the error, the origin status and the local status.

## Rejected

- No correctness defect in the changed tests (code-correctness lens, confirmed): each row of the shared hub-scope reconcile, the merged Bolt replay and failed-push case, the plain-clone one-repository replay, the folded sync step and the narrowed `TestBoard_SetStatusPushed` can still fail for the reason its name gives.
- The `raddlefile`, `raddleback`, `pruned` and `removedraddle` drops are not loosened checks: `fabriccore`'s tier0 rows `RaddleFileAtDone`, `RaddleFileAtRemoved`, `NoRow` and `History_AHistoryRunEndedIsDone` hold the rules, and `land`, `finalize` and `removed` still show the engine reads the run record and origin's history.
- The scope lens's separate MEDIUM on the Aim being only partly built is merged into F1, which concerns the same unbuilt rewrite.

## Focus departures

None. Verdicts on the focus entries:
- Scope: F1 and F4.
- Git-call target: F1, measured at 4,799 against 5,382, with the description's source claim in F4.
- Dropped assertions: the rows hold through the `fabriccore` tests named under Rejected, `repo_advanced` is F3, and the `SetStatusPushed` backoff is F5.
  The folded sync test's file set and the merged failed-push assertions are kept.
- Shared hub: `removed` keeps its earlier-snapshot tag and its "removed" verdict.
  `mine` keeps its local-only commit, and its setup did not change from the base.
  Not a defect.
- Merged Bolt replay and failed-push case: the replayer is installed at the parent test, both reconciles use `reconcileHub` or a direct `ReconcileOrigin` call, and the failed-push records are present through the replay.
  Not a defect.
- One-repository case: the plain clone moves the board ref past the hub's tip, so the hub's Bolt push meets the same rejection and replay as before.
  Not a defect.
