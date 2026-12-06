```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

- **A record bullet's indented paragraph after a blank line is read as part of the bullet.** This broke before. Pinned by `TestSectionBullets` rows `IndentedParagraphAfterBlankLinesContinues` and `UnindentedLineAfterABlankLineEndsBullet` (partsplice_test.go:99-103).
- **The spliced record writes that paragraph back with its blank line.** A break would drop record text. Pinned by `TestSplicePart/SplicedRecord`: `OpenRisks` carries the later paragraph (partsplice_test.go:182), and the test reparses the spliced record with `SectionBullets` and compares it exactly.
- **A cut criterion is refused, not passed.** Pinned by the `TestCheck` row `CriterionCutShort` (check_test.go diff +256). Risk-cut has no row of its own, but it runs the same table entry, so this is no finding.
- **Raddle-File skips `depends-landed` and `depends-missing`.** Pinned by the `TestCheck` row `EdgeChecksSkippedWhileFiling`.
- **A merge that would lose a decision id is refused, and the refused merge leaves the board unchanged.** Pinned by `TestMergeKeepsFiledDecisionIDs` (raddlefile_test.go diff +52-133). Its rows cover:
  - a kept record that lacks the id;
  - a sibling that holds the id;
  - a kept record stored with the id;
  - an entry no Sketch filed.

  It also checks that the entry survives a refused merge. One branch has no row (finding 1).
- **The board context fills `Paths` from a stored proposal, a draft included.** Pinned by `TestRaddleBoardContext`'s `old-part` paths assertion. The run-in-flight branch (`RunHolds` → `readPeerLine`) has no test, but a break there only misses a check and loses no data, so this is no finding.
- **`depends-missing`, `depends-landed`, `cost-line-sum` and `darn-over-size` refuse what they should.** These are refusals, not critical behaviours. They are rows of the broad `TestCheck` table, and `DarnPartPastTheSizeCut` also exercises the thousands-comma parse, so each case is a row rather than a narrow test of its own. No narrow test should move into a broad one.
- **Fixture updates** (fixture_test.go, loomshed/raddlecheck_test.go, loomcli/raddleverbs_test.go) are edits the new `cost-line-sum` check forces. No assertion was loosened, none asserts stencil prose, and none is tautological.

**Findings**

1. MEDIUM, class `design`, `internal/boardengine/raddlefile_test.go` (`TestMergeKeepsFiledDecisionIDs`). No row covers a merge that removes both the part and the sibling that also holds its decision id. Example: remove `plan-b` and `plan-c`, each holding D2, into `plan-a`; this must be refused.
   - The rule that a sibling the merge also removes does not count is the core of the data-loss guard (`internal/boardengine/raddlestore.go` diff lines 184-186: `if holder != kept &amp;&amp; slices.Contains(removeSlugs, holder) { continue }`).
   - If that rule breaks, the merge passes and the decision record is lost, and every existing row still passes.
   - Fix: add one row to the existing table: parts `plan-a` D1, `plan-b` D2, `plan-c` D2; `removeSlugs` `plan-b` and `plan-c`; `wantLost` D2.

Tool calls:
- Read `TestSplicePart` in `partsplice_test.go`, to confirm it pins the blank-line round trip. The manifest held only the diff hunk, not the test's assertions.

No throwaway repository was created.
