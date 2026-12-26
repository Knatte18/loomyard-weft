```yaml
lens: code-correctness
outcome: reported
```

Task: run the changed code case by case for correctness (lens `code-correctness`).

**List: function or branch, case run, result**

`internal/hubissues`
- `listOpenIssues`: two pages, dated by page one, so an edit between the pages counts as later. Correct. A list error returns a zero time with the error. Correct.
- `getIssue`: an error is classified and the time is zero. Correct.
- `answeredAt`: no `Date` header gives the zero time, so every edit is refused. Safe.
- `ReadIssue`: a comment edited between the issue read and the comment read has a time at or after `ReadAt`, so it is refused. Correct.
- `ReadOpenIssues`: no open issues gives an empty result. Correct.
- `IssueEdits`:
  - Unedited issue returns nil. Correct.
  - Two comment pages: title and body come from the first page, deletions from the last, and the cursor pointer is fresh for each page. Correct by reading.
- `issueEditsPage`: each of these returns an error, so none passes:
  - HTTP failure
  - GraphQL `errors` with partial data, or with an empty message
  - `repository: null` or `issue: null`
  - empty body

`internal/intakeagent`
- `NameWaiting`: no record creates one, and a second naming keeps the first time. Correct as a function; finding 2 is about its caller.
- `RestartReading`: works for an absent or present entry.
- `ReadableSince`: a missing file or directory gives the zero time. Correct.
- `updateWaiting`: a malformed file returns an error every time. Finding 4.

`internal/boardengine`
- `vettingChanges`:
  - Equal count and no edits returns nil. Correct.
  - More comments, fewer comments, and a count change plus edits are all named. Correct.
- `importIssue`:
  - Pull request, recorded, closed and unvetted issues are answered before the vetting check. Correct.
  - A trusted issue with a wrong count is refused. Correct.

`internal/boardcli`
- `nameWaiting`: an empty list writes nothing. Correct.
- `recordVerdicts`: if the second write fails, the verdict stands and no time is recorded. The next vetted import then refuses every edit. Safe alone, but it feeds finding 2.
- `strandListing`: no open issues gives a zero time and no untrusted verdicts, so nothing is written. Correct.
- `intakeStart`: a flood or only left-out issues are all recorded. Finding 2 for issues named earlier without a record.
- `intakeImport`:
  - Strand branch: correct.
  - Unvetted, untrusted branch: correct.
  - Vetted pull request: no edit read, then refused as a pull request. Correct.
  - Vetted issue already recorded: finding 3.
  - Refused, then the same payload again: finding 1.
  - Session that may not vet: refused, and the time does not move. Correct.
  - Import failing for another reason, such as a taken slug: the time does not move. Correct.
  - Restart write fails: the refusal stands, and the next import refuses again. Correct.
- `editsSinceReading`: an edit in the same second as the time is refused, one second earlier passes, and a failed read refuses. Correct.
- `issueToClose`: an untrusted issue is recorded and refused. Correct.

**Findings**

1. **MEDIUM, design, `internal/boardcli/intake.go:557`: an edit refusal clears itself, so the same payload sent again imports the unread text.**
   - Case: named at 10:00, read at 10:05, body edited at 10:10, import at 10:15 with `vetted_comments: 0`. It is refused, and `RestartReading` sets the time to 10:15.
   - The identical import at 10:16 compares 10:10 with 10:15, finds nothing and writes the edited text as vetted.
   - The goal asks for a refusal "as a new comment is refused now". That refusal holds until the payload carries another count; this one holds once. Only the prose at `contracts/specs/board-intake-spec.md:35` stops a retry.
   - The refusal does name every edit it clears, so the orch has been told.
   - Evidence: `intake.go:557-561`, `intake.go:610`, and the row `EditReadAgainAfterTheRefusalImports`, which runs the same import twice and expects success.
   - Fix direction: let the retry carry something from the refusal that the orch passes on, such as the refusal's time, so a blind repeat still fails and the operator types nothing more.

2. **MEDIUM, design, `internal/boardcli/intakestart.go:222`: an issue the operator was told of earlier, but with no recorded time, is recorded as first named now.**
   - Case: an older build named #19, and the module's memory holds it in `Waiting`. The operator read it on Monday and the body was edited on Tuesday. This build's first timed `intake start` runs on Wednesday with `named_waiting: [19]`.
   - `untrustedOpen` includes left-out issues, so `NameWaiting` records Wednesday. The orch gets no new line, because the issue is left out. The vetted import then passes Tuesday's edit unread.
   - The same follows a lost `intake-waiting.json` while the module's memory stands, or a failed `NameWaiting` in `recordVerdicts`.
   - Without that start, the missing time would have refused the edit. So "with no time recorded every edit is refused once" (`internal/boardcli/doc.go`) holds only until the next timed start.
   - Evidence: `intakestart.go:207-214` and `222`, `internal/autonomyengine/intake.go:85-88`, `internal/intakeagent/waitingrecord.go:19-27`.
   - Fix direction: do not record a time for an untrusted issue in `leave.NamedWaiting` that has none; leave it absent so its edits are refused once.

3. **LOW, design, `internal/boardcli/intake.go:547`: a vetted import of an already recorded issue now fails when the edit read fails.**
   - Case: #19 is recorded, and the import with `vetted_comments` is run again while GraphQL answers an error. `editsSinceReading` fails and the verb exits 1.
   - The verb's help promises a no-op that prints the recording entries. The board would have answered that without the edits.
   - Evidence: `intake.go:547-552`, `internal/boardengine/intake.go:180`.

4. **LOW, design, `internal/boardcli/intakestart.go:134` and `internal/boardcli/intake.go:601`: a malformed waiting record blocks intake, and the way forward cannot work.**
   - Case: `intake-waiting.json` holds `{`. `UpdateJSON` leaves an undecodable file as it is, so every `intake start` with an untrusted issue and every vetted import fails with "way forward: retry", and each retry fails the same way.
   - The file is a cache whose absence is safe, so the text should say to delete it, by its path.
   - Writes are atomic, so this needs outside damage.
   - Evidence: `internal/state/state.go` (`UpdateJSON`, `readJSONUnlocked`).

Tool calls: none. Throwaway repositories: none.
