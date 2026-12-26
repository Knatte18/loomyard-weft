---
round: 2
focus:
  - "Refused imports and repeats: in internal/boardcli/intake.go (`intakeImport`, `editsSinceReading`) and internal/intakeagent/waitingrecord.go (the recorded times and what a refusal writes), settle whether any sequence of calls from an agent session, an identical or slightly altered repeat included, can write edited issue text as vetted without the operator having read it, and whether an operator at a terminal can still import after reading again."
  - "Where the recorded reading time comes from: in internal/boardcli/intakestart.go (`intakeStart`, `nameWaiting`), including issues passed in `named_waiting`, issues with no recorded time and a lost waiting record, settle whether any path records a time later than the operator's reading, so that an edit made in between passes."
  - "Agreement of the described contract with the code: check contracts/specs/board-intake-spec.md, internal/boardcli/doc.go, internal/intakeagent/doc.go, docs/overview.md, docs/security.md (the Edits after vetting item), the `Use` line and help of the import command, `intakeImportPayload` and the refusal texts, including `WaitsForVetting` in internal/boardengine/intake.go, against what commit a238222db and the commits after it actually do."
  - "Tests: in internal/boardcli/intake_test.go (`TestIntakeFlow`) and any recording added under internal/testkit/issuerec/testdata, settle whether the refusal, repeat, operator, timed-start and failed-edit-read cases each fail when the behavior they name is broken."
---
