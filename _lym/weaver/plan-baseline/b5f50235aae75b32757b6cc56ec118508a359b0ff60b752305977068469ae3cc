# Card 11 — boardcli-intake-flow

**Create:**
- `plan:internal/boardcli#TestIntakeFlow` -> `func TestIntakeFlow(t *testing.T)`

**Delete:**
- `internal/boardcli#TestIntakeList_ExcludesPullRequestsRecordedAndClosedAcrossPages`
- `internal/boardcli#TestIntakeImport_NewNoteCommentsAndCloses`
- `internal/boardcli#TestIntakeImport_FlagsEvidenceGaps`
- `internal/boardcli#TestIntakeImport_FoldIntoEntry`
- `internal/boardcli#TestIntakeImport_RecordedIssueIsNoOp`
- `internal/boardcli#TestIntakeImport_RefusedBeforeAnyWrite`
- `internal/boardcli#TestIntakeOutsiderIssue_StaysOffTheBoardUntilVetted`
- `internal/boardcli#TestIntakeStart_FloodOfWaitingIssuesStartsNoAgent`
- `internal/boardcli#TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload`
- `internal/boardcli#TestIntakeClose`
- `internal/boardcli#TestIntakeClose_RecordedOpenIssue`
- `internal/boardcli#TestIntakeList_FromTheStrandShowsOnlyItsListingOnceVerdictsAreRecorded`
- `internal/boardcli#TestIntakeImport_FromTheStrand`

**Edit:**
- `pattern/PATTERN-tent-exits.md`

**Uses:**
- `internal/boardcli#fakeInbox`
- `internal/boardcli#newFakeInbox`
- `internal/boardcli#newIntakeBoard`
- `internal/boardcli#newIntakeStrand`
- `internal/boardcli#newStrandBoard`
- `internal/boardcli#verdicts`
- `internal/boardcli#issueNumbers`
- `internal/boardcli#newTestShuttle`

**After:**
- `1-boardengine-hold-judgement`
- `10-boardcli-intake-rules`

**Intent:** D5's one table-driven intake verb flow, tier0, in package `boardcli` in `internal/boardcli/intake_test.go`, over the standing `fakeInbox` GitHub fake and the temp-dir board of `newIntakeBoard`, as the deleted tests use them; no new stand-in.
`TestIntakeFlow`'s rows each run one `intake list`, `import` or `close` as the operator or as the intake strand (`newIntakeStrand`), and assert the output envelope, the exit code, the GitHub mutations `fakeInbox` recorded and whether `board.json` changed, with literal values.

Its rows hold every behaviour of the deleted tests that `TestIntakeRules` does not:
list compact and full, empty, list, comment-list and board-load failures, and an unresolved repository for each verb;
import of a new note that comments and closes, the evidence-gap flags, a fold into an entry, a recorded issue as a no-op, and one refusal per family before any write (a type label, a taken slug, an unknown key, a pull request, a failed comment fetch, a run-held entry);
an outsider's issue that stays off the board until vetted, and a flood of waiting issues that starts no agent;
an import whose close fails, and an import inside a tent, each reporting the short result and the close payload with `board.json` written;
close not-planned by default, completed, a missing or empty reason, an unknown key, inside a tent with no GitHub read or write, and a recorded open issue that still closes;
and the strand's listing with a writable and an unwritable record, an import after an outsider's comment that leaves the issue waiting, and one outside the listing.
The rows a PATTERN background names as holders, `TentedCloseTouchesNoGitHub` and `UnclosedImportReportsShortResultAndClosePayload`, keep rows of their own, since they guard the tent's GitHub-write bound.
It replaces thirteen tier0 tests and adds no time to one tier0 run.

D9: `pattern/PATTERN-tent-exits.md:72` names `TestIntakeClose` and `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload` in `internal/boardcli/intake_test.go` as holders.
Repoint that line, in this card: in place of the two test names, write the rows `TentedCloseTouchesNoGitHub` and `UnclosedImportReportsShortResultAndClosePayload` of `TestIntakeFlow`, keeping the file path.

Deleted: the thirteen tests above, each with its rule held by a row of `TestIntakeFlow` or of `TestIntakeRules`; helpers only they used go with them,
and `fakeInbox` and the helpers this card uses stay, `newStrandBoard`, `verdicts`, `issueNumbers` and `newTestShuttle` among them.
Record each deleted test, subtest and table row under the intake family in `.scratch/test-cut-figures.md`'s rule map, and write those rule-map lines into this card's commit message body.

**ImpactSummary:** Test-only, plus one PATTERN background line repointed: one tier0 flow replaces thirteen intake tests in two files; no production code changes.
