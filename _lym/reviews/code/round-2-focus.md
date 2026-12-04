---
round: 2
focus:
  - "internal/stopclass/actions.go and internal/stopclass/export_test.go: does any production file still export a function that only tests call, and does RenderActions's doc comment still name a removed accessor?"
  - "internal/dobbyengine/triage.go advanceTriage: for a state record whose Since is zero but whose Seen and DueListed sets are non-empty, is every covered note still on the board held at the first triage, and is LineOwed handled consistently with the record counting as no triage yet?"
  - "internal/hubreconcile/ensure_integration_test.go TestEnsure_StaleWalk: after the walk, does the board checkout assertion still catch any dirty path other than board.json, as the whole-tree assertion at the review base did?"
  - "internal/reedengine/bar.go: is any reference to the retired level name autonomyOnCondition left, and does the renamed condition still match AutonomyToggleHalts?"
---
