---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: handler
    location: "internal/landingshed/finalize_integration_test.go#stepLandsUnsquashedWithPushesOff"
    summary: "No kept test fails when Finalize swallows a failed board done mark with pushes off, so a landed task could stay unmarked for good with the run Done."
    fix: "In stepLandsUnsquashedWithPushesOff make deps.MarkTaskDone return an injected error on its first call and nil after that. Call callRealFinalize first and require an error that wraps the injected one. Then set deps.MergeRecordPath to a fresh landingshed.MergeRecordPath(t.TempDir()), as stepLandsOnce does, and run the existing requireRealDone and its assertions, with marked expected at 2 instead of 1. Add to the TestFinalize_MergeMarkPushOrderAndVerdict row of _lym/landing/summary.md that the flow also holds the failed mark. Unverified: that the second call over the non-squash landing is Done and leaves the parent head with 2 parents, and that the moved assertion fails when markTaskDone drops the error; both were read, not run."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: "internal/landingshed/finalize_integration_test.go#stepLandsUnsquashedWithPushesOff"
    summary: "The deleted TestFinalize_RecordsWhetherTheLandedDiffIsEmpty alone held that a landing whose path read fails is recorded as not empty; the flow drives only successful reads, so a wrong empty-landing record can now land unseen."
    fix: "In stepLandsUnsquashedWithPushesOff wire landed := recordLandings(t, h, &deps) and read the parent head before the landing as parentBefore. Wrap deps.ChangedPaths so that, during the first Finalize call only, it returns an error when its `to` argument equals the parent's current HEAD and differs from parentBefore, and otherwise calls the real read; that matches only the read landedDiffEmpty makes after the parent-side merge. After that call assert that landed() holds the parent's head with EmptyDiff false. Restore the real read before any second Finalize call in the step. In _lym/landing/summary.md say that the flow reads the record for a landing with work, an empty one and a failed path read. Unverified: that the assertion fails when landedDiffEmpty ignores its error; read, not run."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: "internal/landingshed/finalize_test.go#TestFinalize_StuckReasons"
    summary: "Three refusals of Finalize lost their only test with no kept holder named: a missing parent pair, a failed commit of the parent's run records, and a failed sandbox reap; the trailer's claim that the refusals keep a row is not true for them."
    fix: "Add three rows to the existing table TestFinalize_StuckReasons, with row fields openerErr, recordsErr and reapErr wired in the loop: openerErr returned by parentOpener, recordsErr through deps.CommitParentRecords, reapErr through deps.Reap, each set only when non-nil. All three want wantMerges 0. The missing pair and records rows use resolved(false) and want the substrings 'no live pair for parent branch' and 'run records could not be committed'; the reap row wants 'the sandbox reap failed'. Assert each injected error's text too, and no full wording. Name the three rows in the TestFinalize_StuckReasons line of the kept table in _lym/landing/summary.md, under the rule that a refusal is tested once for each verb that must make it."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: "internal/landingshed/finalize_owner_test.go:234"
    summary: "TestFinalize_OwnerChecks now accepts any transient class where it required TransientGitTransport, and no Loosened-Check line names that change."
    fix: "At line 234 replace the condition shedengine.TransientOf(err) == \"\" with shedengine.TransientOf(err) != shedengine.TransientGitTransport, and let the message say a git-transport transient mark is wanted. finalize_owner.go sets that class on both paths the wantTransient rows drive (ownerChecks and handedOverStop)."
  - id: F5
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "internal/landingshed/landing_fixture_test.go:507"
    summary: "The new shared fixture file carries three things nothing uses: resultByCommand is never set, closureCalls is never read, and gateBaseCall has no user."
    fix: "In internal/landingshed/landing_fixture_test.go delete the field resultByCommand with its comment (lines 506-507) and the branch that reads it (line 544), the field closureCalls (line 559) with its increment (line 574), and the constant gateBaseCall (line 590)."
  - id: F6
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: "docs/research/no-fake-other-modules/loom-landing.md:102"
    summary: "The waitWorld row this change rewrote still names newMergeInFixture and parentalign_test.go, which the tree does not hold, and the rewritten resolver row leaves out upToDateResolver."
    fix: "In docs/research/no-fake-other-modules/loom-landing.md, line 102, drop newMergeInFixture from the stand-in cell and parentalign_test.go from the files cell. In line 97 add `upToDateResolver` to the stand-in cell; it is defined in internal/landingshed/finalize_preverify_test.go, which the finalize_*_test.go entry already covers. Leave the rows this change did not edit as they are."
---

# Review of round 1: the landing test cut

The flow drives all five steps D3 asks for, through the real verify code and real pairs.
Test lines fall from 16744 to 15126 and git calls from 1073 to 780, and no production file changes.
Nothing here blocks.
The findings are three gaps left by deletions, one loosened assertion and two leftovers.
I ran no test; this review rests on reading.

### [MEDIUM] A failed done mark with pushes off is no longer tested

**Location:** `internal/landingshed/finalize_integration_test.go`, `stepLandsUnsquashedWithPushesOff`

**Issue:** The deleted `TestFinalize_MergeMarkPushOrderAndVerdict` had the row "a failing board write returns an error".
With pushes off, Finalize writes the done mark itself and no later push follows, so `markTaskDone` returns the error to have the landing stepped again.
If it swallowed the error, the run would be Done and the task would stay unmarked: a run state written wrong.
The board entry keeps a test that alone guards that, or moves its assertion into a kept flow.
The step's `MarkTaskDone` never fails, and the other tests that set the seam return nil too.

### [MEDIUM] A failed read of the landed paths is no longer tested

**Location:** `internal/landingshed/finalize_integration_test.go`, `stepLandsUnsquashedWithPushesOff`

**Issue:** `landedDiffEmpty` records a landing as not empty when its path read fails.
If that error were ignored, the empty path list would record a real landing as empty.
`internal/battencli/dobbyreads.go` reads that flag.
The change description says the flow covers the deleted test because it reads the written record, but the flow only drives reads that succeed.

### [MEDIUM] Three refusals lost their only test

**Location:** `internal/landingshed/finalize_test.go`, `TestFinalize_StuckReasons`

**Issue:** The board entry asks that the kept test driving the same refusal through the same verb is named before a refusal's test is deleted.
A search of all test files finds none for a missing parent pair, a failed commit of the parent's run records or a failed sandbox reap.
Nothing now fails if Finalize never calls the reap; the test in `internal/loomcli` only checks that the seam is wired.
The breaks are milder than lost work, so this is not blocking.

### [MEDIUM] The transient class check is looser, and no trailer says so

**Location:** `internal/landingshed/finalize_owner_test.go:234`

**Issue:** The base required `shedengine.TransientGitTransport`; the row now passes on any non-empty class.
`TestLocalLanding_FlowOverOneHub` holds the exact class only for an origin unreachable from the start.
Nothing holds it for the owner read after the merge.
Both the code-correctness and the code-affected-set lens found this.

### [LOW] Unused content in the shared fixture file

**Location:** `internal/landingshed/landing_fixture_test.go:507`

**Issue:** `resultByCommand`, `closureCalls` and `gateBaseCall` have no user.
They were unused before the move, but the new file is meant for the later parts to build on.
Two lenses found this.

### [LOW] A rewritten stand-in row names things the tree lacks

**Location:** `docs/research/no-fake-other-modules/loom-landing.md:102`

**Issue:** The change rewrote this row's file list and left two stale names in it.
The resolver row, also rewritten, omits a resolver that still stands.

## Focus

1. All five steps run through the real verify code and real seams, and their assertions can fail.
   The failing gate asserts `HaltFixerSpent`, so it does not pass on the halt for a gate that judged no code.
2. F1, F2 and F3 are the gaps found among the deletions.
3. No content of L2 to L5 was taken, and no replaced row still stands.
4. The named holders exist.
   The count is right in the last commit, 14 of 19.
   F3 and F4 are where the trailers fall short.
5. See F5. No production function lost its last caller.
6. See F6.
7. The figures are stated, with no rise.
   The report's tier1 row holds 780 git calls.
   The run that gave the before figure is no longer shown as a tier1 row, but the package's cost baseline also holds 1073.

## Rejected

- Unexport `HeadAheadWording` and `AheadCommit`: D1 leaves production code alone, and `headAheadReason` still calls the function.
- Restore the reworded bullet in `docs/research/test-git-call-sources.md`: the record's acceptance criteria say no doc names a test the part deleted, and that asks for the edit.
- The comment on `Finalize.Call` about a parent commit arriving after the gate: the change description reports it for a check by hand, and D1 leaves production code alone.
