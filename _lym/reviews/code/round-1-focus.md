---
round: 1
focus:
  - "Enumeration gap: grep every `shuttleengine.Spec{` and `gatefixer.Spec{` literal and every `seatengine.Table` build outside tests.
    Which sites spawn a producer, perch or fixer for a recipe row (darn, drift, landing, loom, shed adapters, gate fixer, tackler, webster) and leave `RowName` unset?
    Judge each against the decision record's list of spawn sites."
  - "Do `BouncerConfig.Name`, the burler `opts.RowName` set from `name`, and the multi-LLM `p.name` hold the recipe row name, such as `Darn-Write`, at each call site that builds them, or some other identity that would record a wrong kind?"
  - "Webster `State.MasterRow`: it is written at the Master spawn from `deps.RowName`.
    Is it read correctly by recover-batch, fix-plan and fix-verify after a reset, a re-entry or a state written before the field existed, and does a later Master spawn overwrite it consistently?"
  - "`weaverengine` and `websterengine` `RunDeps.RowName`: is it set by every caller that builds those deps, not only the shed adapters?"
  - "`sessionKind` order and its callers: `OpenLaunch` passes an empty row name, so an orch records its role.
    Does that match the decision record's order of row name, then `orch`, then role?
    Do the docs the record names (`--kind` flag help, `claudeengine/doc.go`, `StatusLineCall.Kind`, `ledgerEntry.Kind`, `docs/reference/claude-accounts.md`) now hold, and does any doc the diff should have changed still say something else?"
  - "Test economy on `TestSessionKind` and the `multillm_test.go` change: does either duplicate existing coverage or assert static prose?
    Does a behavior that breaks the kind the ledger groups by, such as the row name reaching the spec through `seatengine`, have a test that would catch its break?"
---

Seed focus from reading the decision record and the diff; no round has been judged.
