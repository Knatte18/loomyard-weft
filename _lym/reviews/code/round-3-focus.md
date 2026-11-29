---
round: 3
focus:
  - "Under `beam.autonomy` `unattended`, does any open BLOCKING ledger entry, of any class and at any escalation cause, still get past the accept verb? Read `internal/loomcli/circling.go#unattendedAcceptHold`, where a decision escalation has filtered out entries of class decision, against the decision record's bound that under `unattended` nothing lands a round with an open BLOCKING finding."
  - "Do the texts about the unattended accept agree with what the code does with class-decision BLOCKING entries? Check the doc comments of `unattendedAcceptHold` and `circlingVerb`, the package comment and the accept verb's Long help in `internal/loomcli/circling.go`, and the `Design decisions` and `Unattended accept verb` text in `_lym/landing/summary.md`."
  - "Do the tests pin the refusal of an unattended accept at a decision escalation whose open BLOCKING entries are all class decision, and is any field or fixture left without a production reader? Read `internal/loomcli/circling_test.go`, `internal/shedadapters/escalationfacts.go#ReadEscalationFacts` with its `EscalationFacts.OpenBlockingDecisions` field, and `internal/shedadapters/escalationfacts_test.go`."
---
