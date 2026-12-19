# Card 10 — boardcli-intake-rules

**Create:**
- `plan:internal/boardcli#splitStrandListing` -> `func splitStrandListing(open []hubissues.IssueRead, listed func(number int) bool, recorded map[int][]string, seenUntrusted map[int]bool) (reads []hubissues.IssueRead, waiting []int, verdicts map[int]bool)`
- `plan:internal/boardcli#importStep` -> `type importStep int`
- `plan:internal/boardcli#importNextStep` -> `func importNextStep(recorded int, tented bool) importStep`
- `plan:internal/boardcli#closeRefusal` -> `func closeRefusal(number int, issue hubissues.Issue) string`
- `plan:internal/boardcli#TestIntakeRules` -> `func TestIntakeRules(t *testing.T)`

**Edit:**
- `internal/boardcli#strandListing`
- `internal/boardcli#intakeImport`
- `internal/boardcli#intakeClose`

**Uses:**
- `internal/boardcli/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** Move intake's filtering, import and close decisions of `internal/boardcli/intake.go` into pure functions, per D1 to D3.

- `splitStrandListing` is `strandListing`'s loop over the open issues: an issue the listing does not hold is skipped; a listed one gets its untrusted verdict;
  one `recorded` holds is skipped after its verdict; one read or earlier seen untrusted is returned in `waiting` by number; the rest are returned in `reads`.
  `waiting` is an empty slice, never nil, as today.
  `strandListing` reads the record and the open issues, calls it with `record.Listed` and `record.Untrusted()`, and records the verdicts before it returns, so the reads and their order are unchanged (D2).
- `importNextStep` is `intakeImport`'s decision after the board's `ImportIssue` returns: with entries the board already recorded (`recorded`, the length of `result.Recorded`, above zero) the import ends with the `recorded` answer and touches no GitHub;
  else a tented caller ends with the refusal that says the board is written and carries the close payload;
  else the issue is commented on and closed.
  `importStep` names those three steps.
  `intakeImport` builds the short result and the close payload as today and dispatches on the step, so its outputs, exit codes and words are unchanged; a failed `CommentAndClose` still returns its error with the short result.
- `closeRefusal` is `intakeClose`'s judgement of the issue it read: a pull request refuses with `#%d is a pull request, and only an issue can be closed here: pick an issue number`,
  an issue whose state is not `open` with `issue #%d is already closed (state %q, reason %q): nothing to close`, and an open issue returns the empty string.
  `intakeClose` calls it after `issueToClose`, with the same words.

`TestIntakeRules` is a tier0 table test in the new internal test file `internal/boardcli/intakerules_test.go` with three sub-tables and literal values, asserting each refusal's whole text.
Listing rows: unlisted, listed and recorded, listed and untrusted now, listed and seen untrusted before, listed and trusted, and a mix that keeps the input order.
Import rows: entries recorded, recorded and tented (recorded wins), tented with none recorded, neither.
Close rows: a pull request, a closed issue with its reason, an open issue.
It adds about 0.1 seconds to one tier0 run.

**ImpactSummary:** Three unexported intake functions call the new pure rules; `intakeCommand`'s verbs keep their outputs, exit codes and refusal words.
