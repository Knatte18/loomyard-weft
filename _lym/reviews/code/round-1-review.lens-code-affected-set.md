```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on `git diff 31ce8104e..HEAD`. The findings are at the end.

## Affected set per change

1. **Fixtures moved to `landing_fixture_test.go`**
   - **Users:** every other fixture symbol has one outside the file, or a use inside it.
   - **Not covered:** `closureCalls`, `resultByCommand` and `gateBaseCall` have no user (F3).
   - **`recordingParentMerger` lost fields:** the kept tests no longer set them. The compile is left to the gate, since I ran none.
2. **Deleted files** (`commitstatus_test.go`, `finalize_handoff_test.go`, `publish_test.go`, `publish_verify_test.go`)
   - **Live references:** none in Go code, pattern files, config or tooling. The hits left are historical research data.
   - **Generated report:** `docs/benchmarks/test-redundancy.md` still names removed tests, and the change description says so. Covered.
3. **Deleted and renamed test names in comments and `testtiming:keep` directives in `landingshed`**
   - Every test name of the `Test…_…` form that a comment there cites still exists. Covered.
4. **Production symbols whose tests went**
   - `BranchPoint` and `SetAlignedTip` have callers outside the package. `TestAwait_AheadAwaitMergesAndSettlesOverARealHub` asserts the aligned tip that `AlignTip` leaves. Covered.
   - `HeadAheadWording` and `AheadCommit` lost their only user outside the package. Not covered (F4).
5. **`TestFinalize_OwnerChecks` assertion on the transient class**
   - `TestLocalLanding_FlowOverOneHub` still asserts the exact class when origin is unreachable.
   - Nothing asserts it for the owner read after the merge. Not covered (F1).
6. **Holders named in the `Loosened-Check:` trailers and the change description**
   - The named tests exist. The trailers do not name the loosening in item 5 (F1).
   - The first commit's count of 16 of 21 is corrected by the third commit. Covered.
7. **`docs/research/no-fake-other-modules/loom-landing.md`**
   - The names of the deleted files are gone. Edited rows still name things the tree lacks (F2).
8. **Outcomes in `no-fake-other-modules.md`, `test-cut-fault-study.md`, `test-git-call-sources.md` and their README entries**
   - The `no-fake-other-modules.md` and `test-cut-fault-study.md` outcomes match their README entries. The README entry for `test-git-call-sources` was changed too, but my view of it was cut off, so I did not compare it.
   - A sentence in the body of `test-git-call-sources.md` was changed as well (F5).
9. **Stencils, output keys, messages, record shapes and declared PATTERN changes**
   - None changed, and no pattern file names a removed test. Covered.

## Findings

**F1. MEDIUM, `consistency`: `internal/landingshed/finalize_owner_test.go:234`**
- **Summary:** The check of the transient class was loosened with no trailer that names it.
- **Evidence:**
  - The base asserted `shedengine.TransientOf(err) != shedengine.TransientGitTransport` (base file, line 212). HEAD asserts only that the class is not empty.
  - `finalize_owner.go:167-173` (`handedOverStop`) sets that class for an unreadable owner after the parent-side merge. No other test I found asserts it on that path.
  - The trailer for `TestFinalize_OwnerChecks` names only "the rows that vary the adopt command and the resume subtest".
- **Fix:** Compare with `shedengine.TransientGitTransport` again in the existing table.

**F2. LOW, `consistency`: `docs/research/no-fake-other-modules/loom-landing.md` (the `landingshed` table, the `waitWorld` row)**
- **Summary:** The diff rewrote this row's file list but left `newMergeInFixture` and `parentalign_test.go` in it, and neither exists.
- **Evidence:**
  - The package holds `aheadalign_test.go`, and a search for `newMergeInFixture` finds nothing in any test file. Both names were already stale at the base.
  - The edited resolver row also leaves out `upToDateResolver`, which `finalize_preverify_test.go:22` defines.
  - The untouched `fakeFixerSeats` and `MailAgent` rows still name `parentalign_fixer_test.go` and `parentalign_test.go`.
- **Fix:** Correct the names in the rows this change edits.

**F3. LOW, `consistency`: `internal/landingshed/landing_fixture_test.go:507`, `:559`, `:590`**
- **Summary:** The new shared file carries three things nothing uses.
- **Evidence:**
  - `resultByCommand` is read at line 544 and never set.
  - `closureCalls` is only incremented, at line 574.
  - `gateBaseCall` is only declared.
  - All three were already unused in the base's `verifygate_test.go` (lines 43, 96 and 127), so the move carried them over.
- **Fix:** Delete them, with the branch at line 544 and the increment at line 574.

**F4. LOW, `consistency`: `internal/landingshed/parentmerge.go:296` and `:307`**
- **Summary:** `AheadCommit` and `HeadAheadWording` stay exported, though the deleted `TestHeadAheadWording` was their only user outside the package.
- **Evidence:** At HEAD every use is inside `parentmerge.go` (lines 283, 290, 292 and 307). At the base the only other user was `parentmerge_test.go:78-96`, in the external test package.
- **Limit:** This is not a breach of the record's rule on production functions whose last caller is a deleted test, because `headAheadReason` still calls the function. The record also says each part "leaves production code alone".
- **Fix:** Unexport both, or leave them to a later part.

**F5. NIT, `consistency`: `docs/research/test-git-call-sources.md`, the "Heaviest tests" bullet**
- **Summary:** The diff rewords a measured finding in the report's body.
- **Evidence:** `pattern/PATTERN-research-preamble.md:18-19` says a change that acts on a study updates the preamble and the index entry "and leaves the rest of the report as it was". The original line named the test measured at that commit, and the updated outcome already records the later cut.
- **Fix:** Restore the original line.

## Tool calls

I made 4 calls and created no throwaway repository.

1. **Fixture symbols at HEAD and base, and test names cited in comments.** My context did not hold the base's use of the unused fixture fields.
2. **Callers of the exported symbols, the test files behind each stand-in row, and references to the deleted files.** My context held no full list per stand-in.
3. **Pattern files, tooling and other packages for the changed test names, and any test of the head-ahead refusal.** These lie one hop beyond the manifest.
4. **The research docs' diff beside the preamble rule and the record, the base's file list, and every assertion on a transient class.** My context held only a summary of these, and the base assertion was missing.
