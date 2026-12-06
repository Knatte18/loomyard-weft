---
round: 1
focus:
  - "internal/discussionparser/rulings.go, identity.go, citations.go: does the Rulings section round-trip (write, read back, strip from IdentityText, skip in the citation scan) when the record has no section, an empty one, or several blocks, and is a re-written ruling idempotent?"
  - "internal/loomcli/ruling.go and internal/shedarbiter/rulings.go: after a ruling is written and committed, can a failed commit or a repeated resume leave the record changed but unrecorded, or the same ruling written twice?"
  - "Follow-up filing in internal/sheddriver/arbiternote.go, internal/loomcli/arbiter.go and internal/loomengine/arbiter.go: is the follow-up an ordinary note in the task's project, titled by the work, carrying the verdict's module labels, and does any path still file a `Decision for <slug>:` note or an `enhancement`-only note with no project?"
  - "Parent closed-scope calls (`lym loom decision rule`, internal/loomcli/decision.go and the refusal text in internal/loomshed/darnwrite.go): does a call made after the scope closed land in the record's Rulings section, and does the refusal name that route and not the board note?"
  - "internal/landingshed (finalize_pr.go, deps.go) and contracts/specs/loom-final-summary-spec.md: does the landing message and change description name every ruling the run received, and does the wiring in internal/loomcli/landingdeps.go and drivewiring.go pass the real rulings reader?"
  - "Leftover references: grep for `DecisionNoteTitle`, `Decision for`, and the older follow_up shape across internal/, contracts/ and docs/ for stale code or stencil text the answer key's route replaced."
  - "Stencil and role-text edits under contracts/ (arbiter template, darn fragments and template, orch role files, parent directive, autonomy post): does each keep the rules the operator decision did not ask to change, and do they name the tooling only where the repository itself is the subject?"
  - "Test economy in rulings_test.go, ruling_test.go, call_test.go and boardnote_integration_test.go: duplicate coverage, tautological expected values, or new assertions on static prose."
---

Seeded from the board entry's operator decision: rulings stay with the run, only follow-up work reaches the board,
and the change description names each ruling received.
The decision record holds only that entry, so scope is judged against it alone.
