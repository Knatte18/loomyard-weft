---
round: 3
focus:
  - "Card 3 (`_lym/plan/03-operator-refusals.md`), the rows ARequiredLayerMissingStartsNoSession and ALayerMissingSinceTheApprovalStartsNoSession of TestRunner_StartsSessionsInTenter: where does the text of each injected `tenterSeams.check` error come from, and does it meet `PATTERN-test-stand-ins`, or does a decision record entry accept it? If the card takes it from a recording, are the recording and its source already in hand rather than left to be found while the card runs?"
  - "Card 3, the same two rows: would each assertion fail if the refusal lost its way forward, or can text already in the injected line satisfy it (for instance `tenter approve` against `lym tenter approve`)?"
  - "Card 4, the `gate` column of TestForAgent in `internal/tenting`: how is `gate.yaml` produced, and does that meet `PATTERN-test-stand-ins`, which asks for `configengine.Set` over the owning module's template for another module's config?"
  - "Card 4, `tentSettings`: it loads gate config with `gateslot.LoadConfig`. Which gate config errors would then refuse a tented start, and is that intended, given how `gateslot.LoadLaunchGuards` (`internal/gateslot/launchguards.go`) reads the same language row for a launch?"
---
