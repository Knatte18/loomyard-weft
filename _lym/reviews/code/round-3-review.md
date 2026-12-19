---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "Held by the parent, and no Added after Discussion entry was added, so it stays open and is carried. The ruling's premise holds on this tree: a tier1 run of internal/boardengine on HEAD 2346c0cec (clean tree, lym gate test ./internal/boardengine --tier 1, 1,406 tests passed) left the package_costs row at 4,090 git calls, measured 2026-12-19T13:37:11 on septim; the round's commits e1f4d9cc1 and 2346c0cec drop no assertion. The carry is lowered to LOW because the ruling leaves nothing to build."
findings:
  - id: F1
    carries: F1
    severity: LOW
    class: design
    location: internal/boardengine/pushreplay_integration_test.go#TestPush_BoardReplay
    summary: "The halving bar of the board entry's second Done-when item is not met: internal/boardengine's tier1 git calls are 4,090 against 5,382, where 2,691 or fewer was asked. The parent's ruling accepts that figure, and the finding stays open only because it is held by the parent."
    fix: "No target change remains. The ruling reads: \"Accept 4,090 tier1 git calls (24% under 5,382) with no check dropped in place of the halving; the census puts 3,128 in the code under test and shared hub builds, beyond a test rewrite.\" Its premise holds on this tree: lym gate report's package_costs row for internal/boardengine tier1 reads 4,090, measured 2026-12-19T13:37:11 by a run on HEAD 2346c0cec, and _lym/landing/summary.md, the boardengine clause of docs/research/test-git-call-sources.md's preamble and its docs/research/README.md index entry all give 4,090. Leave the code and those figures as they are. The finding closes when an Added after Discussion entry settles it."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/boardengine/originreconcile_integration_test.go:381
    summary: "The run-scope subtest of TestReconcileOrigin_EndedRuns now takes hubforge.CopyRegistered(t, &reconcileTaskFinishedHub) after the test installs the process-global Bolt replayers with boardkit.InstallReplay(t) at its top (line 181). PATTERN-test-isolation's Hub fixtures section says: \"A test that installs a process-global seam takes its copies before installing it.\" When this subtest is the first to copy the template, the template's build, publishReconcilePairs adding the two pairs through fabricengine, runs with the replayers registered."
    fix: "In internal/boardengine/originreconcile_integration_test.go, delete the boardkit.InstallReplay(t) call at the top of TestReconcileOrigin_EndedRuns (line 181). Call boardkit.InstallReplay(t) inside each of its three subtests instead, on the line right after the subtest takes its hub: after h := newReconcileHub(t, \"land\", ...) in the hub-scope subtest (line 227), after h := hubforge.CopyRegistered(t, &reconcileTaskFinishedHub) in the run-scope subtest (line 381), and after h := newReconcileHub(t) in the Bolt replay subtest (line 418). This is the order TestReconcileOrigin_OwnedElsewhere's subtests already use (lines 559-560, 615-616, 677-678). Each subtest still installs the replayers before its first reconcile, so no assertion changes. boardkit is already imported by the file. Unverified: whether the template's build gives a different result with the replayers registered; the fix rests on the PATTERN rule's text, not on a failure seen."
  - id: F3
    severity: BLOCKING
    class: design
    location: internal/boardengine/ownerset_integration_test.go:108
    summary: "newOwnerFixture rebuilds the copied fixture's paths from literals that other functions also write: \"remote.git\" (line 110), which newBareRemote in sync_integration_test.go:37 also writes, and \"side\", \"hub\" and \"other\" (lines 108, 111, 112), which buildOwnerFixture also writes (lines 120, 121, 186). PATTERN-code-conventions' Named constants rule says: \"Writing a name or path that can go stale: one named constant, declared once and referenced everywhere, never a repeated literal.\" A rename in the builder or in newBareRemote leaves the copy's paths pointing at nothing."
    fix: "In internal/boardengine/ownerset_integration_test.go, have buildOwnerFixture return the *ownerFixture it built (bare as newBareRemote returned it, boardDir, otherDir as filepath.Join(side, \"other\"), seedHead), as it did before this change. Keep that *ownerFixture on ownerTemplate in place of the seedHead field. In newOwnerFixture, derive each path of the copy from the template's fixture: take filepath.Rel(template.root, path) and join the result onto the copy's root, for bare, boardDir and otherDir. Then delete lines 108-113's literals, so \"side\", \"hub\", \"other\" and \"remote.git\" each stay written only where buildOwnerFixture and newBareRemote make the directories. The bare path keeps its filepath.ToSlash form only in the git config the builder writes; filepath.Rel cleans both separators, so the derived bare path is native, as line 110 gives it today."
---

### [LOW] The halving bar is unmet, and the parent's ruling accepts 4,090

**Location:** internal/boardengine/pushreplay_integration_test.go#TestPush_BoardReplay

**Issue:** The board entry's second Done-when item asks that the package's git calls per tier run fall by at least half from 5,382, to 2,691 or fewer.
On the tree under review the tier1 row reads 4,090.
I measured that on this tree myself: `lym gate test ./internal/boardengine --tier 1` on HEAD 2346c0cec with a clean tree passed 1,406 tests, and `lym gate report`'s package_costs row then read 4,090, measured 2026-12-19T13:37:11 on septim.
The earlier row, from the code-burler-fix call at 13:29:53 that started after HEAD's commit at 13:29:23, read the same figure.
The parent ruled to accept 4,090 with no check dropped.
The round's two commits drop no assertion: e1f4d9cc1 swaps the run-scope case's two added pairs for a copy of the registered two-pair hub and builds the owner fixture once per binary, and 2346c0cec changes only how the copied fixture's origin URL is written.
The finding is held by the parent and no added entry settles it, so it is carried, lowered to LOW since nothing is left to build.

### [BLOCKING] The run-scope reconcile case copies a registered hub after the test installs the Bolt replayers

**Location:** internal/boardengine/originreconcile_integration_test.go:381

**Issue:** `TestReconcileOrigin_EndedRuns` calls `boardkit.InstallReplay(t)` at its top.
That registers `boardengine.FabricReplay` and `hubevents.Replayer` with `fabricengine.RegisterBoltReplayer` once per binary (internal/testkit/boardkit, `InstallReplay`).
This round's change to the run-scope subtest takes `hubforge.CopyRegistered(t, &reconcileTaskFinishedHub)` after that install.
A registered template is built on its first copy, and this template's build adds two pairs through `fabricengine`.
PATTERN-test-isolation forbids exactly this order: a build must not run code whose result a process-global registration changes, and "A test that installs a process-global seam takes its copies before installing it."
The same file's `TestReconcileOrigin_OwnedElsewhere` keeps the rule: each subtest copies its hub, then installs the replayers.
The hub-scope and Bolt replay subtests take `newReconcileHub` copies after the same top-level install too.
The fix moves the install into each subtest and so puts those copies in the right order as well.

### [BLOCKING] The copied owner fixture repeats its builder's path literals

**Location:** internal/boardengine/ownerset_integration_test.go:108

**Issue:** `newOwnerFixture` copies a template that `buildOwnerFixture` built, then rebuilds the fixture's paths by hand.
It joins `"side"`, `"hub"`, `"other"` and `"remote.git"` onto the copy's root.
The first three are written again in `buildOwnerFixture`, and `"remote.git"` is the literal `newBareRemote` uses in sync_integration_test.go.
Nothing ties the two sides together, so renaming one directory in the builder or the bare remote's name breaks every owner test at the copy's paths.
PATTERN-code-conventions bars such a repeated literal.
Deriving the copy's paths from the template's own fixture paths removes the repetition without a new constant.

## Rejected

- Focus item 2, coverage: every check the base tests made is still made, or is named in `_lym/landing/summary.md` and a `Loosened-Check` trailer.
  The dropped `raddlefile`, `raddleback`, `pruned` and `removedraddle` rows are rule rows of `fabriccore`'s `TestFinalizeEntered` (`RaddleFileAtDone`, `RaddleFileAtRemoved`, `NoRow`) and `TestEndedRuns` (`History_AHistoryRunEndedIsDone`).
  A Bolt fast-forward's `repo_advanced` is still asserted at boltreplay_integration_test.go:335, and after a set-aside at originreconcile_integration_test.go:486.
  The dropped `PushesBeforeItReturns` row's checks (no error, the status on origin, the local status, no backoff) are held by both rows of `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin`.
  The folded sync test's file list is asserted by the sync scenario's board-write step, together with `board.json`.
  No shared state leaks between subtests: each hub-scope subtest only reads the one report, and `CopyRegistered` and the owner template each hand every test a copy of its own.
- Focus item 3, recorded figures: the summary's `## Git processes measured`, the study's preamble clause and its index entry each give 4,090 against 5,382, matching the latest tier1 row for this tree.
- `gitkit.CommitOnBare`'s doc comment says "no hook of bare runs".
  `git fast-import` updates the ref through a ref transaction, so a `reference-transaction` hook of the bare would likely still run, and only the receive hooks are skipped.
  The incremental round admits no new finding below BLOCKING, so this is noted here only.
- The merge danger's `two-way` door and `tests` blast radius hold: only test files and the test git kit change, and `CommitOnBare`'s callers are all tests.
