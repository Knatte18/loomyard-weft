---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: decision
    location: internal/fabricengine
    summary: The board entry asks to move the rules that still live only in the engine and cut the engine tests to about one real-repository test per action kind and flow shape, but rules remain in the engine and top-level engine tests only fall from 472 to 465
    fix: "Two choices. (1) Continue in this run: move the rules the change description lists as still in the engine (origin target selection for a reconcile, the pushed-path filter of a records commit, the sibling junction census, the git output parsers, the seed-push outcome) into internal/fabriccore as table rows, then delete the engine tests those rows cover, keeping one real-repository test per action kind and flow shape. (2) Accept this change as a partial step and file the remaining moves and the test cut as a board note for a new task. The record holds no Added after Discussion entry narrowing the goal, so the choice is the parent's."
  - id: F2
    carries: F8
    severity: LOW
    class: design
    location: internal/fabricengine/integrateweft.go:334
    summary: One engine delegate of a moved rule remains, the exported one-line DeriveWarpName at internal/fabricengine/clone.go:891, which only returns fabriccore.DeriveWarpName
    fix: "In internal/fabricengine/clone.go, delete the function DeriveWarpName (line 891 with its two doc lines). In internal/fabricengine/cloneflow.go:157, call fabriccore.DeriveWarpName(url) instead; that file already imports internal/fabriccore. In the tests of package fabricengine_test, replace fabricengine.DeriveWarpName with fabriccore.DeriveWarpName at warpbinding_clone_integration_test.go:148, livestate_verbs_test.go:953, clone_adopt_test.go:161 and clone_adopt_test.go:342. clone_adopt_test.go already imports github.com/Knatte18/loomyard/internal/fabriccore; add that import to warpbinding_clone_integration_test.go and livestate_verbs_test.go, which lack it. No non-test caller outside internal/fabricengine was found by a search of internal/ and cmd/. Then run lym loom fmt on each edited file, since clone.go may no longer need an import it held."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: open
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: resolved
  - id: F10
    status: resolved
---

### [MEDIUM] The engine keeps rules and tests the board entry asks to move and cut

**Location:** `internal/fabricengine`

**Issue:** This carries F3, which the run's parent rules on.
The decision record's `## Goal` asks to move the rules that still live only in the engine into `fabriccore`, then cut the engine tests to about one real-repository test per action kind and flow shape.
The change description lists rules still in the engine, and top-level engine tests go from 472 to 465 (473 to 466 `func Test` lines counting `TestMain`, by `git grep` at the base and at HEAD).
The record holds no `Added after Discussion` entry that narrows the goal, so F3 stays open.

### [LOW] An exported one-line delegate of a moved rule remains in the engine

**Location:** `internal/fabricengine/integrateweft.go:334`

**Issue:** This carries F8, kept at its location path since `clone.go` is not in the changes file.
The delegates F8 named are gone: a search of `internal/` finds no `anchorJoin`, `normalizeWarpURL`, `warpURLTransportIdentity`, `listsLinkedWorktree`, `rewriteKind`, `matchParentBranch` or `trailerValue(`.
One delegate of the same kind remains at `internal/fabricengine/clone.go:891`: `DeriveWarpName` returns `fabriccore.DeriveWarpName(rawURL)` and nothing else.
Its callers are `cloneflow.go:157` and four test sites in the same package.

## Focus answers

- Deleted or trimmed engine assertions.
  Each one I traced reaches a `fabriccore` row, or a test that still stands:
  - the messages built by the clone directory check, the unchecked-out clone and the hub repository URL moved into the core with their rows;
  - the scan-failure entry has `TestScanFailurePollution`;
  - the remote-only reset refusal is still asserted through `TestResetPairCode_OursMergeThenRerunConverges`, and its listing through `webstercli`'s reset test;
  - the SkipGit row of `TestResetPairCode_RemoteHalf` is restored at `:321`;
  - `pushFailuresOf`'s matching keeps the `BareTeardownRefusal`, `HandedOver`, `TakeoversError` and `Nil` rows and the joined-failure rows;
  - `OpenParent`'s engine-built message is held by `TestOpenParent_PrunableParentDirRemoved`, which asserts `res.Branch`;
  - the detached-restore dirty read is held by `loomcli`'s finalize queue test, `ADirtyWorktreeIsStuckNamingItsPaths`.
- `PrimeCodeRefusalStands` (`landing.go:61`) keeps only non-owed code records, so owed-only records return `false, nil` before the branch is read.
  `TestPushPrimeCodeTip` asserts `true, nil` after a refused push, at `landing_integration_test.go:80`, and `false` after the clear.
- `builderCallCap` is 2001.
  `lym gate test ./internal/fabricengine ./internal/fabriccore` at tier0 passed `TestEngineTests_StayWithinTheBuilderCallCap`.
  The test checks only that the total does not exceed the cap, so it does not show that the total equals 2001; the commit's `Loosened-Check:` trailer records 2001 as the reported total, and 2001 is below the base's 2035.
- `internal/fabriccore/recordslive.go` is gone.
  Each core function that remains decides something beyond returning its argument.
  The thinnest are `BeamLineRefusalFor`, `CodeTipReadKept`, `ClassifyTaskPath` and `WaitOnPushLockAgain`, each a comparison the engine branches on.

## Rejected

- The core rules that take a reading function (`DecideRemoteReset`, `DropLocalActsOn`, `DecideCodeMove`, `ClassifyRewrite`, `CommitsPastMergedHead`, `CodeTipFromTransition`, `JudgePairHealth`) were checked against PATTERN-fabric-core's phased-snapshot rule.
  The core still imports only the standard library and `fabriclayout` and runs no git itself.
  The rule's precedent, `fabriccore.ReachableAnchor`, already takes such a function, so I did not judge it a violation.
- `opts.SkipPush` reaching `DecideRemoteReset` has no real-repository row left.
  The core row covers the decision, and the "repository with no remote" row covers the skipped-remote flow that still resets the checkout.
- `TestCloneHub_RefusesAWarpRemoteWhoseHeadNamesANonexistentBranch` now asserts only an error and no residue.
  A broken check would let `CloneHub` succeed, which the test still catches, and the wording is a core row.
- `AheadByOnly` has no engine test of its own.
  It shares `commitsPastUpstream` with `LandingCommits`, which `TestParentAheadReads` still pins, and its verdict is `fabriccore.OnlyTips`.
