```yaml
lens: forced-edits
outcome: reported
```

Task: forced-edits lens review of the 14-card plan.

1. **BLOCKING — Card 10 (`costDays.addRun`, the undated finding).**
   - Summary: a session record with neither stamp adds a finding to `CostReport.Findings`, and this breaks `TestComputeCost`. No card lists that test.
   - Evidence, test: `tapestryRun` (internal/reportengine/cost_test.go) writes its session with `sessionText(usd, time.Time{}, time.Time{})`, so it has no `started` and no `ended`. `TestComputeCost` compares the tags of `got.Findings` exactly with `wantFindings`, which is nil for `SizedRunsGiveTheFixedAndPer100LineFit`, `SizedRunsOfOneSizeGiveMeansAndNoFit` and `ATapestryRunWithAStoredRecordCountsUnderArras`. All three rows would fail.
   - Evidence, output: the card says `lym report cost`'s output stays and that `RenderCostMarkdown` does not change. But internal/reportcli/cost.go prints `"findings": report.Findings`, and internal/reportengine/costmarkdown.go:30 prints `len(report.Findings)`. Both outputs change for any run with an undated session.
   - Possible fix: carry the undated count in a field of its own, not in `Findings`.

2. **MEDIUM — Card 10 (`TestComputeCostByDayAndModel`, the helpers under `Uses`).**
   - Summary: the listed helpers cannot produce the planned rows, and the card lists no edit of them and no new helper.
   - Evidence, dates: `roleSessionText` writes no `started` or `ended`, so each session it makes is undated and falls on no day.
   - Evidence, ids: `roleSessionText` and `sessionText` both write the fixed `"session_id":"s"`. Under the card's rule that a session id already counted is skipped, every session after the first is dropped.
   - The rows for two days, two models and a repeated id on a live branch need session texts with their own id and stamps. The card should edit `internal/reportengine#roleSessionText` or declare a new helper.

3. **LOW — Card 11 (`TestComputeCostPerRun`, `Uses` `tapestryRun`).**
   - Summary: the same gap. `tapestryRun` gives one undated session in row `r` with no token counts, so it cannot supply "sessions in two rows", the order by first start, or the token sums. The card names no helper that does.
   - Evidence: `internal/reportengine#tapestryRun` and `internal/reportengine#sessionText`.

4. **LOW — Card 6 (`BoardRevision` and the board server go).**
   - Summary: the Intent rewrites the header comment of `view.go`, but no target covers that comment. The card's only ref in the file is the deleted member `internal/boardengine#BoardRevision`.
   - Evidence: internal/boardengine/view.go:1 ("and the viewer server") and view.go:4 ("EntryRevision and BoardRevision are the revisions…"). Since a file ref beside a member of it is refused, the edit could move to a card that names no member of `view.go`.

5. **LOW — Card 8 (renames in `internal/boardcli`).**
   - Summary: the card renames a production file of a package that has a `doc.go`, and neither this card nor a later one names that `doc.go`.
   - Evidence: `internal/boardcli/serveopen.go` under `**Rename:**`. `doc-go-unlisted` in loom-plan-checks-spec.md counts `Rename` refs. `internal/boardcli/doc.go` under `**Uses:**` covers it.

Calls made:
- `lym quarry resolve` over the cards' glyphs: to check that each listed glyph exists. My filter failed to parse the output and showed only the first answer, so the rest are unconfirmed.
- grep for `BoardRevision`, `BoardServeDirName`, `atCell` and the packages' names across Go, docs, PATTERN and contracts: the pre-read did not cover every mention.
- grep for the ratchet entries, callers of `WriteLauncher`, `listHubs` and `readHub`, and "board server" or "viewer" wording: to find callers and comments no card lists.
- grep for `RecordReaders`, `ComputeCost` callers, guard-table entries and layout tests: to find registrations and assertions outside the cards.
- Read PATTERN-cli-cobra.md's package bullets and grepped the sandbox suite, plugins and the moved seam names: to find text that names the changed verbs or functions.
- grep for uses of `Findings` in the cost markdown and report tests, and for the import allowlists: to confirm finding 1 and look for an allowlist that the new imports would break.
