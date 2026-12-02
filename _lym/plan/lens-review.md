# Lens review

Every lens returned a report; duplicates across lenses are merged onto one line naming each lens.

- coverage #1, guard-reach #1, forced-edits #1 — BLOCKING — fixed as proposed: card 1 makes `commitRunStatus` stage `shedrun.KeptDirRel()` when the kept directory holds a file and updates the `CommitStatus` closure comment in `landingDeps`, so the records commit `LandLocally` holds back carries the index row; card 7's tier1 rows reach it.
- guard-reach #2 — BLOCKING — fixed as proposed: card 7's `keepTaskTip` exceptions apply only once the landing record holds a kept tip, since Parent-Align writes the same merge record; a tier0 row pins a first merge-in at Parent-Align's `MergeCommit` keeping the tip.
- row-validity #1, guard-reach #4 — BLOCKING — fixed as proposed: card 9's rule 2 checks the cwd before emptiness.
- row-validity #2, guard-reach #3 — MEDIUM — fixed as proposed: card 7's added-entry row now runs merge-in, gate halt, hand squash, then a resume through `landHeld`.
- row-validity #3, coverage #3 — MEDIUM — fixed as proposed: card 3's killed-write row blocks the report copy path and asserts the record copy does not name that ask done.
- row-validity #4, guard-reach #5 — MEDIUM — fixed differently: the proposed setup is impossible, so the part-way failure moves to a new tier0 `TestExtractLanded` over a `TreeReader` fake failing on the second file (card 9).
- row-validity #5, coverage #4 — MEDIUM — fixed as proposed: card 4's new subtest runs an escalating run that gives its turn back, a run after the record is removed and a third, asserting copies 1, 2 and 3 stand.
- coverage #2 — MEDIUM — fixed differently: no teardown test is added, since a kept file reaches the archive tag through the next transition's status commit, not through teardown; the overview's Shared Decisions now state that mechanism, pinned by `TestStatusCommitPathspec`'s kept row (card 1) and card 7's tier1 records-commit rows.
- coverage #5 — MEDIUM — fixed as proposed: card 7 adds tier0 rows for a fixer commit moving the kept tip, the ancestor exception and the up-to-date `TaskHead` exception.
- coverage #6 — MEDIUM — fixed as proposed: card 7 adds a tier1 batch row whose leader lands through `landPrefix` and whose member lands through `landHeld`.
- coverage #7 — MEDIUM — fixed as proposed: card 7 adds a tier0 row for a held landing recording its queue entry's own commit.
- coverage #8 — MEDIUM — fixed as proposed: card 7 adds `driftVerdictWord` with a tier0 `TestDriftVerdictWord` table, and its plain-landing tier1 row asserts handle, title and recipe.
- way-forward #1 — MEDIUM — fixed as proposed: card 9 lists a tag whose index row does not decode with that reason and keeps listing; `TestListLanded` gains the row.
- way-forward #2 — MEDIUM — fixed as proposed: card 7's `indexRowBase` logs a failed board or drift read and leaves those fields empty.
- way-forward #3 — LOW — fixed as proposed: card 7 and the overview say a failed settle or row write is a failed stop whose error names `lym loom resume`.
- way-forward #4 — LOW — fixed as proposed: card 3's failed copy error names the blocked path and the way forward.
- way-forward #5 — LOW — fixed as proposed: card 3's seed refuses an undecodable copy naming its path, with the way forward to restore it from git or remove it.
- way-forward #6 — LOW — fixed differently: the sibling is removed on every failure, as D6 says ("A failure removes the sibling"), so a failed rename's error says dir is absent and names the way forward, running the extract again, rather than keeping the sibling.
- way-forward #7 — LOW — fixed as proposed: card 9's leftover-sibling refusal names the sibling's path.
- way-forward #8 — LOW — fixed as proposed: card 9 refuses a dir whose parent does not exist, naming the way forward.
- coverage #9 — LOW — fixed as proposed: `TestLandedVerb`'s refusal row adds a directory holding the cwd and `--extract` without `--slug`.
- coverage #10 — LOW — disputed, premise false: the rubric's Test economy says "A card that plans no test for a single case, branch, refusal or key is no finding", and a failed rename after the removal neither broke before nor guards a record or run state.
- coverage #11 — LOW — disputed, premise false: the same Test economy rule covers an empty `Kept` and an unrewritten identical report copy, single branches that guard no record.
- coverage #12 — LOW — disputed, premise false: the same Test economy rule covers card 4's absent report, empty `KeptDir` and logged copy failure, none of which changes a verdict.
- coverage #13 — LOW — disputed, premise false: `settleLanding` copies `LandingSearch.None` into `NoLanding` whatever its value, so card 7's `LandingNoNetChange` row reaches the same branch a `LandingNotFound` row would; card 6's `TestFindLanding` pins both values.
- coverage #14 — LOW — fixed as proposed: card 1's `TestPathsOutsideRunRecords` row adds a `.tmp-` path under the kept directory beside `asks.json`.
- guard-reach #6 — LOW — fixed differently: rather than only noting the stale copy, card 4's `fixerSession` keeps the report's modification time and size at its last copy and skips an unchanged report, so a dirty turn that wrote no report adds no copy while a same-bytes rewrite still does.
- row-validity #6 — LOW — fixed as proposed: card 4's new case is a subtest beside the `TestFixerRun_Outcomes` table.
- row-validity #7 — LOW — fixed as proposed: card 3's helper test calls `tiergate.Require(t, 0)` and its estimate rises to about 1 s.
- row-validity #8 — LOW — fixed as proposed: card 9's segments row keeps only the kept copies; card 3 cites `TestParseParentReviewRound` and `TestParentReviewRoundNumber` for D3's archived-round criterion, since no card changes that decoding.
- row-validity #9 — LOW — fixed as proposed: the cancelled-run and beam rows leave the tier1 test; card 7's tier0 test gains a fake-`BeamRecord` row and a halt-before-`pushParent` row.
- row-validity #10 — LOW — disputed, premise false: `TestUsageRecords` (`internal/shedrun/usage_test.go:35`) pins the usage records' writers and parser, not the landing record or index row, so `TestLandingRecords` covers a behavior no existing test reaches.
- forced-edits #2 — LOW — fixed as proposed: card 3 edits `internal/burlerengine/doc.go`'s "Parent-review asks" section.
- forced-edits #3 — LOW — fixed as proposed: card 9 edits `internal/reportengine/doc.go`'s verb list and names `Command`'s doc comment list.
- forced-edits #4 — LOW — fixed as proposed: card 8 declares `TreeEntryKind` and its four constants as `plan:` handles, and card 2 declares its two file-name constants.
