---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: scope
    location: internal/fabriccore/mergeflow_test.go:21
    summary: "Fabric test code grows by 885 lines over the range (745 at the last round), though the added entry and the acceptance criteria require each part to shrink it; the parent ruled this in scope"
    fix: "Cut the concern's test code until `git diff --numstat 46cdb70385dec374d51b6f815bed620518d5c870..HEAD` shows fewer added than removed `_test.go` lines over internal/fabricengine, internal/fabriccore and internal/fabriccli together, and list each cut test and its holder in the commit message. Keep one core table per flow and one seam test per flow shape. Where to cut: (1) in internal/fabriccore (mergeflow_test.go, merge_test.go, takeover_test.go, handover_test.go) delete near-duplicate rows and repeated fixture builders; (2) move the MergeUntrackedFiles assertion and the untracked-file-left-out assertion of mergestagetracked_integration_test.go into the StageAndContinue row of TestMergeLifecycle_Snapshot and delete that file; (3) delete writeHandOverMark in rejectedtakeover_integration_test.go and call the exported fabricengine.WriteHandOverMark; (4) review the engine's merge integration files for rows the core tables hold, a deletion needing no proof under the added entry. Unverified: that these reach a net cut; the engine's merge crucible, recovery, lock and record test files were not read for redundancy. If a net cut cannot be reached without dropping a rule no other test guards, send the parent the remaining figure and the rules that block it."
  - id: F11
    severity: BLOCKING
    class: consistency
    location: internal/fabricengine/takeoverrun_integration_test.go:112
    summary: "TestTakeOverRun's not-parallel comment omits two process-global seams every row installs, which PATTERN-test-speed requires the comment to name"
    fix: "Rewrite the comment above TestTakeOverRun so it names all the process-global state the test touches: the run-records paths and run locks seams that newTakeoverFixture installs through SetRunRecordPaths and SetRunLocks, and the package variables takeoverBeforePushHook and archiveTagPushHook."
prior:
  - id: F1
    status: open
    answer: "The code does not do what was ruled in scope: the net figure is +885 (+2536 −1651), and no added entry waives it."
  - id: F2
    status: resolved
    answer: "The kit is deleted, no import of it remains, and the inventory rows match."
  - id: F3
    status: resolved
    answer: "The done entry is written by the board's own writer from a second clone and pushed by SetStatusPushed."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
---

### [BLOCKING] Fabric test code still grows

**Location:** `internal/fabriccore/mergeflow_test.go:21` and the other new core test files.
**Issue:** `git diff --numstat` over the `_test.go` files of the range gives `internal/fabricengine` +688 −1650, `internal/fabriccore` +1726 and `internal/fabriccli` +122 −1, a net of +885 lines.
The added entry "The restructure cuts fabric's test code, it does not only move it" says review raises a part whose test code grows or barely shrinks.
No recorded ruling covers the growth.
The entry on core flow tables requires tables but does not waive the shrinking.
The round 1 fixes added to the figure.

### [BLOCKING] The not-parallel comment names half of the shared state

**Location:** `internal/fabricengine/takeoverrun_integration_test.go:112`
**Issue:** The comment gives two package hooks as the reason the test is serial.
Every row also builds `newTakeoverFixture`, which swaps the process-wide run-records paths and run locks.
A reader who removes the hook rows would conclude the rest may run in parallel.
The change is small; it is graded BLOCKING because it departs from a listed constraint.

## Focus verdicts

- **Test size:** the added entry is not met and no ruling covers it (F1).
- **Removals and cuts:** the two named cases are now held.
  The re-anchored row of `TestIntegrateWeft` asserts the local marker commit lands in `Skipped`, and `TrackedFileOfSkippedNameCounts` asserts the skipped untracked file stays out.
  Two other removals are not held, listed under "Seen and not raised".
- **New and changed tests:** no new stand-in was found.
  The board record in the shed test comes from the board's own writer.
  The marshalled shed status in `pairteardown`'s `plantRunRecord` predates the change and is listed in the stand-in inventory.
  Emptying a record on origin in `adoptcli` and `pairteardown` writes no record content.
  No test was found sitting above the lowest tier that reaches its behaviour.
- **Test support and dead code:** a search found no remaining reference to `takeoverkit` or `ErrUnmergeableState` in code, and `mergeresolve` and the stand-in inventory match.

## Seen and not raised

These are below BLOCKING, so this incremental round raises no finding for them.

- MEDIUM, lost coverage: the deleted row `HandedOverRunAtItsLandRowIsStillSetAside` was the one test found that reaches `how != EndedHandedOver` in `withoutFinalizeEntered` (`internal/fabricengine/replay.go`) with local state that reads as past Finalize.
  The commit that deleted it says `HandedOverRunsCommitsAreSetAsideAndTheOthersLand` holds it whatever the row, but that row plants no local `Land` status.
  By reading the tests, dropping the condition would fail none of them; this was not checked by mutation.
  The code itself is unchanged and correct.
  A local `Land` batten status for the taken-over run in that shed row would restore the check.
- MEDIUM, loosened check: `pinnedMergeReasons` in `mergevocab_test.go` is now a hand list that nothing compares with the core's declared constants.
  A new reason added to `mergereasons.go` and to `TestMergeReasons` alone would escape the side-free and path-free checks of `TestMergeVocabulary_GuardReasonSetIsClosedAndSideFree`.
- NIT: `rejectedtakeover_integration_test.go` no longer holds a rejected-takeover test, only the diverged pair and a mark writer.
- NIT: `Fabric.MergeBlocked` now repeats the body of `foreignMergeStatePresent` instead of calling it.

## Rejected

- `TestHandOverError` testing an unexported helper: its lost-lease branch needs a race that the public surface does not offer a test.
- Dropping the second read of the parent branch before its reset in the hand-over: `resetKeepUnderArchive` still refuses unless the tag on origin is at the checked-out tip.
- `KindMergeStaged` recorded before the record's second save: the card asks the start runner to record it.

## Verification

`lym gate test ./internal/fabriccore ./internal/mergeresolve` passed at tier0, 779 of 779.
No tier1 test was run in this round.
The moved flows' failure paths were compared with the removed code by reading, and no behaviour defect was found.
