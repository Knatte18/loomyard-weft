---
round: 1
focus:
  - "Refusal restarting the reading time (internal/boardcli/intake.go intakeImport, internal/boardengine/intake.go vettingChanges): every ErrVettingOutdated, a count mismatch or mistyped vetted_comments included, calls RestartReading. Settle whether a second import without a new reading by the operator can then pass unread text, and whether the answer key's requirement to refuse edits later than the operator's reading holds on that path."
  - "Where the reading time comes from (NameWaiting callers: intakeStart, recordVerdicts, intakeImport): settle whether every path by which the operator or the orch learns that an issue waits records a time, whether any path records it without the operator being told, and what an entry kept from an earlier naming, vetting or refusal does later. Check the claims in docs/security.md Open risks, internal/boardcli/doc.go and contracts/specs/board-intake-spec.md against that."
  - "Cases that skip the edit check (intakeImport switch): the intake-strand, unvetted, trusted-read and pull-request branches. Settle whether vetted_comments can reach boardengine.ImportIssue with EditedSinceReading unfilled for a text the operator did not read, and that the refusal for a missing vetting still names waiting correctly."
  - "Coverage of IssueEdits (internal/hubissues/issueedits.go): title, body, edited comments, deleted and replaced comments, comment paging, GraphQL errors and partial data. Settle whether any change to a text the import writes goes unseen, and whether each failure refuses rather than passes."
  - "Clock and ordering: ReadAt is taken from the Date header of one request, while comments and edits are read by later requests, and may be zero. Settle whether an edit can fall between these and be missed or be passed by the recorded or restarted time."
  - "Tests (intake_test.go, hubissues_test.go, hubissues_realgithub_test.go, rig_test.go, testkit/issuerec): settle whether they exercise the refusal, the retry after a refusal, the missing record and the failed edit read through the changed path, and whether the recordings and their README claims match what the code sends."
---

Seeded from the single commit a238222db and the answer key's Idea section.
The first two entries bear most on whether the risk the operator refused is closed or only narrowed.
