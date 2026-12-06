```yaml
lens: code-tests
outcome: reported
```

My task: the code-tests lens, which finds the test that pins each critical behaviour the diff adds, and flags redundant tests.

**Per critical behaviour, the test that pins it:**
- **`WriteRuling` adds the section last, appends a block, and rewrites a block of a known ID with no other byte changed:** `TestWriteRuling` (`internal/discussionparser/rulings_test.go:436`), rows FirstRulingAddsTheSectionLast, SecondRulingAppendsItsBlock and RulingOfAKnownIDRewritesItsBlock.
- **`WriteRuling` refuses a bad ID, an empty call or an unclosed block and leaves the record unchanged; a missing record wraps `os.ErrNotExist`:** `TestWriteRuling_RefusesWithoutWriting` (`rulings_test.go:504`).
- **`RulingLines` reads the blocks back in record order:** `TestWriteRuling`, through its `wantLines` check.
- **`IdentityText` strips the ruling blocks and the heading the first write added, but still sees a writer's prose under the section:** `TestIdentityText`, rows TwoRulingsWrittenByWriteRuling and ProseWrittenUnderARuling (`identity_test.go:60-82`).
- **`Citations` skips the Rulings section:** no test. This is not critical: a break gives a false citation finding, not wrong code or data loss, so no finding.
- **`SettleRulings` records every ruling with a stable ID, gives one note per follow-up in the task's project with its module labels, and rewrites the same rulings and note on a relaunch:** `TestSeam_JudgeRulings` (`internal/shedarbiter/call_test.go:1349-1493`).
- **A hand-on records no ruling:** `TestSeam_JudgeRulings`, through its `wantCause` branch and `len(recorded) != 0`.
- **A follow-up note lands in the project of the run's own entry, and a deferred-findings note stays in no project:** `TestBoardNoteFiler` (`internal/loomcli/boardnote_integration_test.go:16`).
- **`ReadArbiterVerdict` reads the new `follow_up` mapping and refuses one with no labels:** `TestReadArbiterVerdict` (`internal/loomengine/arbiter_test.go:282-295`).
- **`decision rule` writes and commits on a closed scope; it refuses an open scope, `--by arbiter` and an empty call without writing:** `TestDecisionRuleVerb` (`internal/loomcli/ruling_test.go:458`).
- **The landing appends the rulings after the regression check, and an unreadable rulings seam fails before the merge:** `TestFinalize_MergeOptionsCarriesComposedMessage` row RulingsFollowTheRegressionCheck (`finalize_test.go:261`), and `TestFinalize_UnusableMessageInput_ErrorBeforeMergeOrCommit` row rulings_unreadable (`finalize_test.go:349`). PR-Review shares `completeSummary`.
- **The `lym loom arbiter` verb records the resume's rulings, files the deferred note first and then each follow-up note, and hands back when the record write fails:** no test.
- **`arbiterRulingRecorder` takes the decision lock and commits `record.rel`:** no test. Its write half, `writeRulings`, is covered through `TestDecisionRuleVerb`.

**Findings**

1. MEDIUM · design · `internal/loomcli/arbiter.go:49-62` (`arbiterVerb`)
   - No test drives the new ruling path of the `lym loom arbiter` verb: `SettleRulings` recording rulings, the deferred note going first and then each follow-up note, and the hand-back when the record write fails.
   - A break here drops a run's rulings from its record, or files follow-up notes wrongly, and nothing would catch it.
   - Evidence: `internal/loomcli/arbiter_test.go:54-89`. The test's only verdict carries no `rulings`, and its `Deps` sets no `RecordRulings`.
   - Fix: add a row to the existing `arbiterVerb` table test whose verdict carries a ruling with a `follow_up`. It should assert the recorded ruling and that the filed notes are the deferred note, then the follow-up note.

2. LOW · consistency · `internal/loomcli/ruling_test.go:503-505`
   - The test asserts the exact wording of the landing's rendered Rulings section, including the static sentence "The calls made on the run once its scope closed:".
   - That text is read only by a human, in the landing commit and the pull request. It is a new assertion on static prose, which the rubric's test-economy bullet forbids.
   - Evidence: `ruling.go:435` renders the sentence; `ruling_test.go:504` pins it.
   - Fix: assert that the section holds the ruling's line, not the whole rendered text.

3. NIT · consistency · `internal/loomcli/ruling_test.go:510-516`
   - The NoRulingRendersNoSection subtest stands outside the table of `TestDecisionRuleVerb`.
   - It could be one more row of that table, a refused call whose record holds no ruling, which already checks `rulingsSection`. Or it could be dropped, since `TestFinalize_MergeOptionsCarriesComposedMessage`'s rows with an empty `rulings` already cover a landing with no section.
   - Fix: fold it into the table of `TestDecisionRuleVerb`.

I created no throwaway repositories.

Tool calls:
1. A grep of the Citations, loomshed, landingshed, loomcli and drift tests for ruling coverage, since the manifest names no tests beyond the diff's own.
2. `internal/loomcli/arbiter_test.go` lines 40-130, the existing test of `arbiterVerb`, which the manifest did not read.
