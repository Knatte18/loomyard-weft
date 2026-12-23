---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: "internal/fabriccore/parenttips_test.go#TestFastForwardAndParentTips"
    summary: "The whole ParentTips table is gone, and no kept test found asserts the relation; a parent wrongly read as equal instead of ahead lets a landing go on top of commits that are not owed landings."
    fix: "In `TestFastForwardAndParentTips`, after the existing `checkFlowEnds` call, add a subtest `ParentTips` that runs `checkFlowEnds(t, fabriccore.ParentTipsRule, fabriccore.ParentTipsVerdict, ...)` over `[]flowEndRow[fabriclayout.ParentRelation]`. Build each snapshot from `fabriccore.ParentTipFacts{TipsRead: true, Local: \"local\", Upstream: \"up\", HasUpstream: true}`. Rows that want the empty answer: NoUpstream (`HasUpstream` false, `Upstream` empty) gives `fabriclayout.ParentNoUpstream`; Equal (`Upstream` is `local`) gives `ParentEqual`; Behind (`BehindRead` and `Behind` true) gives `ParentBehind`; Ahead (`BehindRead`, `AheadRead` and `Ahead` true) gives `ParentAhead`; Diverged (`BehindRead` and `AheadRead` true) gives `ParentDiverged`. Add one row that goes on, with `BehindRead` true alone: it wants `read(fabriccore.PhasePreLock, fabriccore.FieldParentTipAhead)` and the verdict value `\"\"`. Leave the other read-order rows out. Keep the test's name, which is then right again, and add the parent-tips flow to the file header on line 1. In `_lym/landing/summary.md`, update the after figures: count the test lines again, and take the number of tests run from the gate run of the fix. The rows make no git call."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: "internal/fabriccore/mergeflow_test.go#TestMergeFlows"
    summary: "No kept row in the package reaches an up-to-date answer read off the merge record, though the change description says one does; a wrong answer there makes a landing record another commit as its own."
    fix: "In the `Merge` subtest of `TestMergeFlows`, add to the `rows` literal, after `UpToDateAfterTheSync`: `{\"AnUpToDateStartIsReportedOffTheRecord\", snapshot(with(intoTarget, heads), started(into, fabriccore.MergeOutcomeAlreadyUpToDate, correspondence, drop)...), done, upToDate},`. Every name in it is already declared in that test. In `_lym/landing/summary.md` lines 38 and 39, replace the text for `TestMergeRecord` with: the merge flow tables check an attempt that missed a side, a committed merge whose records side was up to date, and a merge that found both sides up to date. Drop the sentence \"No row covers only one of the two sides being up to date.\" Update the after figures as in F1. Unverified: that the row fails once `BothSidesAlreadyUpToDate` is broken, since no test was run."
  - id: F3
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "_lym/landing/summary.md:29"
    summary: "The change description leaves out most of the functions that lost their last unit test here, and names a replacement for TestSidesProgressed that does not reach the function."
    fix: "Make three edits in `_lym/landing/summary.md`. (1) Lines 33 and 34: `TestPairPushLock_PushSendsTheCommitsMadeWhileItWaited` runs `FlaggedLoopNext` alone, because the step of `PushPairAnchored` always reports no progress. Say that, and name `internal/boardengine/pushreplay_integration_test.go`, which calls `CoalescePushRequest`, as the test that runs `SidesProgressed`; no test found asserts its answer. (2) Lines 42 and 43: say that `TestMerge_LandsAPairOnItsParentAndHandsTheTipsOver` in `internal/fabricengine` checks `LandingCommits`, which returns the result of `LandingsByRun`. (3) Lines 45 to 48: add `MergeEndedEntries` and `WithoutRemovedPairs`, both reached by `internal/boardengine/originreconcileflow_test.go`; `OwedBy`, reached by `internal/webstercli/resetflow_test.go`; and `OriginOnlyTags`, `ClaimedAsideSlug` and `BranchStopReads`. Then add one sentence that the functions that only word a message lost their tests too: `FailedPushNotice`, `NotConflictedText`, `BoltFetchFailedDetail`, `BoltDirtyDetail`, `EmptyMarkerMessage`, `MoveRecordWayForward`, `StartingMoveStop`, `UpstreamAnchorStopWords`, `DropLocalAnchorChangeMessage` and `UnaccountedMoveChangesMessage`. Say that the list was made by searching the tests for each name, so a kept test may still reach one through another function. Leave out `ParentTipsRule` and `ParentTipsVerdict` once F1 is applied."
  - id: F4
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: "internal/fabriccore/replay_test.go:169"
    summary: "The row AnUnsuppliedCodecIsRefused now takes its expected refusal from RefuseUnsupplied, the helper ReplayRule itself returns, where it had a literal."
    fix: "In the row `AnUnsuppliedCodecIsRefused` of `TestReplayFlow`, put the literal the diff removed back as the wanted answer: `fabriccore.Answer{Refusal: &fabriccore.Refusal{Reason: \"fabric's required seams are not supplied: status_codec\", WayForward: \"way forward: build the hub through internal/hubforge, which installs the seams once per test binary, \" + \"or call hubforge.InstallRequiredSeams before the verb\"}}`. Then put the snapshot of the variable `unsupplied` back inline in the row and delete the variable, if no other row of the test uses it."
  - id: F5
    severity: NIT
    class: consistency
    origin: "lens:code-correctness"
    location: "internal/fabriccore/removal_test.go:77"
    summary: "The driver of TestRefuseRemoval still copies LocalMode, though the diff removed the only row of that table that set it."
    fix: "Remove `LocalMode: tt.hub.LocalMode,` from the `fabriccore.RemoveFacts` literal that the loop of `TestRefuseRemoval` builds. Leave the `LocalMode` use in `TestRemoval` as it is."
---

The cut does what the board entry asks.
Every changed file is in `internal/fabriccore`, the four Bolt tests keep their names, and the only production edit is a comment.
Two outcomes that guard a risk lost their last row, and the change description is wrong or incomplete in a few places.
I judged the rows by reading.
I ran no test and broke no code.

### [MEDIUM] The parent-tips relation has no test left that asserts it

**Location:** `internal/fabriccore/parenttips_test.go#TestFastForwardAndParentTips`

**Issue:** The base file held one verdict row for each of the five relations.
The kept test runs only the fast-forward flow, although its name still says parent tips.

`Finalize` halts on a parent that is ahead of its upstream by anything but owed landings (`internal/landingshed/finalize.go:833`).
It goes on when the relation is equal.
If the rule answered equal for an ahead parent, that halt would be skipped, and the run would land on commits it does not own.
`MergeRule` does not stop it later, since `SyncAhead` goes on there.
That is a landing without its checks, one of the risks D2 names.
A wrong diverged answer has a backstop, because `MergeRule` refuses a diverged target.

What the tests over real git reach:

- `internal/landingshed/finalize_integration_test.go`, `internal/shedrecipe/entries_verifymerge_integration_test.go`
  and the verify-gate tests of `internal/websterengine` and `internal/weaverengine` all unset the parent's upstream.
  They reach only the no-upstream answer.
- `internal/loomcli/landlocally_integration_test.go` lands a second run while the parent is ahead by an owed landing.
  Finalize goes on there, as it would for an equal parent, so the test does not tell the two apart.
- The tests of `internal/landingshed` that name the other relations write the relation by hand.

D7 keeps only this test's rows that reset code.
The board entry's changes to D2 win over that, and ask for a row in an existing flow where nothing kept covers such a break.
All three lenses met this gap: one as the missing cover, two as the stale test name.

### [MEDIUM] No row reads an up-to-date merge off its record

**Location:** `internal/fabriccore/mergeflow_test.go#TestMergeFlows`

**Issue:** The diff removed `TestMergeRecord` and the verdict rows `BothSidesUpToDateOnTheRecord` and `UpToDateOnTheRecordRead`.
The two up-to-date rows that stay set `facts.UpToDate`, and `MergeVerdict` returns on that before it reads the record.
So the package calls `BothSidesAlreadyUpToDate` only where it answers false.

The path is real.
A squash merge of work the parent already holds is no ancestor, so the probe answers no, and the merge start then answers up to date.
`Finalize` reads the result at `internal/landingshed/finalize.go:728`.
If the merge is not reported as up to date, it records the parent's head as the run's own landing commit.
That is a record written wrong, the fifth risk the board entry adds.
`internal/landingshed/finalize_integration_test.go` lands an already squashed task again, but asserts only the outcome, the parent's head and the notices.
`internal/landingshed/finalize_landingrecord_test.go` sets `AlreadyUpToDate` by hand.

`_lym/landing/summary.md` lines 38 and 39 are wrong on both points.
They say the flow tables check an up-to-date attempt, and that no row has only one side up to date.
The `Committed` rows have a staged code side beside an up-to-date records side.

### [LOW] The change description's account of the removed tests is incomplete

**Location:** `_lym/landing/summary.md:29`

**Issue:** The list that opens with "These functions no longer have a unit test in this package" names eight functions.
A search by name finds 18 more that a test here named at the base commit and none names now.
The two parent-tips functions among them are F1's.

The replacement given for `TestSidesProgressed` does not reach that function.
`SidesProgressed` is called only from the step in `internal/fabricengine/coalesce.go:218`.
`PushPairAnchored` has a step of its own that always reports no progress.

"Nothing replaces them" is also too strong for `TestLandingsByRun`.
`internal/fabricengine/broadmerge_test.go:109` asserts the map that `LandingsByRun` builds.

### [LOW] A replay row computes its expected refusal with the production helper

**Location:** `internal/fabriccore/replay_test.go:169`

**Issue:** `ReplayRule` returns the result of `RefuseUnsupplied`, and the row now compares it with another call of the same helper.
The expected value was a literal before.
The harm is small: the row still fails if the rule stops refusing, and `TestRefuseUnsupplied` tests the helper.

### [NIT] The removal driver copies a field no row sets

**Location:** `internal/fabriccore/removal_test.go:77`

**Issue:** The row `ALocalRemovalOfABranchOwnBySuffixAsksNoOrigin` was the only one in `TestRefuseRemoval` that set `LocalMode`.
The copy now suggests a case the table does not run.

## Rejected

- Lens code-affected-set, NIT on commit `5cc2d53fd` ("a changed text breaks nothing they read" is too broad):
  no text changed, the message speaks of callers, and a pushed commit is not rewritten.
- Lens code-affected-set, MEDIUM for the incomplete function list: kept as F3 but at LOW.
  The one gap in it that carries a risk is F1.
- Lenses code-affected-set and code-correctness, the stale name `TestFastForwardAndParentTips`:
  no finding of its own, since F1 brings the rows back and the name is then right.
- `MergeEndedEntries` and `WithoutRemovedPairs` without a table:
  `internal/boardengine/originreconcileflow_test.go` asserts both results through a real reconcile.
- `OwedBy` without a table: `internal/webstercli/resetflow_test.go:102` asserts that a run's owed push is found.
- The merge refusals removed under one verb: continue, abort and both staging verbs each keep a row for foreign merge state.
  Continue, abort and tracked staging each keep one for no merge in progress.
  Merge-in and merge share one refusal function, and its rows stay under merge-in.
- Ways forward that discard: the refused records push, the gone branch, the rewound branch and the dirty records branch each keep a row.
