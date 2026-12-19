# Card 16 — planparser-rewrites-table

**Create:**
- `plan:internal/planparser_test#TestPlanRewrites` -> `func TestPlanRewrites(t *testing.T)`

**Delete:**
- `internal/planparser/amendment_test.go`
- `internal/planparser/approve_test.go`
- `internal/planparser/rewrite_test.go`
- `internal/planparser_test#TestRenumber`
- `internal/planparser_test#TestRenumber_RewritesCardIDs`
- `internal/planparser_test#TestRenumber_CardIDRewriteFailureReversed`
- `internal/planparser_test#TestRenumber_Refusals`
- `internal/planparser_test#TestRenumber_IOFailureReversed`
- `internal/planparser_test#TestRestoreRenumber`
- `internal/planparser_test#newRenumberFixture`
- `internal/planparser_test#newRenumberFixtureWithBeta`
- `internal/planparser_test#newCardIDFixture`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/planparser_test#goodPlanVariant`
- `internal/planparser_test#writePlanFiles`
- `internal/planparser_test#minimalOverview`

**After:**
- `14-planparser-rig`

**Intent:** Fold the renumber, rewrite, approve and amendment tests into one table with their refusals, `TestPlanRewrites` (D4), in `renumber_test.go`, which keeps its `faultyIO` and tree-snapshot helpers.

Each row names the verb it calls, `InsertCard`, `RemoveCard`, `RestoreRenumber`, `RewriteRefs`, `SetApproved` or `AppendAmendment` as `planparser` exports them, the plan it starts from, and either the plan tree it leaves or the error it refuses with, matched with `errors.Is` on the exported sentinel and on the way-forward text Go names.
The plans come from `goodPlanVariant` over the golden plan, or `writePlanFiles` with `minimalOverview` for a plan the golden one cannot give, such as one whose card numbering starts at 5; the three renumber fixtures go.
Rows kept, each a case that guards a record or broke before:
- insert in the middle, past the last card and on a plan starting at 5; remove in the middle and the last card; the card-id and bare-reference rewrites with and without frozen files;
- the reversal of a failed card-id write, and the `faultyIO` steps of insert and remove whose failure must leave the tree as it was, plus a failure inside the reversal;
- `RestoreRenumber` of an interrupted insert and remove, and its refusals: no journal, an undecodable journal, a journal naming a path outside the plan directory, a journal read failure;
- the renumber refusals: a journal present or unreadable, a missing overview, an inconsistent plan, and the input refusals as one row per kind (position, slug, intent, the only card);
- `RewriteRefs` substituting targets, uses and rename pairs, two cards spelling one string differently, nothing to substitute leaving the file untouched, and a missing plan directory;
- `SetApproved` flipping the flag; `AppendAmendment` creating the file then appending, and an unreadable amendments file.
A row of a `faultyIO` step asserts the tree equals its snapshot, as today.

The three emptied files are deleted whole. Their tests and where each goes:
- `amendment_test.go`: `TestAppendAmendment_AppendsEntries` and `TestAppendAmendment_UnreadableAmendmentsFileIsWrappedError` become rows.
- `approve_test.go`: `TestSetApproved` becomes rows.
- `rewrite_test.go`: the four `TestRewriteRefs_*` tests become rows; its `//testtiming:keep` reason at line 84 moves onto the table.
The renumber tests deleted from `renumber_test.go` become the rows listed above, and their journal-name cases one row per refusal class.
No text outside `internal/planparser` names these files or tests.

Each deleted test gets its ledger line in the `planparser` section.
Estimate: 0 seconds added to one `tier0` run, since the rows run the calls of the tests they replace on fewer fixture copies.

**ImpactSummary:** Twelve planparser tests and three test files fold into one table in the external test package; the exported verbs and every other package are untouched.
