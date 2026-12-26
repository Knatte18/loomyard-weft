```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the board entry (lens code-scope).

**Decisions** (the record has no `Added after Discussion` entries)

| # | Goal point | Built by |
|---|---|---|
| G1 | Read from GitHub the time of the last edit of the issue's text and of each comment | C1 |
| G2 | Refuse the import when any is later than the operator's reading, as a new comment is refused now | C2, C3, C4; in part only, see finding 1 |
| G3 | Name what was edited | C2 |
| G4 | Know when the reading happened, with nothing new asked of the operator | C3; no new payload key |
| G5 | Remove the "Edits after vetting" item in `docs/security.md`, or rewrite it to what is left | C5 |

**Changes**

| # | Change | Traces to |
|---|---|---|
| C1a | `issueedits.go`: `Edit`, `IssueEdits`, the GraphQL query for body, title and comments; `hubissues/doc.go` | G1 (the title is text of the issue) |
| C1b | The same query's `COMMENT_DELETED_EVENT` part, giving "a comment now deleted" | None directly, see finding 2 |
| C2 | `ImportRequest.EditedSinceReading`, `ErrVettingOutdated`, `vettingChanges`, `vettingOutdated`, `editsSinceReading` | G2, G3 |
| C3 | `ReadAt`, `answeredAt`, `listOpenIssues`, `getIssue`; `waitingrecord.go`; `IntakeWaitingPath`, `IntakeWaitingName`; `nameWaiting` in `intakeStart`, `recordVerdicts` and the unvetted import | G4, and through it G2 |
| C4 | `RestartReading` after a refusal | Forced by C3: without it, an issue edited after its naming could never be imported |
| C5 | `docs/security.md`: the Open risks item, and the "Text from strangers" bullet | G5; the bullet is forced by C2 |
| C6 | `import` resolves the prime's geometry for every session; its help text | Forced by C3 |
| C7 | `board-intake-spec.md`, `docs/overview.md`, and `doc.go` of `boardcli`, `boardengine` and `intakeagent` | Forced by C2 to C4 |
| C8 | Way forward of a count mismatch now says "reads the issue again" where it said "the new comments" | Forced by C4: the restart makes the whole text count from the refusal |
| C9 | Tests, `internal/testkit/issuerec`, its line in `docs/overview.md`, the live comparison in `TestRepo_ReadsRealGitHub` | Forced by C1 and C2, and by `PATTERN-test-stand-ins` |

**Findings**

1. **MEDIUM, scope.** `internal/boardcli/intake.go:557-561` (`intakeImport`).
   G2 is built only in part: an edit refusal does not hold the way a new comment's refusal does.
   - A wrong comment count refuses the same payload every time, until someone gives another number.
   - An edit refusal calls `RestartReading`, so the identical payload passes on the next call with no new reading by the operator.
   - Only a rule for the orch stands in between: "Never retry on your own: … a retry would pass unread text as vetted".
   - The Open risks item does not name this retry as what is left. It speaks only of an operator who read before the naming or the refusal.
   - Evidence: `internal/boardcli/intake.go:557-561`; `internal/boardengine/intake.go:152`; `contracts/specs/board-intake-spec.md:35`; `docs/security.md`, "Edits after vetting"; the test row `EditReadAgainAfterTheRefusalImports` in `internal/boardcli/intake_test.go`, which runs the same payload twice and expects the import.

2. **NIT, scope.** `internal/hubissues/issueedits.go`, `issueEditsQuery` and the `Deletions` loop of `IssueEdits`.
   - The entry asks for the last edit of the text and of each comment, not for deletions.
   - The addition also refuses a vetting whose count is right and whose remaining texts are unedited, when a comment was deleted between the naming and the reading.
   - It serves the entry's purpose, since a comment deleted and replaced keeps the count. I would keep it.
   - Evidence: `internal/hubissues/issueedits.go`, the `deletions:` line of the query and the `page.Deletions.Nodes` loop.

No other change lacks a trace, and every goal point has at least one change that builds it. The one commit of the range carries no `Pattern-Departure:` trailer, and I found no change that needs one.

Tool calls: none. Throwaway repositories: none.
