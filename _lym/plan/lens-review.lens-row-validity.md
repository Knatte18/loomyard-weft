```yaml
lens: row-validity
outcome: reported
```

Task: review the plan's test rows through the row-validity lens.

**BLOCKING**

1. **Card 9, D6 rule 2: the `TestLandedVerb` "the current directory" row cannot reach its refusal.**
   - Rule 2 checks a non-empty dir before the cwd check.
   - Any dir that equals or holds the current directory is non-empty, because the prime worktree is non-empty. So the call returns the non-empty refusal and its way forward, never the cwd one.
   - The row's check for the cwd way forward therefore fails, and the cwd branch is dead code.
   - Fix: check the cwd before emptiness.
   - Evidence: card 9, rule 2. `resolvePrime` forces the cwd to be the prime (`internal/reportcli/cli.go:61-77`).

**MEDIUM**

2. **Card 7, added-entry criterion: the row "a hand squash into the parent, then a failing gate (`recordingGate`) that halts, then a resume" never reaches a gate.**
   - Once the parent holds the squash, `ParentHoldsTaskWork` answers true.
   - `mergeUnlocked` then returns before any merge (`internal/landingshed/finalize.go:446-452`), and `actOnOutcome` answers `queueHeld`, which goes to `landHeld` with no gate (`finalize_queue.go:104-109`). So no halt happens.
   - `ParentHoldsTaskWork` is wired to `fabricengine.ParentHoldsTaskWork` at `internal/loomcli/landingdeps.go:170-176`, defined at `internal/fabricengine/replay.go:273`.
   - The row needs a state the parent does not hold, such as a task commit made after the squash, before the gate can fail. The card names none.

3. **Card 3, D3 "killed between a report copy and the record copy": the "block the record copy path with a directory, then answer" row passes whatever the write order.**
   - Blocking the record copy leaves the record copy absent either way.
   - Its check ("names no done ask whose report copy is missing") holds even if the code wrote the record copy first.
   - To fail when the order is wrong, the row must block the report copy path (`Kept/ask-<n>.report.yaml`), then assert that the record copy does not name that ask done.

4. **Card 9, D6 part-way failure: the `TestLandedVerb` row "a file under dir's sibling path made unwritable through `permkit.Chmod`" cannot be set up.**
   - Rule 4 creates `<dir>.extract` with `os.Mkdir` and refuses a sibling that already exists.
   - A test therefore cannot place an unwritable file under the sibling beforehand; it gets the leftover-sibling refusal instead of a part-way failure.
   - Fix: a tier0 row over `ExtractLanded` with a `TreeReader` fake whose `FileAtRevision` fails on the second file. The card's `TreeReader` seam allows this.

5. **Card 4, D4 second criterion, "or its turn given back": no row covers the give-back half.**
   - The planned row removes the attempt record only.
   - An escalate gives its turn back (`fixerrun.go:341-347`), and a failed start restores the record (`fixerrun.go:161-165`). Either could re-number copies if the sequence came from `Spent`.
   - The "escalate spends no attempt" row already exists (`fixerrun_test.go:236`). Running it twice in one row would reach the give-back.

**LOW**

6. **Card 4, `TestFixerRun_Outcomes` table shape.** The table runs one `setup` and one `run` per row (`internal/landingshed/fixerrun_test.go:215-229`). The new row "runs the fixer once, removes the attempt record, runs it again" needs a second run inside `setup`, or a subtest outside the table, plus a new want field for the copies. The card states neither.

7. **Card 3, helper test.**
   - `TestParentAsks_KeptCopiesHelper` has no `tiergate.Require`, which `PATTERN-test-speed` requires of every test.
   - The re-executed child runs `tmuxkit.Main` again (`internal/burlerengine/testmain_test.go:19-24`), so the 0.5 s estimate is optimistic.

8. **Card 9, `TestReadSegments_CodeSubdirAndItsArchivedGeneration`.**
   - The test compares `run.Segments` (`rounds_test.go:224-235`).
   - A decodable `parent-review/round-1` adds a parent-review entry to `Segments`, so "the same segments as without them" cannot hold as worded.
   - The D3 archived-round decoding is already pinned by `TestParseParentReviewRound`, and card 3 does not touch `reportengine`. Keep only the kept-copies half of the widening.

9. **Card 7, `TestFinalize_IndexRowOverRealParents`.**
   - The row "a cancelled run holds no row" runs no Finalize code, so it cannot fail.
   - The row "a beam landing's row holds its pull request URL" needs `PullRequest.BeamRecord`, which `landingDeps` sets only for pawl. Nothing says `queueHub.deps` can set it.
   - The `BeamRecord` branch of `writeIndexRow` fits better as a tier0 row of `TestFinalize_LandingRecordAndIndexRow` with a fake `BeamRecord`.

10. **Card 2, new top-level test.** `TestLandingRecords` repeats the writer and tolerant-parser shape that `TestUsageRecords` already covers for the sibling usage records (`internal/shedrun/usage_test.go:35`). Its rows could be rows of that test instead.

Calls made:
- grep for the packages and locations of the tests and helpers the cards name: the context lacked their files and package clauses.
- Read of the test package clauses, the burlerengine `TestMain`, `TestHistoryReads`' head and the nested-anchor exclude test: needed to judge cards 1, 3 and 8.
- Read of the `ParentHoldsTaskWork` wiring, `recordingParentMerger.Merge`, the `TestClient_Calls` and `TestUsageRecords` names, and the `TestFixerRun_Outcomes` table: needed to judge cards 2, 4, 5 and 7.
- Read of `TestReadSegments_CodeSubdirAndItsArchivedGeneration` and `fabricengine.ParentHoldsTaskWork`: needed to judge cards 7 and 9.
